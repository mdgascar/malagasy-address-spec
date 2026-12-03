# places: Madagascar administrative divisions

Finds, lists and searches the regions, districts, communes and fokontany of Madagascar by their
official code.

## Public API

Every language port provides each function below, named the way its language does it. `findPlace`
comes in the three parser forms (`parse` throws, `safeParse` returns the value or the error code,
`tryParse` returns the value or nothing).

| Function       | Does                                                        | JavaScript                     | PHP                               |
| -------------- | ----------------------------------------------------------- | ------------------------------ | --------------------------------- |
| `findPlace`    | Code → the place and its parents, or throws                 | `findPlace(code)`              | `Places::find($code)`             |
| `listPlaces`   | Parent code, or nothing → the places directly below         | `listPlaces(parentCode?)`      | `Places::list($parentCode)`       |
| `searchPlaces` | Name text → places whose name contains it, best match first | `searchPlaces(text, options?)` | `Places::search($text, $options)` |
| `formatPlace`  | Code → the name and its parents in one line                 | `formatPlace(code)`            | `Places::format($code)`           |

`searchPlaces` options are `{ level?, within? }` (PHP: an array with the same keys): `level` keeps
one level, `within` keeps the places below a code.

`listPlaces` and `searchPlaces` have a `safe` form (returns the value or the error code) and a `try`
form (returns the value or nothing) as well: `safeListPlaces`, `tryListPlaces`, `safeSearchPlaces`,
`trySearchPlaces` (PHP: `Places::safeList`, `tryList`, `safeSearch`, `trySearch`).

A place is `{ code, level, name }`; `findPlace` and `searchPlaces` add `parents`, the chain from
the region down to its direct parent. `level` is `region`, `district`, `commune` or `fokontany`.

## Rules

1. **Four levels.** A region has a 4-character code (`MG11`), a district 7 (`MG11102`), a commune
   10 and a fokontany 13. Every code starts with the code of its parent, so the hierarchy needs
   no separate table.
2. **A code** is `MG` and digits. Letters are read in any case and spaces around it are ignored.
   Any other character, or a length that is not one of the four, is `INVALID_FORMAT`. A well
   formed code that is not in the list is `UNKNOWN_PLACE`.
3. **`listPlaces` with no parent** returns the regions. A fokontany has no children: the result is
   an empty list.
4. **Searching** folds both sides: case, accents, and `-`, `'`, `.`, `/`, `(`, `)` read as a space.
   A place matches when the folded name contains the folded text. Matches are ranked: the name
   equals the text, then the name starts with it, then the text starts a word of the name, then the
   text is found elsewhere in the name. Inside a rank the shorter name comes first, then the lower
   code. The first `maxSearchResults` are returned. Nothing found is an empty list, not an error.
5. **Limits** (in `data.yaml`): text of at most `maxInputLength` characters, counted as Unicode
   code points (not bytes, not UTF-16 units); a search text of at
   least `minSearchLength` characters. An unknown `level` is `INVALID_FORMAT`.
6. **Storage.** `data.yaml` writes regions, districts and communes as `[code, name]` and the fokontany
   per commune: a list of names is numbered `001`, `002`, ... and a map gives the numbers when
   they are not consecutive (138 communes). A port may keep the fokontany of each region apart
   and load them on demand; the vectors assume every region is loaded. JavaScript does: its
   functions know the regions, districts and communes, and `loadPlaces` adds the fokontany of the
   regions it reads, with the same functions on the result.
7. **Names are kept as published.** Many fokontany share a name (`Tanambao`); the code is the
   identity, never the name.
8. **Search options.** `options` is an object with the keys `level` and `within`; any other key is
   `INVALID_FORMAT`, and a value that is not an object is `INVALID_TYPE`. `within` is a place code,
   read the way `findPlace` reads it, and keeps only the places below it: a place is not below
   itself, and a level that is not below the code finds nothing, which is an empty list. A code
   that is not text is `INVALID_TYPE`, a badly formed one `INVALID_FORMAT`, an unknown one
   `UNKNOWN_PLACE`. `level` and `within` combine.
9. **`formatPlace`** writes the name of the place, then the name of each parent up to the region,
   joined by `pathSeparator` (in `data.yaml`): `Antananarivo Avaradrano, Analamanga`. Its errors
   are those of `findPlace`.

## Errors

| Input                                                 | Code             |
| ----------------------------------------------------- | ---------------- |
| Not text (and not nothing, for `listPlaces`)          | `INVALID_TYPE`   |
| Empty, too long, wrong shape, unknown level or option | `INVALID_FORMAT` |
| Well formed code that is not in the list              | `UNKNOWN_PLACE`  |

## Sources

- OCHA COD-AB Madagascar, HDX dataset `cod-ab-mdg`, CC BY-IGO: <https://data.humdata.org/dataset/cod-ab-mdg>
  (24 regions, 120 districts, 1 645 communes, 17 465 fokontany, checked 2026-12-03). It is a UN
  humanitarian reference dataset, not a list published by the Malagasy government: the module
  never calls it "official".

## Recorded disagreements

- The dataset notes that levels 2 to 4 may have changed since its last review (March 2024).
  Commercial sources count 22 regions, 114 districts and 1 578 communes. The COD-AB is used as
  the single reference.
- CENI, number of voters per fokontany on 2023-08-01 (<https://www.ceni-madagascar.mg/wp-content/uploads/2023/08/NOMBRE-DES-ELECTEURS-PAR-FOKONTANY-DU-01-AOUT-2023.pdf>,
  checked 2026-12-03): 22 regions, 116 districts, 1 653 communes and 19 340 fokontany, names only
  and no codes. It is an electoral register, not a list of divisions, and it predates the region
  Ambatosoa. Only 10 822 of the 17 465 COD-AB name paths appear in it, partly because the same
  names are spelled differently (Roman numerals against ordinals, for example). The 1 875 fokontany
  difference is open: COD-AB may be incomplete, or the two may count differently.

## Recorded decisions

- 2026-12-03, project lead: COD-AB is the reference and stays the only data source. Names, not
  codes, are what a form shows and stores; the code is kept because 337 fokontany are called
  `Tanambao` and the code is the only way to tell them apart. An official list from INSTAT or
  the Ministry of the Interior would replace the data without changing the API.
- Postal codes and the written order of a postal address are not part of this module: no
  official source has been found yet. Open, waiting for the project lead.
