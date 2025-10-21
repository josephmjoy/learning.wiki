# Oct 21, 2025: First Project with BOSL2
Using `rect` under `shapes2d` to create a bumper for exposed climbing panel bolts. The neat thing about `rect` is that it lets me specify different treatments to each corner, which I need.
```
include <BOSL2/std.scad>
rect([60,40], rounding=[0,5,10,15]);
```

Ref: https://github.com/BelfrySCAD/BOSL2/wiki/shapes2d.scad#functionmodule-rect

