# How it works, in detail

The picture and the short version are in the [README](../README.md#how-it-works). Every dead end worth
not repeating is in [FINDINGS.md](FINDINGS.md) and [LIMITATIONS.md](LIMITATIONS.md).

Both halves are plain Python. The only third-party dependency is `websockets`: no Selenium, no
Playwright, no clicking pixels, and no native file dialogs.

## Search

Tori's search pages are server-rendered, so plain HTTP works. The results are in an embedded JSON-LD
`ItemList`, nested under `mainEntity.itemListElement` (the top-level `itemListElement` is only
breadcrumbs). Search HTML has no location data, so each detail page is fetched in a thread pool for its
own coordinates, postal area and flags. Coordinates come out of the embedded static-map URL; the location
object is a double-escaped JS string, so it is flattened before parsing. Distances are haversine from an
origin you geocode once.

Tori's own radius filter is city-granular, and the search HTML carries no coordinates at all. That is why
the tool measures each listing itself. The code is [`tori/search.py`](../tori/search.py).

## Create

The form is a client-side app and its controls live **inside shadow roots**, so `document.querySelector`
finds nothing and every helper walks shadow roots recursively ([`tori/page.py`](../tori/page.py)).
Category pickers are real `<select>` elements that appear one after another (Osasto → Alaluokka →
Tuoteryhmä, then Kunto and, depending on the category, Materiaali, Sukupuoli, or the
Korkeus/Leveys/Syvyys trio) and they all share the id `select_id`, so they are addressed by option text
instead. The numeric fields are `<w-textfield>` custom elements whose label is an **attribute on the
host**, so they are addressed by label too, as `w-textfield[label="Hinta"]`, never by position. The photo
input is a real `input[type=file]`, uploaded with `DOM.setFileInputFiles` and an `objectId`, which is why
there is no file dialog in this tool at all.

Three things about the funnel are easy to get wrong, and all of them fail *silently*:

- The **description** is only accepted via `Input.insertText` on the right textarea. Every uploaded photo
  adds its own caption box, so "the first textarea" is a photo caption. Put your text there and the
  description stays required forever.
- The **pickup-only delivery radio is not pre-selected**. With no radio checked, *Jatka* refuses to
  advance and shows nothing.
- The **price is neither required nor validated**, so an ad whose price did not register publishes at
  0 €. The code writes it into the field *and* Tori's save request, then reads it back from the API after
  publishing. See [LIMITATIONS.md](LIMITATIONS.md), section 0.

The **postcode and dimensions** fail the same silent way, and position-addressed fields made it worse on
the categories that ask for dimensions: the price landed in Korkeus and the postcode in Leveys, leaving
the ad at the seller's profile location with nonsense measurements. Fixed by addressing fields by label,
and repairable with `fix-fields`. See [LIMITATIONS.md](LIMITATIONS.md), section 0b.

Selectors are text- and structure-based, not id-based, which is more durable. A redesign of the create
page will still break [`tori/page.py`](../tori/page.py).
