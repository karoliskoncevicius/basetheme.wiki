Demonstrated using:

```r
pairs(iris[,1:4], col=lab2col(iris$Species))
legend("bottom", legend=unique(iris$Species), col=lab2col(unique(iris$Species)),
       pch=par("pch"), cex=0.8, horiz=TRUE, bty="n", inset=c(0,1), xpd=TRUE
       )
```

![default](http://karolis.koncevicius.lt/data/basetheme/default.png)

```r
basetheme("clean")
```

![clean](http://karolis.koncevicius.lt/data/basetheme/clean.png)

```r
basetheme("brutal")
```

![brutal](http://karolis.koncevicius.lt/data/basetheme/brutal.png)

```r
basetheme("ink")
```

![ink](http://karolis.koncevicius.lt/data/basetheme/ink.png)

```r
basetheme("dark")
```

![dark](http://karolis.koncevicius.lt/data/basetheme/dark.png)

```r
basetheme("deepblue")
```

![deepblue](http://karolis.koncevicius.lt/data/basetheme/deepblue.png)

```r
basetheme("royal")
```

![deepblue](http://karolis.koncevicius.lt/data/basetheme/royal.png)

```r
basetheme("minimal")
```

![minimal](http://karolis.koncevicius.lt/data/basetheme/minimal.png)

```r
basetheme("void")
```

![void](http://karolis.koncevicius.lt/data/basetheme/void.png)