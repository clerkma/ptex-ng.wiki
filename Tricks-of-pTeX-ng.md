* Suppressing f-ligatures, like fi, ffi, fl:

```
% ptex-ng -suppressfligs test-f-lig.tex
fill, efficient, flower.
\bye
```

* Usage of TikZ package:

```
\def\pgfsysdriver{pgfsys-dvipdfm.def}
\usepackage{tikz}
```

