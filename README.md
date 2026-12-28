<h1 align="center">
  <img src=".github/atelier-layout.svg" alt="Atelier Layout">
</h1>

<p align="center">Calculate box positions, text baselines and connector paths in PHP.</p>

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3%2B-f4a34b?labelColor=14141c">
  <img alt="Version" src="https://img.shields.io/packagist/v/atelier/layout?label=Version&labelColor=14141c&color=f4a34b">
  <img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/ateliersvg/layout/CI.yml?branch=main&label=Tests&labelColor=14141c&color=f4a34b">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-12%20%7C%2013-f4a34b?labelColor=14141c">
  <img alt="PHPStan" src="https://img.shields.io/badge/PHPStan-max-f4a34b?labelColor=14141c">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-f4a34b?labelColor=14141c">
</p>

```php
use Atelier\Layout\Geometry\Insets;
use Atelier\Layout\Geometry\Rect;

$content = Rect::fromSize(240, 80)
    ->inset(Insets::all(8)); // Rect(8, 8, 224, 64)
```

**[Composition](#composition) · [Geometry](#geometry) · [Text](#text) ·
[Connectors](#connectors) · [Charts and boards](#charts-and-boards)**

## Installation

```bash
composer require atelier/layout
```

Requires PHP 8.3 or later with `ext-mbstring`.

## Composition

Build a grid in PHP with fixed, flexible or content-sized tracks. A cell can
span several rows or columns, including the gaps between them.

<p align="center">
  <img src="docs/images/grid-column-span.svg" width="260" alt="One cell stretches across two columns">
  <img src="docs/images/grid-row-span.svg" width="260" alt="One cell stretches down across two rows">
</p>

Use `columnSpan: 2` to widen the top cell or `rowSpan: 2` to extend the left cell
down both rows. See [Grid](docs/composition/grid.md).

## Geometry

Describe a frame with `Rect`, its dimensions with `Size` and its padding with
`Insets`. Use `RectIndex` to check which rectangles overlap an area.

See [Geometry](docs/geometry/overview.md) for sizing and fitting.

## Text

Measure and wrap text to get a frame and baseline for each line. Check `hasOverflow()` to
decide whether to allow more space. The default measurer estimates widths deterministically.
Pass a custom measurer to `LayoutContext` for font-specific metrics. See [Text](docs/text.md).

## Connectors

An orthogonal connector returns the points along a right-angle path between two rectangles.

```php
use Atelier\Layout\Connection\OrthogonalConnector;
use Atelier\Layout\Geometry\Rect;

$from = new Rect(0, 20, 100, 40);
$to = new Rect(180, 60, 100, 40);
$connection = (new OrthogonalConnector())
    ->connect($from, $to);

$connection->points;      // 100,40 -> 140,40 -> 140,80 -> 180,80
$connection->labelPoint;  // where an edge label belongs
$connection->tipTangent;  // the final direction, for an arrowhead
```

Use `avoid()` on a `ConnectionLabel` to place labels around occupied rectangles.
See [Labels](docs/connections.md#labels).

## Charts and boards

Divide a rectangle into parallel lanes, reserve space for an axis or lay out a
legend with swatches and labels. Each helper returns the frames to draw.

See [Tracks, bands and legends](docs/tracks-bands-legends.md).

## Documentation

- [Build a grid](docs/getting-started.md#solve-a-grid)
- [Arrange elements in stacks](docs/composition/stacks.md) or [grids](docs/composition/grid.md)
- [Align](docs/composition/alignment.md) and [distribute elements](docs/composition/distribution.md)
- [Measure and wrap text](docs/text.md)
- [Place connectors and labels](docs/connections.md)
- [Lay out tracks, bands and legends](docs/tracks-bands-legends.md)

[Full documentation](https://ateliersvg.com/layout/)

## Contributing

[Report a bug or suggest a feature](https://github.com/ateliersvg/layout/issues/new)
or [open a pull request](https://github.com/ateliersvg/layout/pulls).

Run the checks before submitting a change.

```bash
composer qa
```

Please add tests for your changes and update the documentation where needed.

## License

Atelier Layout is released under the [MIT License](LICENSE).
