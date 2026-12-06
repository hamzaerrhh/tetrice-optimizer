# tetrice-optimizer

A small Go command-line tool that packs a set of tetrominoes into the smallest possible square and prints the resulting board.

Each tetromino is given as a 4×4 grid of `#` (filled cell) and `.` (empty cell). Blocks are separated by a blank line. The tool validates every piece, then searches for the smallest square that can hold all of them without overlap, and prints the square with each piece labelled by a letter (`A`, `B`, `C`, …).

## Requirements

- Go 1.25 or newer

## Build

```sh
go build -o tetrice .
```

## Usage

```sh
go run . path/to/input.txt
```

or, after building:

```sh
./tetrice path/to/input.txt
```

### Input format

- Exactly one file path is expected as the argument.
- Each tetromino is a block of 4 lines, each 4 characters wide, using only `#` and `.`.
- Blocks are separated by one blank line.
- Each block must contain exactly 4 filled cells (`#`) forming a valid, connected tetromino.

### Output

On success the program prints the smallest square board that fits all pieces, one row per line, with each filled cell replaced by the letter of its piece and empty cells shown as `.`.

On any validation or solving failure it prints `ERROR`.

## Examples

```sh
go run . example/goodexample01.txt
```

## Tests

The `test/` directory contains a small harness that runs the program against every file in `example/`:

```sh
cd test && go run .
```

Add `-a` / `--all` to keep running after a failure instead of stopping at the first one.
