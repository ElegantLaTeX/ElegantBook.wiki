In this section, we will introduce the installation methods through cmd line or package manager of TeX Live 2018.

## Cmd Line Method

Run command line as administrator, the installation commands is 

```shell
tlmgr option repository http://mirror.ctan.org/systems/texlive/tlnet
tlmgr install elegantbook
```

If you want to update or uninstall package, you can use 

```shell
tlmgr update elegantbook
tlmgr uninstall elegantbook 
```

## Package Mananger Method

Search tlmgr in windows, and open TeX Live Manager,

![tlmgr](https://elegantlatex.org/image/tlmgr.png)

click tlmgr and choose 

```shell
Load standard net repository: http://mirror.ctan.org/systems/texlive/tlnet
```

![tlmgr](https://elegantlatex.org/image/tlmgr-1.png)

type the package name in the blank, and select the package you want to install/update/uninstall and click the action you wish.

![tlmgr](https://elegantlatex.org/image/tlmgr-book.png)

Complete.

