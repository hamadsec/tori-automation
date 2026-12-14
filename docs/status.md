# Status in full

The short version is in the [README](../README.md#status). This is the full list, with the history that
explains it. Package version: 0.1.0 ([`pyproject.toml`](../pyproject.toml)).

| Area | State |
|---|---|
| Search harvest (JSON-LD) | ✓ works, paginated |
| Item coordinates, district, condition, reserved flag, shipping flag | ✓ works |
| Distance ranking with audit trail | ✓ works |
| Open the create form, pick category chain / condition / material | ✓ works |
| Title, **description**, postcode | ✓ works. Postcode is addressed by its label, and it is what sets the ad's location |
| **Korkeus / Leveys / Syvyys** (only on categories that ask) | ✓ works. `--height/--width/--depth`, addressed by label |
| **Price** | ✓ works and is verified after publishing. It is written into both the form field and Tori's own save request ([`tori/price.py`](../tori/price.py)), then read back from Tori's API. Price alone fails *silently* (an ad with no price goes live at 0 €), so never trust the form |
| **Photo upload** (bypasses the file dialog) | ✓ works |
| Steps after *Jatka* (delivery, package, **publish**) | ✓ scripted. One command publishes |
| Deleting an ad | ✕ not scripted. It needs a manual tap |

## What "works" means here

**One command takes a listing from an empty form to a live ad.** The price is written twice, into the
field and into the save request Tori sends (see [LIMITATIONS.md](LIMITATIONS.md), section 0), and then
read back from Tori's API, because a price that did not register publishes as 0 € with no error at all.
The price of an ad that already exists can be corrected with `fix-price`.

The **postcode and the dimension fields can fail the same silent way**, and on categories that ask for
`Korkeus`/`Leveys`/`Syvyys` they used to be written into the wrong boxes entirely (price → Korkeus,
postcode → Leveys), which left the ad in the seller's *profile* location with nonsense measurements.
Numeric fields are now addressed by their visible label, and an ad that is already wrong can be repaired
with `fix-fields`. See [LIMITATIONS.md](LIMITATIONS.md), section 0b. Always read the stored ad back: the
form is not evidence.

Both repair commands are shown in [usage.md](usage.md#repair-an-ad-that-is-already-live).

## What is not done

- **Deleting an ad is not scripted.** The confirmation dialog's button ignores programmatic, shadow-inner
  and trusted coordinate clicks. Delete from the Tori UI by hand. What has been ruled out is in
  [LIMITATIONS.md](LIMITATIONS.md), section 3.
- There is no responder or listener for seller messages.

## Contributing

The most useful contributions, roughly in order:

1. Scripting ad deletion (see [LIMITATIONS.md](LIMITATIONS.md) for what has been ruled out).
2. A responder/listener for seller messages.
3. Keeping up with Tori's form changes.

Please keep the "no Playwright/Selenium" property if you can: raw CDP keeps the dependency list to one
package.
