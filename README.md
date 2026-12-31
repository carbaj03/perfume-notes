# Perfume notes: what the brand publishes and what 32 shops list

618 shop listings compared with the notes each brand publishes, for 239 perfumes by 53 brands. In 159 of them, one in four,
at least one of the brand's notes is missing. Read in December 2026 by [Tramado](https://tramado.app).

- The study, with its method, its mistakes and what it can't say: <https://tramado.app/estudios/notas-tiendas?lang=en>
- The table: [tramado-notas-tiendas-2026-12.csv](tramado-notas-tiendas-2026-12.csv), one row per listing, UTF-8

| Note the brand publishes | Listings that don't name it |
|---|---|
| Patchouli | 40 of 208 (19%) |
| Tonka bean | 16 of 110 (15%) |
| Lavender | 13 of 86 (15%) |
| Vetiver | 14 of 101 (14%) |
| Vanilla | 14 of 219 (6%) |
| Musk | 12 of 255 (5%) |

## Columns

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

- The 32 shops, all in Spanish, weren't picked at random. With a similar set, the share would land between 20% and 32%.
- A missing note doesn't make the shop wrong. The brand may have changed its list, and many publish only the main notes.
- A list of notes describes a smell. It isn't the ingredients list, and it's no use for an allergy.
- You can use it and publish it. All we ask for is a link to the study.

Tramado earns commission from some shops. None of these 32 pays us. Corrections: hola@tramado.app.

## En español

618 fichas de 32 tiendas en español, comparadas con las notas que publica cada marca. En 159, una de cada cuatro, falta al
menos una. El pachulí no aparece en 40 de 208 y la vainilla, en 14 de 219. Cada tienda lleva un código, y que falte una nota
no quiere decir que la tienda se equivoque. Puedes usar la tabla y publicarla. Solo pedimos un enlace al estudio:
<https://tramado.app/estudios/notas-tiendas?lang=es>
