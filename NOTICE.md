# NOTICE

## Mozc

Mozc is developed by Google.

- Source: https://github.com/google/mozc
- License: BSD-3-Clause

Mozc dictionary data and source code have separate licensing terms. Refer to the original Mozc project for details.

## UT dictionaries

The UT dictionaries are provided by their respective authors.

- Source: https://github.com/utuhiro78
- Generated dictionary: `mozcdic-ut.txt`
- License information: Combined

The generated dictionary combines multiple dictionary sources. The original licensing terms of each source must be respected.

The following dictionary sources are available for selection in this project:

| Dictionary | License |
|---|---|
| jawiki | See the jawiki index section below |
| neologd | See the original project |
| personal_names | See the original project |
| place_names | See the original project |
| sudachidict | See the original project |
| edict2 |  CC BY-SA 4.0 |
| alt_cannadic | GPL-2.0 |
| skk_jisyo | GPL-2.0-or-later |

**EDICT2 license:**
https://www.edrdg.org/edrdg/licence.html

**Merge project:**
https://github.com/utuhiro78/merge-ut-dictionaries

**License information:**
https://github.com/utuhiro78/merge-ut-dictionaries/blob/main/LICENSE

The combined dictionary is generated locally during the package build.
Pre-generated combined dictionaries are not distributed by this project.

This follows the upstream project's distribution approach, in which individual dictionaries are provided separately and users generate the combined dictionary themselves.

## Dictionary processing

The dictionary merge process uses the following data:

| Source | License / terms | Usage |
|---|---|---|
| UT dictionary sources | Various; see individual projects | Dictionary entries |
| jawiki pages-articles multistream index | See the jawiki index section below | Word cost calculation |
| Mozc `dictionary*.txt` | Mixed | Duplicate word removal |
| Mozc `id.def` | BSD-3-Clause | Dictionary ID updates |

### jawiki index

Source:

https://download.wikimedia.org/jawiki/20261001/jawiki-20261001-pages-articles-multistream-index.txt.bz2

The index is used to calculate word costs during dictionary generation.

The original textual content of Wikipedia articles is licensed under:

- GNU Free Documentation License (GFDL)
- Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)

The applicability of these licenses to data extracted and used in dictionary generation, and to the resulting dictionary, has not yet been determined.

### Mozc dictionary data

Source:

https://github.com/google/mozc/tree/master/src/data/dictionary_oss

Mozc dictionary files are used for duplicate word removal and ID updates.

## Dictionary merge source code

The original dictionary merge source code is distributed under:

- Apache License, Version 2.0

Original copyright and license notices are retained in the source files.

The local implementation has been modified to support offline dictionary generation in the Void Linux package environment.

## License and attribution

This project combines software and dictionary data from multiple sources.

The license of each component remains governed by its respective original license and terms. This NOTICE does not replace or override those terms.

Please refer to the original projects and their license files for complete information.
