# Translations

The module's texts, as XLIFF 2.0 files named after its domain (`my_module`, the `NAMESPACE` of the module class):

| File | Holds |
| --- | --- |
| `my_module.en.xlf` | Every text, in English. This is the source: the English text is also the key. |
| `my_module.<lang>.xlf` | Every text in another language, as its main country writes it, for example `my_module.pt.xlf` (Portugal). |
| `my_module.<lang>-<REGION>.xlf` | Only the texts that differ in one region, for example `my_module.pt-BR.xlf` for Brazil. It may be empty, like `my_module.en-GB.xlf`. |

A region people read in gets the region's text, then the language's, then English. Spanish of the Americas also looks
in `my_module.es-419.xlf` (Latin America) before `my_module.es.xlf`.

Mark each translation `state="translated"` until a fluent speaker has reviewed it, then `state="final"`.
`composer check` runs `vendor/bin/sightpress-translations translations:check`, which fails on a missing translation, a
region file that repeats its language, or a translation that lost a `{value}`; add `--report` to see how much is
reviewed. See the [translations reference](https://docs.sightpress.org/latest/reference/translations/).
