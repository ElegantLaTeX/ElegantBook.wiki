Because the template uses the `newtx` family of font macros, we need to be aware of hyphens when using this template.

![](./hyphen.png)

the code is

```tex
\begin{equation}
  \int_{R^q} f(x,y) dy.\emph{of \kern0pt f}
\end{equation}
```
