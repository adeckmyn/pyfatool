# pyfatool
Very basic python script for analysing FA files (the file format used by the
ARPEGE/ALADIN family of NWP models).

## Basics
This simple script can help for a quick look at an FA file.

**Warning:** the options `--mp`, `--mn` and `--md` *modify the file in place*.
Make a copy first if you are not sure. All other options only read the file.

## Requirements
Python 3.8 or later. No additional packages are needed.

## Install
Either install it with pip, which provides a `pyfatool` command:
```
pip install .                      # from a local clone
pip install git+<repository URL>   # directly from git
```
or simply copy/link the single script file `pyfatool.py` to wherever you want
(it is executable on its own).

## Run
```
pyfatool <options> <FA file>
```
If the `pyfatool` command is not on your `PATH`, you can also use
`python -m pyfatool <options> <FA file>`, or run `pyfatool.py` directly.

Several options can be combined in one call, e.g.
```
pyfatool -p -s -l myfile.fa
```

## Options
* `-d` : return forecast date and lead time of the file
* `-p` : return date/time of production and last modification
* `-l` : list fields in the FA file (including domain description sectors)
* `-s` : expected and actual file size (for checking e.g. completeness after transfer)
* `-H` : FA header sector
* `-q` : check whether specific humidity is spectral (alaro) or grid point (arome)
* `-D` : return basic domain info
* `--mp <par> <value>` : modify a single frame parameter. Only these are allowed:
  * `ixy` : size of the interpolation zone
  * `sptrunc` : default spectral truncation
* `--mn <oldname> <newname>` : rename a field
* `--md <arg1> <arg2>` : modify date/time (not yet implemented)
* `--version` : version info
* `-h` : help

## Exit status
The exit status is 1 if the file does not exist, is empty or too short to be an
FA file, has an invalid FA header, or if `-s` finds that the actual file size
differs from the expected size. It is also 1 if a modification is refused:
`--mp` with a parameter that is not allowed or a value that is not a
non-negative integer, `--mn` with a field name that does not exist or a new
name that is already in use, and `--md` (not implemented yet). Otherwise it is 0, so `pyfatool -s` can be used in scripts to check file
transfers.
