# vesta-structure-capture

Auto-capture rotated crystal structure views from POSCAR, CONTCAR, CIF, VASP, and VESTA files using VESTA.

![Four exported VESTA views of a toy P1 structure](docs/images/toy-p1-views.png)

`structure_capture` is a small Bash wrapper around the VESTA command-line interface. It opens a structure file in VESTA, exports four PNG images, rotates the view between exports, and writes the images into a timestamped output directory.

## Features

- Exports four PNG views automatically.
- Supports VESTA-readable structure files, including `POSCAR`, `CONTCAR`, `.cif`, `.vasp`, `.vaps`, and `.vesta`.
- Lets you choose the rotation axis: `x`, `y`, or `z`.
- Uses timestamped output folders so captures do not overwrite each other.
- Cleans up the VESTA process after the images are written.

## Requirements

- Linux desktop session with `DISPLAY` available.
- [VESTA](https://jp-minerals.org/vesta/en/) installed and runnable as `vesta`.
- Bash and standard Unix tools: `realpath`, `stat`, `date`, `setsid`, `mktemp`.

VESTA image export is driven through the VESTA GUI command interface, so VESTA windows may appear briefly during capture. This is expected. The script waits until all PNG files are written, then closes the VESTA process it started.

## Installation

Clone the repository:

```bash
git clone git@github.com:thientranvan/vesta-structure-capture.git
cd vesta-structure-capture
```

Install the script somewhere in your `PATH`:

```bash
install -m 755 structure_capture ~/.local/bin/structure_capture
```

Check that it is available:

```bash
structure_capture --help
```

If VESTA is installed but not named `vesta`, either pass it explicitly:

```bash
structure_capture --vesta /path/to/VESTA file.cif
```

or set:

```bash
export VESTA_BIN=/path/to/VESTA
```

## Usage

Capture four views around the default `x` axis:

```bash
structure_capture examples/toy-p1.cif
```

Capture a POSCAR or CONTCAR:

```bash
structure_capture POSCAR
structure_capture ~/Desktop/CONTCAR
```

Choose a rotation axis:

```bash
structure_capture --axis x structure.cif
structure_capture --axis y structure.cif
structure_capture --axis z structure.cif
```

Short form:

```bash
structure_capture -r y structure.cif
```

Change the angle between captures:

```bash
structure_capture --axis z --angle 60 structure.cif
```

Increase image resolution using VESTA export scale:

```bash
structure_capture --scale 2 structure.cif
```

Write output under a custom directory:

```bash
structure_capture --output-root ./captures structure.cif
```

Keep VESTA open briefly for inspection or debugging:

```bash
structure_capture --linger 10 structure.cif
```

## Output

By default, captures are written under:

```text
~/structure_captures/YYYY-mm-dd-HH-MM-SS/
```

Each capture folder contains:

```text
1.png
2.png
3.png
4.png
```

Example:

```bash
$ structure_capture examples/toy-p1.cif
/home/user/structure_captures/2026-05-16-00-15-23
```

## Options

```text
Usage:
  structure_capture [options] STRUCTURE_FILE

Options:
  -o, --output-root DIR   Output root directory (default: ~/structure_captures)
  -s, --scale N           VESTA export scale (default: 1)
  -r, --axis x|y|z        Rotation axis (default: x)
  -a, --angle DEG         Rotation angle between captures (default: 90)
  -t, --timeout SEC       Max seconds to wait for images (default: 90)
  -l, --linger SEC        Keep VESTA open after capture for inspection (default: 0)
  --vesta BIN             VESTA executable (default: vesta)
  -h, --help              Show help
```

## Environment Variables

The command-line options override these environment variables:

```bash
export STRUCTURE_CAPTURE_OUTPUT_ROOT="$HOME/structure_captures"
export STRUCTURE_CAPTURE_SCALE=1
export STRUCTURE_CAPTURE_AXIS=x
export STRUCTURE_CAPTURE_ANGLE=90
export STRUCTURE_CAPTURE_TIMEOUT=90
export STRUCTURE_CAPTURE_LINGER=0
export VESTA_BIN=vesta
```

## Troubleshooting

If VESTA cannot be found:

```text
structure_capture: VESTA executable not found: vesta
```

Install VESTA, add it to `PATH`, or pass `--vesta /path/to/VESTA`.

If `DISPLAY` is missing:

```text
structure_capture: DISPLAY is not set; VESTA needs an X11 display
```

Run the script from a desktop session with X11 or XWayland available.

If the exported images are blank or not updated, run once with:

```bash
structure_capture --linger 10 structure.cif
```

This keeps the VESTA window open long enough to inspect whether VESTA loaded the file correctly.

VESTA may create a large blank `VESTA` window and a smaller `filename - VESTA` window while running `-open`. The structure is loaded in the `filename - VESTA` window; the script captures from VESTA's export command and then closes the process it started.

## Example Data

`examples/toy-p1.cif` is a small asymmetric P1 structure used only to demonstrate view rotation. `examples/nacl.cif` is a simple sodium chloride example.

## VESTA Command Reference

This script uses VESTA commands such as `-open`, `-flush`, `-rotate_x`, `-rotate_y`, `-rotate_z`, and `-export_img`. See the VESTA command-line documentation:

https://www.jp-minerals.org/vesta/en/doc/VESTAch17.html
