# Migrate WKT and EWKT parsing to Spatial Decoder

Replace `Parser::parse()` with `Decoder::decode()` to read WKT and EWKT into
Spatial Types objects. The examples use WKT Parser `3.0.1` and Spatial Decoder
`1.0.0-RC.0` in separate Composer projects. Save each PHP example as
`decode.php` in its project directory and run `php decode.php`.

## Before with WKT Parser

Use PHP 8.1 or later within PHP 8.x.

```bash
composer require longitude-one/wkt-parser:3.0.1
```

```php
<?php

use LongitudeOne\Geo\WKT\Parser;

require __DIR__ . '/vendor/autoload.php';

$parser = new Parser();
$wkt = $parser->parse('POINT (1 -2)');
$ewkt = $parser->parse('SRID=4326;POINT (1 -2)');

echo json_encode($wkt), PHP_EOL;
// {"type":"POINT","value":[1,-2],"srid":null,"dimension":null}
echo json_encode($ewkt), PHP_EOL;
// {"type":"POINT","value":[1,-2],"srid":4326,"dimension":null}
```

## After with Spatial Decoder

Use PHP 8.4 or later within PHP 8.x. Both packages below are release
candidates. Requiring the tested Spatial Types release explicitly lets Composer
select it with the default stable minimum. Spatial Decoder requires
`longitude-one/spatial-types:^1.0.0-RC.1`.

```bash
composer require longitude-one/spatial-decoder:1.0.0-RC.0 longitude-one/spatial-types:1.0.0-RC.1
```

```php
<?php

use LongitudeOne\SpatialDecoder\Decoder;
use LongitudeOne\SpatialDecoder\Strategy\EwktDecoderStrategy;
use LongitudeOne\SpatialDecoder\Strategy\WktDecoderStrategy;

require __DIR__ . '/vendor/autoload.php';

$wktDecoder = new Decoder(new WktDecoderStrategy());
$ewktDecoder = new Decoder(new EwktDecoderStrategy());

$wkt = $wktDecoder->decode('POINT (1 -2)');
$ewkt = $ewktDecoder->decode('SRID=4326;POINT (1 -2)');

echo json_encode([
    'wkt' => ['coordinates' => $wkt->toArray(), 'srid' => $wkt->getSrid()],
    'ewkt' => ['coordinates' => $ewkt->toArray(), 'srid' => $ewkt->getSrid()],
], JSON_THROW_ON_ERROR), PHP_EOL;
// {"wkt":{"coordinates":[1,-2],"srid":0},"ewkt":{"coordinates":[1,-2],"srid":4326}}
```

`$wkt` holds the decoded Spatial Types object
(`LongitudeOne\SpatialTypes\Types\Dimension2\Geometry\PointImmutable`).
It represents an immutable XY Geometry point with coordinates `(1, -2)` and
the default SRID `0`. `$ewkt` holds the same kind of point with the SRID
`4326` from the input. The example uses `toArray()` to read the coordinates
and `getSrid()` to include the SRID in the JSON document.

Choose the strategy for the input format. The WKT strategy rejects SRID
prefixes. The EWKT strategy accepts an optional root prefix and applies its SRID
to the entire object, including collection members. Supply an unsigned decimal
integer up to `PHP_INT_MAX`. Both strategies require the input in every
`decode($input)` call. Reuse a Decoder for successive geometries in the same
format. Once all callers are migrated, remove the direct dependency with
`composer remove longitude-one/wkt-parser`.

## Use the decoded object

| Legacy array key | Spatial Types API |
| --- | --- |
| `type` | `getType()` returns a geometry type enum. |
| `value` | `toArray()` returns coordinates. Decimal values such as `"1.25"` in legacy arrays become floats. Use `getElements()` on a GeometryCollection to inspect member objects and their types. |
| `dimension` | `getDimension()` returns an enum for XY, XYZ, XYM or XYZM. The legacy `null` marker corresponds to XY. |
| `srid` | `getSrid()` returns `0` for WKT and unprefixed EWKT. An explicit EWKT SRID is preserved. |

Both strategies build immutable Geometry objects by default. To select Geography,
pass `['mode' => SpatialModelEnum::GEOGRAPHY]` to the strategy constructor and
import `LongitudeOne\Core\Enum\SpatialModelEnum`. To allow in-place edits,
set `'mutable' => true`. The two options can be combined and apply to the
entire object graph. Changing the family preserves coordinate order, values
and SRID. See [strategy configuration] for accepted options.

