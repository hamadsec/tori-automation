# Using Tori Automation

Every command runs as `python -m tori.cli <command>` from the repo folder. What works today and what
does not is in [status.md](status.md).

- [Set up the browser](#set-up-the-browser)
- [Search](#search)
- [Create a listing](#create-a-listing)
- [Find the category path](#find-the-category-path)
- [Repair an ad that is already live](#repair-an-ad-that-is-already-live)
- [All flags](#all-flags)
- [Environment variables](#environment-variables)

## Set up the browser

Chrome changed two things that break the obvious approach, so read this before filing a bug:

1. **`--remote-debugging-port` is silently ignored on the default Chrome profile** (Chrome 136 and
   later, a security default, described in
   [Chrome's own announcement](https://developer.chrome.com/blog/remote-debugging-port)). The port only
   opens when you pass an explicit non-default `--user-data-dir`.
2. **Copying your existing Chrome profile does not carry the login.** Chrome's app-bound cookie
   encryption invalidates cookies on a profile copy, so you land on the login page.

So the tool uses its own Chrome profile and you log in to Tori in it **once**:

```bash
python -m tori.cli browser
```

That launches Chrome with the debug port on `127.0.0.1:9222` and its own profile
(`~/.tori-automation/chrome`, override with `$TORI_PROFILE`). Log in to Tori in that window. The login is
an email one-time code, so it needs a human. The session then persists across runs.

Check the whole setup (Python version, `websockets`, Chrome, the port, an open tori.fi tab, the login):

```bash
python -m tori.cli doctor
```

List the tabs the tool can see, to verify the connection at any time:

```bash
python -m tori.cli targets
```

The commands act on the open tori.fi tab. If no tab is on tori.fi they use the first tab of that Chrome
([`tori/cdp.py`](../tori/cdp.py#L45-L57)).

## Search

Search in **Finnish**. Tori's inventory is indexed in Finnish even when your browser auto-translates the
page.

```bash
python -m tori.cli search "kenkäteline" --near "Kallio, Helsinki, Finland" --radius 5
```

```
53 results, 1 shown (origin 60.18413,24.95021, radius 5.0 km)

  1.            3.34 km     20 €  Helsinki, Kallio, Uusimaa
     Kenkäteline
     https://www.tori.fi/recommerce/forsale/item/<id>
```

Options: `--radius` (km), `--max-price`, `--pages`, `--all` (include excluded rows), `--json out.json`,
or pass `--lat/--lon` instead of `--near`. Pass one of the two: without them the origin is a fixed point
built into [`tori/cli.py`](../tori/cli.py#L440-L441), which is almost certainly not where you are.

Rows are sorted by distance, then price, with excluded rows last
([`tori/search.py`](../tori/search.py#L177-L185)). A row is excluded when it is outside the radius, above
`--max-price`, or reserved. Out-of-radius and reserved items are kept and flagged `excluded` instead of
dropped, so a shortlist can always be audited. Marketplace map pins are neighbourhood-level: treat
distances as accurate to a few hundred metres.

A shortlist costs one web request per listing, because the location lives only on the item page. On a
broad query that is hundreds of requests: use `--pages` to bound it.

As a library:

```python
from tori import search

origin = search.geocode("Kallio, Helsinki, Finland")   # geocode once, reuse
rows = search.shortlist("kenkäteline", origin, radius_km=5, max_price=50)

for r in rows:
    if not r["excluded"]:
        print(r["distance_km"], "km", r["price_num"], "€", r["postal_name"])
        print("  ", r["url"])
```

## Create a listing

```bash
python -m tori.cli create \
    --title "Nahkainen reppu, ruskea nahka, nyöri- ja solkikiinnitys" \
    --price 25 \
    --desc-file description.txt \
    --images photo1.jpg photo2.jpg \
    --category "Vaatteet, kosmetiikka ja asusteet,Laukut ja lompakot,Reput" \
    --postcode 00100 --condition "Hyvä" --material "Nahka" \
    --dry-run
```

`--dry-run` fills the form and stops before submitting. **Use it the first time so you can look at the
result.** To look at a `--dry-run` fill before publishing, screenshot the form:

```bash
python -m tori.cli screenshot --out /tmp/tori-form.png
```

**Drop `--dry-run` and this command publishes.** It continues through the delivery step (pickup only),
picks the free **Basic** package, and publishes, with no manual clicks. On success it prints
`PUBLISHED — ad <id>` (the ad shows as *Under review* until Tori approves it) followed by a price
read-back straight from Tori's API:

```
  ok  price verified: ad <adId> stores 15 €
```

If that line says `FAIL` instead, the printed `fix-price` command repairs it. A changed URL is not proof
of anything on its own: confirm the ad independently at <https://www.tori.fi/my-items>.

If the Basic package does not register, Tori's publish button still reads *Siirry maksamaan* ("go to
pay"). The code clicks that button as its second attempt and then stops; it has no code for a payment
page ([`tori/listing.py`](../tori/listing.py#L442-L452)). If the command ends with
`Stopped before publishing`, look at the browser window before doing anything else.

Write the title and description in Finnish; the audience is Finnish-language.

`--postcode` sets the ad's location. It is the field that decides whether the ad sits where the item is
or at your Tori profile's default location, so read the stored ad back and check `address.postalcode`.

Add `--height/--width/--depth` (cm) on the categories that show `Korkeus`/`Leveys`/`Syvyys` (e.g.
`Koti ja sisustus,Pöydät ja tuolit,…`, `Koti ja sisustus,Hyllyt ja lipastot,…`). On categories without
them the fields are skipped with a note, not an error.

As a library:

```python
import asyncio
from tori import browser, listing

browser.ensure_running()                     # dedicated Chrome + debug port

item = listing.Listing(
    title="Ruskea nahkainen reppu",
    price="25",
    description=open("description.txt", encoding="utf-8").read(),
    images=["photo1.jpg", "photo2.jpg"],
    postcode="00100",
    category=("Vaatteet", "Laukut ja lompakot", "Reput"),   # Osasto / Alaluokka / Tuoteryhmä
    condition="Hyvä",
    material="Nahka",
    dimensions={"Korkeus": 45, "Leveys": 92, "Syvyys": 55},  # only where the category asks
)
print(asyncio.run(listing.create(item, dry_run=True)))
```

The same shape as a file is in [`examples/listing.json`](../examples/listing.json). Options are matched by
their **visible Finnish text**, so they survive Tori renumbering its category ids. Exact match first,
then prefix: `"Vaatteet"` resolves to `"Vaatteet, kosmetiikka ja asusteet"`.

## Find the category path

Always pass `--category`. Without it every ad is filed under the default bag category
([`tori/listing.py`](../tori/listing.py#L29)). The path is the three visible Finnish labels,
comma-separated (Osasto, Alaluokka, Tuoteryhmä), e.g. for a houseplant:

```
--category "Piha ja remontointi,Piha ja puutarha,Kasvit ja istutus"
```

Do not guess a path: print the live tree, one level at a time, with

```bash
python -m tori.cli categories                                  # Osasto
python -m tori.cli categories "Koti ja sisustus"               # Alaluokka
python -m tori.cli categories "Koti ja sisustus" "Valaisimet"  # Tuoteryhmä + Kunto
```

It also lists the labelled number fields, which is how you find out whether the category asks for
`Korkeus/Leveys/Syvyys`. Each run opens a new draft ad. That is harmless, but do not reuse those ids.
Paths already checked against the live form are listed in [FINDINGS.md](FINDINGS.md#verified-category-paths).

## Repair an ad that is already live

The price of an ad that already exists can be corrected with:

```bash
python -m tori.cli fix-price --ad <adId> --price 50
```

The postcode and the dimension fields can fail the same silent way as the price (see
[LIMITATIONS.md](LIMITATIONS.md), sections 0 and 0b). An ad that is already wrong can be repaired:

```bash
python -m tori.cli fix-fields --ad <adId> --postcode <postcode> \
    --postalname "<City, District, Region>" --lat <latitude> --lon <longitude> \
    --height 45 --width 92 --depth 55
```

`--postalname` is the postal name as Tori prints it, in the form `"Helsinki, Kallio, Uusimaa"`. Both
commands open the ad's edit form, rewrite Tori's own save request for that one ad, and print the values
before and after. Always read the stored ad back: the form is not evidence.

## All flags

`search "<words>"` ([`tori/cli.py`](../tori/cli.py#L437-L447))

| Flag | Default | What it does |
|---|---|---|
| `--near` | none | Address to turn into the starting point (sent to OpenStreetMap Nominatim). |
| `--lat`, `--lon` | a fixed built-in point | Starting point as coordinates, used when `--near` is not given. |
| `--radius` | `5.0` | Kilometres. Listings further away are marked excluded. |
| `--max-price` | none | Euros. Listings above it are marked excluded. |
| `--pages` | every page | How many result pages to read. |
| `--all` | off | Also print the excluded rows. |
| `--json` | none | Write the printed rows to this file. |

`create` ([`tori/cli.py`](../tori/cli.py#L449-L465))

| Flag | Default | What it does |
|---|---|---|
| `--title` | required | The ad's title. |
| `--price` | required | Price in euros. |
| `--desc`, `--desc-file` | empty | The description, as text or as a UTF-8 file. |
| `--images` | none | Photo files to upload. |
| `--postcode` | `00100` | Sets the ad's location. |
| `--category` | `Vaatteet, Laukut ja lompakot, Reput` | Comma-separated category path. |
| `--condition` | none | The *Kunto* option, e.g. `"Hyvä"`. |
| `--material` | none | The *Materiaali* option, e.g. `"Nahka"`. |
| `--height`, `--width`, `--depth` | none | Centimetres, only on categories that ask. |
| `--dry-run` | off | Fill the form but do not submit. |

`categories [choice ...]` takes the category choices already made. `screenshot` takes `--out` (default
`tori-form.png`). `fix-price` takes `--ad` and `--price` (both required). `fix-fields` takes `--ad`
(required) and any of `--postcode`, `--postalname`, `--lat`, `--lon`, `--height`, `--width`, `--depth`.
`browser`, `doctor` and `targets` take no flags.

## Environment variables

| Name | Default | What it does |
|---|---|---|
| `TORI_PROFILE` | `~/.tori-automation/chrome` | Folder of the tool's own Chrome profile ([`tori/browser.py`](../tori/browser.py#L43-L45)). |
| `TORI_PORT` | `9222` | Local debugging port, so several profiles can run side by side ([`tori/cdp.py`](../tori/cdp.py#L13-L21)). |
| `CHROME_PATH` | found automatically | Path to Chrome or Chromium when it is not in a usual place ([`tori/browser.py`](../tori/browser.py#L22-L40)). |
