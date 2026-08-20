# cube.c

A single-file C program that renders three rotating, filled ASCII cubes directly in the terminal. The cubes are drawn using a software rasterizer with a Z-buffer, so nearer surfaces correctly occlude farther ones as the cubes spin.

## How it works

- Each cube face is sampled on a 2D grid and mapped through a 3D rotation (using Euler angles `A`, `B`, `C`) to produce rotated coordinates.
- A basic perspective projection converts the rotated 3D points into 2D screen coordinates.
- A Z-buffer (`zBuffer`) tracks the closest surface at each screen position so that occluded faces are not drawn over visible ones.
- The result is written into a character buffer and printed to the terminal each frame, with ANSI escape codes used to reset the cursor position for a simple animation loop.
- Each face of a cube is rendered with a different character (`@`, `$`, `~`, `#`, `;`, `+`) so the faces are visually distinguishable.

## Requirements

- A C compiler (e.g. `gcc` or `clang`)
- `make` or `cmake` (either build method works)
- A terminal that supports ANSI escape codes

## Building and running

### Using make

```bash
make
./cube
```

### Using CMake

```bash
mkdir build
cd build
cmake ..
cmake --build .
./cube
```

Press `Ctrl+C` to stop the program, since it runs in an infinite loop.

## Files

| File | Description |
|---|---|
| `cube.c` | Main source file containing the rendering and animation logic |
| `CMakeLists.txt` | CMake build configuration |
| `Makefile` | Make build configuration |
| `.gitignore` | Files and directories excluded from version control |

## Configuration

A few constants near the top of `cube.c` can be tweaked to change the output:

- `width`, `height` — dimensions of the terminal render buffer
- `distanceFromCam` — distance of the camera from the cubes, affecting perspective
- `K1` — projection scale factor
- `incrementSpeed` — sampling step size for each cube face (lower values increase detail and cost)
- `backgroundASCIICode` — character used for empty space

