# Decompression and `git cat-file`

## Why decompression exists

The goal of decompression is to reconstruct the original data from a compressed form so it becomes usable again. In Git, objects are stored compressed on disk. To inspect an object (as `git cat-file` does), Git must load the compressed bytes from disk, decompress them, then interpret the result according to Git's object format. Decompression is not an optional step: it is the bridge between raw storage and meaningful data.

## Why decompression is iterative

Decompression is an iterative process because the size of the decompressed data is not known upfront. Even if all compressed bytes are in memory, you cannot predict the exact decompressed size, allocate the final buffer safely in advance, or decompress everything in a single guaranteed step. The approach is to create a stateful decompression machine, feed it compressed input, and accumulate the decompressed output in chunks until the stream ends. This is not a limitation of Git; it is a fundamental property of streaming compression algorithms like DEFLATE.

## The decompression machine

Think of decompression as a state machine with memory. It has internal state tracking what has been decoded and what remains; that state persists across iterations. Each iteration consumes some compressed input, produces some decompressed output, and updates the internal state. The machine stops only when it explicitly reports that the stream has ended.

## Buffers: temporary vs accumulator

### Temporary output buffer

The temporary buffer holds only the bytes produced in a single iteration. It is fixed-size, reused each iteration, and its old contents are irrelevant once they have been copied out. In code: `unsigned char tmp[32768];`. This is scratch space for the decompressor.

### Accumulator buffer

The accumulator stores all decompressed bytes produced so far. It grows dynamically and owns the final output.

Key invariant: after each iteration, the accumulator contains exactly all bytes produced so far, stored contiguously from index `0` to `acc_len - 1`.

```c
unsigned char *acc_buff = malloc(initial_cap);
size_t acc_len = 0;
size_t acc_cap = initial_cap;
```

Each iteration:

```c
memcpy(acc_buff + acc_len, tmp, produced);
acc_len += produced;
```

## Why "no more input" does not mean "finished"

Decoding and emitting output are not the same thing. A decompressor may consume all compressed input while still holding internally decoded data that has not been emitted, or still needing to finalize checksums and end markers. "No more input bytes" is a mechanical condition; "stream finished" is a semantic condition. Only the decompressor itself can signal true completion.

## zlib inflate: how the iteration works

### Setup (once)

Initialize the decompression state and point the input window to the compressed data:

```c
strm.next_in = compressed_buffer;
strm.avail_in = compressed_size;
```

### Loop (core logic)

Each iteration:

1. Provide fresh output space:

   ```c
   strm.next_out = tmp;
   strm.avail_out = sizeof(tmp);
   ```
2. Run one decompression step.
3. Measure how many bytes were produced:

   ```c
   produced = tmp_size - strm.avail_out;
   ```
4. Append those bytes to the accumulator.
5. Stop only if the decompressor reports end of stream.

### Return codes

| Code | Meaning | Action |
|---|---|---|
| `Z_OK` | Progress made, stream not finished | Continue looping |
| `Z_STREAM_END` | Stream fully decoded | Stop |
| Anything else | Error or misuse | Abort |

Buffer fullness (`avail_out == 0`) is not the same as stream completion.

## What decompression produces in Git

After decompression, Git object bytes have this format:

```
<type><space><size><NUL><payload>
```

Example:

```
blob 12\0Hello World\n
```

The type is the object kind (`blob`, `tree`, `commit`), the size is the payload length in decimal ASCII, and the payload is the actual object data. This is what `git cat-file` interprets.

## How `git cat-file` uses decompression

1. Take a SHA-1 hash.
2. Locate `.git/objects/aa/bbbbb...`.
3. Read the compressed file.
4. Decompress it (iterative process).
5. Parse the decompressed header.
6. Based on the option, print the type (`-t`), size (`-s`), or payload (`-p`).

Decompression is always required, regardless of which option is used.
