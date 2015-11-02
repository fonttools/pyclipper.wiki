In versions of Pyclipper after `0.9.3b0`, `SCALING_FACTOR` has been deprecated and is ignore by the library. You will either have to downgrade to a version of the library which still supports `SCALING_FACTOR` or adapt your code to use the new API to convert polygon and path data from and to the `int`-based representation used by [Clipper](http://www.angusj.com/delphi/clipper.php).

TODO:
- Hint to new API
- explain reason for removal
- add version number of first version without `SCALING_FACTOR`