A Virtual Font (VF) is made up with **character packets**. There are two types:

* `opcode pl[4] cc[4] tfm[4] dvi[pl]`, the opcode is 242;

* `opcode pl[1] cc[1] tfm[4] dvi[pl]`, the opcode is in [0, 241].

Term _pl_ stands for packet length, and _cc_ for character code. The segment `tfm[4]`'s equivelent to TeX is type `fixed_word`, a 32-bit integer. The `dvi[pl]` act as assembly code when a dvi driver rendering a character `cc[4]` or `cc[1]`. Please note that is not all opcode in dvi can be used in VF, like `bop` and `eop`. Acceptable opcode are:

* [1, 128], typeset a char and move right;

* ...

VF is important for remapping or rearranging font metric to a real font file. The variety, Japanese Virtual Font (JVF), is designed for JFM. 