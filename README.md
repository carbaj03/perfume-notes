# Perfume notes as each brand publishes them

1,117 perfumes by 123 brands, with the notes each brand gives on its own site, the page they come from and the day we
read it. Read between 5 October and 31 December 2026 by [Tramado](https://tramado.app), a perfume finder. No row comes
from a shop, a perfume community or another dataset.

| Note | Perfumes whose brand names it |
|---|---|
| Vanilla | 463 (41%) |
| Amber | 462 (41%) |
| Musk | 460 (41%) |
| Bergamot | 356 (32%) |
| Jasmine | 338 (30%) |
| Patchouli | 266 (24%) |
| Oud | 109 (10%) |

## The tables

| File | One row per | Rows |
|---|---|---|
| [perfumes.csv](perfumes.csv) | perfume, with its notes and the brand's page | 1,117 |
| [notes.csv](notes.csv) | note of a perfume, in the brand's words, in English and in Spanish | 8,971 |
| [tramado-notas-tiendas-2026-12.csv](tramado-notas-tiendas-2026-12.csv) | shop listing, compared with what the brand publishes | 618 |

UTF-8 with a byte order mark, so Excel shows the accents. `perfume_id` joins the first two.

### perfumes.csv

| Column | What it holds |
|---|---|
| `brand`, `perfume`, `concentration` | As the brand names them. Concentration is empty when the brand's page doesn't say it |
| `top_notes`, `heart_notes`, `base_notes` | The notes in the brand's words, separated by `; ` |
| `other_notes` | Notes the brand publishes without saying which level they belong to |
| `brand_page`, `read_on` | The page the notes come from, and the day we read it |
| `still_there_on_2026_12_31` | What we found when we opened that page again: `every note`, `most notes`, `few or none`, `did not open` or `not opened` |
| `tramado_page` | The perfume on Tramado |

### notes.csv

| Column | What it holds |
|---|---|
| `level` | `top`, `heart`, `base` or `not said` |
| `note_as_published` | The note in the brand's words and language |
| `note_in_english`, `note_in_spanish` | The common names we file it under, so that `Vanille` and `Bourbon Vanilla` count as one. Empty in 700 rows, where we have none |

### tramado-notas-tiendas-2026-12.csv

The table of our study of 32 shops, all in Spanish: <https://tramado.app/estudios/notas-tiendas?lang=en>. In 159 of its 618
listings, at least one of the brand's notes is missing.

| Column | What it holds |
|---|---|
| `perfume`, `brand`, `concentration` | The perfume, matched on all three |
| `brand_page` | The page of the brand its notes come from |
| `brand_notes_as_published`, `brand_notes_in_english` | The brand's notes, in its words and with one English name for each |
| `shop`, `shop_read_on` | A code for the shop, and the day it was read |
| `listing_notes_in_english` | The notes the listing names |
| `brand_notes_missing_from_listing` | The brand's notes that appear nowhere in the listing. Empty when none is missing |
| `read_by_hand` | Why a person read that listing: `missing note`, `random check` or `other`. Empty when only the program did |
| `listing_opened_30_dec`, `brand_page_showed_notes_30_dec` | Whether both pages were opened again on 30 December 2026 |

## Before you use it

- It isn't a sample of the market. Lattafa alone has 202 of the 1,117 perfumes and Afnan 74, so the shares above describe
  this table and nothing else.
- Brands publish the notes they choose, often only the main ones. A note that isn't there may still be in the perfume.
- A list of notes describes a smell. It isn't the ingredients list, and it's no use for an allergy.
- We opened the pages again on 31 December. 832 still showed every note, 14 most of them and 36 few or none. We don't know
  whether those 36 changed or draw the list in a way our program can't see. Another 146 didn't open, and 89 we left alone
  because their sites turn programs away.
- The 32 shops weren't picked at random, and a missing note doesn't make a shop wrong. The brand may have changed its list.

## Licence and how to cite

[CC BY 4.0](LICENSE). Use it, change it and publish it, also for money, as long as you say where it comes from. The licence
covers these tables. The names of brands and perfumes belong to their owners, and none of them took part in this.

> Tramado (2026). *Perfume notes as each brand publishes them* (version 2026-12-31) [Data set].
> https://github.com/carbaj03/perfume-notes

Tramado earns commission from some shops. None of the 32 shops in the study pays us. Corrections: hola@tramado.app.

## En español

1.117 perfumes de 123 marcas, con las notas que cada marca publica en su web, la página de donde salen y el día en que la
leímos. Cada nota va con las palabras de la marca y con su nombre en inglés y en español. No es una muestra del mercado,
porque 202 son de Lattafa. La tercera tabla compara 618 fichas de 32 tiendas con lo que publica la marca. Puedes usarlas y
publicarlas, también en un proyecto de pago, si dices de dónde salen.