## Update exception handling

Replace catches for `LongitudeOne\Geo\WKT\Exception\ExceptionInterface` with
`LongitudeOne\SpatialDecoder\Exception\DecoderExceptionInterface` to handle
decoder failures together. For specific recovery paths, use the decoder classes
below from `LongitudeOne\SpatialDecoder\Exception`.

| Legacy exception | Decoder exception |
| --- | --- |
| `UnexpectedValueException` or `NotExistentException` | `InvalidArgumentException` for malformed text or unknown geometry types. |
| `NotInstantiableException` | `NonInstantiableGeometryTypeException` for recognized abstract types such as `GEOMETRY`. |
| `NotYetImplementedException` | `NotYetImplementedException` in the decoder namespace for recognized but unimplemented types such as `CURVEPOLYGON`. |

Match exception classes because diagnostics differ. A missing `decode()`
argument raises PHP's `ArgumentCountError`, while an empty string raises
the decoder's `InvalidArgumentException`. Invalid constructor options raise
Symfony OptionsResolver exceptions.

## Check historical compatibility

These differences apply to the versions used above. The [legacy tests] cover
WKT Parser `3.0.1`. The Decoder's [historical compatibility inventory] covers
a later WKT Parser revision and explains how those tests were adapted.

| Input or behavior | Migration behavior |
| --- | --- |
| Point, LineString, Polygon, MultiPoint, MultiLineString, MultiPolygon, GeometryCollection and CircularString | Both strategies support these legacy types. Both also decode CompoundCurve, which the legacy parser did not implement. |
| Triangle and PolyhedralSurface | Use EWKT, with or without a root SRID prefix. WKT Parser supported Triangle. Spatial Decoder returns its rings as nested arrays through `toArray()`, adding a level compared with the legacy Triangle coordinates. EWKT supports PolyhedralSurface in XYZ and XYZM, including when empty. CurvePolygon, MultiCurve, MultiSurface and TIN remain unimplemented. |
| Compact or implicit dimensions | The legacy parser recognized forms such as `POINTM (1 2 3)` and inferred XYZ or XYZM from unmarked tuples. EWKT retains these forms. For WKT, write a separated marker such as `POINT M (1 2 3)`. Use `Z` for elevation and `M` for a measure. Both strategies reject inconsistent coordinate layouts. |
| `EMPTY` | The legacy parser expected a parenthesized body. Both strategies accept forms such as `POINT Z EMPTY` and preserve the declared layout. They also preserve empty members, for example in `MULTIPOINT (EMPTY,(1 2))` or `GEOMETRYCOLLECTION (POINT EMPTY)`. Use `POINT EMPTY` for an empty XY point. |
| MultiPoint syntax | Both strategies accept the legacy bare tuples in `MULTIPOINT (1 2,3 4)` and the parenthesized members in `MULTIPOINT ((1 2),(3 4))`. |
| Negative SRID and trailing text | Legacy inputs such as `SRID=-1;POINT (1 2)` or `POINT (1 2) POINT (3 4)` could return results. EWKT rejects negative SRIDs, and both strategies require one complete geometry and reject trailing data. |
| Triangle validation | The legacy parser rejected some geometrically invalid triangles, such as `TRIANGLE ((0 0))`. EWKT can decode this input. Validate the resulting object explicitly if your application relies on geometric validity. |

See the [Spatial Decoder documentation index] and the release's [text decoding
examples] for usage.

[strategy configuration]: https://github.com/longitude-one/spatial-decoder/blob/1.0.0-RC.0/docs/strategy-configuration.md#configure-wkt-ewkt-wkb-and-ewkb-output
[legacy tests]: https://github.com/longitude-one/wkt-parser/tree/3.0.1/tests/LongitudeOne/Geo/WKT/Tests
[historical compatibility inventory]: https://github.com/longitude-one/spatial-decoder/blob/1.0.0-RC.0/tests/Legacy/EwktParser/README.md
[Spatial Decoder documentation index]: https://www.longitude-one.fr/spatial-decoder/v1/
[text decoding examples]: https://github.com/longitude-one/spatial-decoder/blob/1.0.0-RC.0/docs/decoding.md#decode-a-point
