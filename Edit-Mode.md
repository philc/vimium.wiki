As of 2016-011-26, `master` contains an experimental edit mode.  Edit mode works in text inputs, including on GMail.

Use `gv` to enter edit mode.

The following vim-like commands are supported:

- movements: `j`, `k`, `h`, `l`, `w`, `e`, `b`, etc.  Counts are also supported, for example `3e`.
- enter insert mode: `i`, `o`, `a`.
- enter visual mode: `v`, `V`; when a selection has been established, use `y`, `c`, `d`.
- more complicated examples: `d3w`, `3c2w`.

**Note**:
Edit mode is *not* in the 1.53 release.
