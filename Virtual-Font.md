A Virtual Font (VF) is made up with **character packets**. There are two types:

* `opcode pl[4] cc[4] tfm[4] dvi[pl]`, the opcode is 242

* `opcode pl[1] cc[1] tfm[4] dvi[pl]`, the opcode is in [1, 241]

Term _pl_ stands for _p_acket **l**ength, and _cc_ for **c**haracter **c**ode.