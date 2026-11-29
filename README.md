# Line

Small Swing app that draws lines from typed coordinates and shows the difference between a plain
Bresenham raster and an antialiased one.

Written in 2019 for a computer-graphics course. No tests, no build config beyond a bare `pom.xml`.

## What it does

You type x1, y1, x2, y2 (in percent of the panel, so lines scale with the window), press **Add**,
and the line is drawn by a hand-written rasterizer instead of `Graphics.drawLine`.

Two things are switchable at runtime:

- **Antialiasing** — instead of one pixel per step, each column gets two pixels weighted by how far
  the ideal line passes between them. The weights come from the same Bresenham error term.
- **Alt alpha** — paints the weighted pixels by scaling the RGB components toward black instead of
  using the alpha channel. Useful for comparing how a display composites translucent pixels.

**Scale** renders every logical pixel as an N×N block, which makes the raster visible.

## Run

Open the folder in IntelliJ IDEA and run `Main`, or build with Maven (the POM has no plugins, so
compile-and-run from the IDE is the supported path):

```bash
mvn -q compile
java -cp target/classes Main
```

## How the rasterizer works

`LineDisplay.getPoints` is a symmetric DDA over the dominant axis: the line is transposed when
`|dy| > |dx|` so the loop always steps in x, then the points are flipped back at paint time. The
error update `d += 2dy` / `2(dy - dx)` is Bresenham; in antialiasing mode it also emits the
neighbour pixel with coverage `dyBresenham*x/dx - y` and its complement, which sum to 1.

Lines are stored in panel-relative percent coordinates (origin bottom-left), converted to device
pixels on every repaint, so resizing the window keeps the drawing proportional.

## Files

| File | Purpose |
|---|---|
| `Main.java` / `Main.form` | IntelliJ GUI Designer form and its event wiring |
| `LineDisplay.java` | `JPanel` subclass: rasterizer, antialiasing, painting |
| `Line.java`, `Point.java` | Plain data holders (line endpoints, pixel + alpha) |
