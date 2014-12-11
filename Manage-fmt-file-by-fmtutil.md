Besides generating `fmt` files manually, one could also use `fmtutil` to manage these files. Here is a step-by-step guidance.

## Locate the Config File

If you are using TeX Live, `kpsewhich` could be use to locate files.

    kpsewhich fmtutil.cnf

![Locating the config file](http://ww2.sinaimg.cn/large/818901c1jw1en5wp9oixgj20vo0kct9t.jpg)

If you are using a TeX distribution who doesn't have `kpathsea` as a module, you could then use other tools to locate this file.

## Modify the Config File

Now, you are required to add these four lines at the end of the config file. These lines tell `fmtutil` which pattern files and ini-engine should be use to generate the `fmt` files of pTeX-ng.

    #
    # from pTeX-ng:
    plain ptex-ng language.def *euptex.ini
    platex ptex-ng language.dat *uplatex.ini

![The end of the config file](http://ww1.sinaimg.cn/large/818901c1jw1en5wpbe43mj20w40iqmzz.jpg)

## Run `fmtutil`

    fmtutil --byengine ptex-ng

![Generating the `fmt` files](http://ww1.sinaimg.cn/mw1024/818901c1jw1en5wpafooaj20vo0kc0vs.jpg)

## Check if the `fmt` Files Has Been Generated Correctly

    kpsewhich --engine=ptex-ng platex.fmt
    kpsewhich --engine=ptex-ng plain.fmt

![Checking the `fmt` files](http://ww4.sinaimg.cn/mw1024/818901c1jw1en5wpcb2jjj20vo0kc406.jpg)