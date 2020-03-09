xgterm is today the central component of x11iraf, since the other two programs (ximtool, tapemon) are either not really used anymore (tapemon), or have a modern replacement (ximtool, by SAOImageDS9).

xgterm consists mainly on the `xgterm` and `obm` subdirectories.

## Major copyright owners (and licenses) of xgterm

In the following, we analyze which parts of the source code can be called "Open Source" ("free") according to the [OSI definition](https://opensource.org/docs/osd).

### Association of Universities for Research in Astronomy Inc.

These are the files that are written directly for xgterm, namely `obm/*.[ch]` and `xgterm/gtermio.c`.

They are licensed by the [IRAF license](https://iraf-community.github.io/COPYRIGHT) (**free**).

### The Regents of the University of California

They are copyright owner of the Tcl package that comes with xgterm (`obm/Tcl/`). The source is covered by the **free** [Tcl/Tk license](http://www.tcl-lang.org/software/tcltk/license.html), which is BSD style.

### Massachusetts Institute of Technology, Digital Equipment Corporation

This copyright covers the X11 client libraries that are included, namely most of `obm/ObmW/Xraw/` (an derivative of the Xaw lib), and most of `xgterm` (which was copied from the xterm program). They use the MIT license (**free**).

### The Board of Trustees of the University of Illinois

This covers the HTML widget(s), namely the files `obm/obmW/HTML*.[ch]`. They come from the NCSA Mosaic program and are **non-free**, since they limit the use to non-commercial ones, and they require that the NCSA is notified when changed copies are made. See [here](https://github.com/iraf-community/x11iraf/blob/d70609cdfad8656ef0b4b6c88c0e5a5a33779339/obm/ObmW/HTML.h#L11-L49) for the license text in one of the sources.

If the HTML widgets are not needed (which is the case for most legacy apps), the HTML widgets could just removed.

### Vladimir T. Romanovski

These are few widgets (manly table related) which are copied from http://canonical.org/~kragen/Xraw/index.html. These files are **non-free**, since they don't allow commercial usage. License text:

```
This library is designed  for  free,  non-commercial  software  creation.
It is changeable and can be improved. The author would greatly appreciate
any  advice, new  components  and  patches  of  the  existing  programs.
Commercial  usage is  also  possible  with  participation of the author.
```
These files *may* be removed from the package; however they seem to be quite integrated. Files with this copyright are
 in `obm/ObmW/`: `Separator.c`, `SimpleMenu.c`, `Table.[ch]`, `TableP.h`, `TableUtil.[ch]`, `TableUtil.h`, `Xraw/Frame.h`, `Xraw/FrameP.h`, `Xraw/ScrolledTable.h`, `Xraw/Table.h`, `Xraw/TableP.h`, `Xraw/TableUtil.h`, `Xraw/xraw_table.h`.

