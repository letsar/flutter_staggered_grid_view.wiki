# Quilted Layout

![Overview][overview]

The **Quilted** layout is one of the four types of Image lists, showcased in [Material Design][material-image-lists].
It is implemented as a specific `GridDelegate` and can be used with the Flutter built-in widgets called `SliverGrid` and `GridView`.

```dart
GridView.custom(
  gridDelegate: SliverQuiltedGridDelegate(
    crossAxisCount: 4,
    mainAxisSpacing: 4,
    crossAxisSpacing: 4,
    repeatPattern: QuiltedGridRepeatPattern.inverted,
    pattern: [
      QuiltedGridTile(2, 2),
      QuiltedGridTile(1, 1),
      QuiltedGridTile(1, 1),
      QuiltedGridTile(1, 2),
    ],
  ),
  childrenDelegate: SliverChildBuilderDelegate(
    (context, index) => Tile(index: index),
  ),
);
```

## Cross axis count

This is the number of divisions in the cross axis. For example a `crossAxisCount` of 4, in a vertical direction, means that the grid is divided in 4 columns. By defining this, a grid can be divided into multiple squared cells:

![Cells][cells]

## Pattern

The pattern is a list of `QuiltedGridTile`. Each tile indicates the how many cells the tile should take in the main axis and in the cross axis.
For example in a vertical direction, a `QuiltedGridTile(1, 2)` represents a tile which is one cell high and two cells wide.

## Repeat pattern

The repear pattern define how the pattern is repeating.
There are 3 built-in repeating modes.

### QuiltedGridRepeatPattern.same

This is the default value. The pattern is repeating in the same order:

![QuiltedGridRepeatPattern.same][repeating-same]

### QuiltedGridRepeatPattern.inverted

Indicates to use an inversion symmetry between one run and the next one:

![QuiltedGridRepeatPattern.inverted][repeating-inverted]

### QuiltedGridRepeatPattern.mirrored

Indicates to use an axial symmetry between one run and the next one:

![QuiltedGridRepeatPattern.mirrored][repeating-mirrored]

<!-- LINKS -->
[overview]: /images/quilted/overview.png
[cells]: /images/quilted/cells.png
[repeating-same]: /images/quilted/same.png
[repeating-inverted]: /images/quilted/inverted.png
[repeating-mirrored]: /images/quilted/mirrored.png
[material-image-lists]: https://material.io/components/image-lists