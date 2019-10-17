## Working Mechanism ##

Under the hood this library utilises two hooks implemented in the `plot.new()` function: `before.plot.new` and `plot.new`. Custom functions for changing the list of plotting parameters via `par()` are appended to those hooks and are executed every time a new plot is created. This in turn forces the selected `par()` values to be re-set again and again with each plot call, apparently making them permanent.

## Design Decisions ##

Currently 3 types of parameters can be implemented within themes:

1. A subset of `par()` arguments.
2. Additional parameters specifying the border to be drawn around the plots (parameters starting with `rect.`)
3. Palette settings (parameters starting with `palette.`)

The best way to obtain all available parameters is by inspecting the internal structure of implemented themes like so:

```r
```
