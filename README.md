<div align="center">

# Tori Automation

**Tori.fi listings ranked by real distance, and your own ad published with one command.**

[![Runs on Python 3.10+](https://img.shields.io/badge/runs_on-Python_3.10%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![No server](https://img.shields.io/badge/server-none-34A853)](#why-you-can-trust-it)
[![Status: early development](https://img.shields.io/badge/status-early_development-F29900)](#status)
[![MIT License](https://img.shields.io/badge/license-MIT-9AA0A6)](LICENSE)

<img src="docs/hero.svg" alt="One command ranks Tori.fi listings by real distance from you, and another fills in and publishes your own ad" width="100%">

</div>

This is for people who buy and sell on [Tori.fi](https://www.tori.fi), Finland's main second-hand marketplace. It does two jobs: it searches Tori and sorts the results by how far each item really is from your address, and it fills in and publishes your own listing, photos included. It is plain Python that runs on your computer and uses your own Tori login, in a browser window you can watch.

## Status

Version 0.1.0. It was built and checked against the live site, and Tori can change its pages at any time.

| Part | State |
|---|---|
| Search, each listing's coordinates, distance ranking | ✓ works |
| Listing form: category, condition, material, title, description, postcode, dimensions, photos | ✓ works |
| Price | ✓ works, and is read back from Tori after publishing |
| Delivery, package and publish steps | ✓ works: one command publishes |
| Deleting an ad | ✕ not scripted: delete it by hand on Tori |

The full list and its history are in [docs/status.md](docs/status.md).

## How it works

<img src="docs/how-it-works.svg" alt="Search reads Tori's public pages straight from your computer, while creating a listing goes through a separate Chrome that you logged in to Tori" width="100%">

Search needs no browser, because Tori's search pages are plain web pages. Creating a listing needs your login, and the tool gets it from a Chrome profile of its own: Chrome [ignores the debugging switch](https://developer.chrome.com/blog/remote-debugging-port) on your everyday profile, and a copied profile does not keep its logins. The tool talks to that Chrome directly over the DevTools Protocol, with no Selenium or Playwright, so there are no pixel clicks and no file dialogs. The details are in [docs/internals.md](docs/internals.md).

## See what is really close

<img src="docs/real-distance.svg" alt="Two listings both say Helsinki: the one whose own map pin is inside your radius goes on the shortlist, and the far one is kept but marked excluded" width="100%">

Tori's search results carry no coordinates, and its own radius filter works city by city. So the tool opens each listing's page, reads the coordinates of its map pin and measures the straight-line distance from your address. Listings that are too far, too expensive or reserved are not dropped: they stay in the result marked `excluded`, so you can always check the shortlist.

## Why you can trust it

| | |
|---|---|
| 🏠 **Runs on your computer** | No server, no API keys and no account except your own Tori login. The one dependency is `websockets`, named in [`requirements.txt`](requirements.txt). |
| 🔑 **It acts as you on Tori** | The DevTools connection can do anything you can do in that browser window: read every page, click, type, upload files and send requests as you. The code uses it to fill the listing form, upload the photos you name and publish ([`tori/listing.py`](tori/listing.py#L460-L470)). It has no code that reads cookies or passwords, opens your messages or deletes an ad. |
| 🧱 **A separate Chrome, open only to your computer** | The tool starts Chrome with its own profile folder and a debugging port bound to `127.0.0.1` ([`tori/browser.py`](tori/browser.py#L43-L57)), so your everyday Chrome and its other logins are out of reach. While that window is open, any program on your computer can use the port. Close the window when you are done. |
| 🌐 **Three places it talks to** | tori.fi, that local Chrome, and OpenStreetMap's Nominatim, which gets only the address you pass to `--near` ([`tori/search.py`](tori/search.py#L48-L57)). Nothing is sent anywhere else. |
| 💶 **It never chooses a paid package** | It picks the free *Basic* package and has no code for a payment page ([`tori/listing.py`](tori/listing.py#L387-L452)). If Basic fails to register, it clicks the button Tori then shows, *Siirry maksamaan* (go to pay), and stops there. The repair commands rewrite one request: Tori's own save for the ad you name ([`tori/price.py`](tori/price.py#L73-L76)). |

## Install in 5 minutes

You need: Python 3.10 or newer, Google Chrome or Chromium, and a Tori account if you want to create listings.

1. Get the code: `git clone https://github.com/hamadsec/tori-automation`, then `cd tori-automation`.
2. Install the one dependency: `pip install -r requirements.txt`.
3. Start the tool's own Chrome: `python -m tori.cli browser`.
4. Log in to Tori in that window. Tori emails you a one-time code, so this step needs you. The login is kept for later runs.
5. Check the setup: `python -m tori.cli doctor`.

Done. `doctor` prints `ok` on every line and ends with "All good". Search alone needs only steps 1 and 2. Examples for every command are in [docs/usage.md](docs/usage.md).

**To remove it:** close the tool's Chrome window, then delete the cloned folder and the profile folder `~/.tori-automation`, which holds your Tori login. Run `pip uninstall websockets` if nothing else uses it. Ads you published stay on Tori until you delete them there.

## Commands

Run each one as `python -m tori.cli <command>`.

| Command | What it does |
|---|---|
| `browser` | Starts the tool's own Chrome so you can log in to Tori. |
| `doctor` | Checks Python, the dependency, Chrome, the connection and the login. |
| `search "<words>"` | Searches Tori and prints the listings, nearest first. Needs no browser. |
| `categories` | Prints the live category lists and number fields. Each run opens a new draft ad. |
| `create` | Fills the listing form and publishes it. With `--dry-run` it stops before submitting. |
| `screenshot` | Saves a full-page picture of the current tab, to check a `--dry-run`. |
| `fix-price` | Sets the price of an ad that already exists, and shows it before and after. |
| `fix-fields` | Repairs the postcode, location or dimensions of an ad that already exists. |

`targets` lists the tabs the tool can see.

## Settings

Flags go on the command line. The last three rows are environment variables.

| Setting | Default | What it does |
|---|---|---|
| `--near` | none | `search`: your starting address. Always pass it, or `--lat` and `--lon`. |
| `--radius` | `5.0` | `search`: kilometres. Listings further away are marked excluded. |
| `--category` | a backpack category | `create`: the three Finnish category labels, comma-separated. Always pass it. |
| `--postcode` | `00100` | `create`: sets where the ad is located. |
| `--dry-run` | off | `create`: fill the form and stop before submitting. |
| `TORI_PROFILE` | `~/.tori-automation/chrome` | Folder of the tool's own Chrome profile. |
| `TORI_PORT` | `9222` | The local debugging port. |
| `CHROME_PATH` | found automatically | Where Chrome is, if it is not in a usual place. |

Every flag is listed in [docs/usage.md](docs/usage.md#all-flags).

## Good to know

- **Without `--dry-run`, `create` publishes.** Run it with `--dry-run` the first time, then look at the form with `screenshot`.
- **A price can fail silently.** Tori does not validate the price, so an ad whose price did not register goes live at 0 €. The tool writes the price twice and reads it back from Tori after publishing. If it prints `FAIL`, run the `fix-price` command it shows you.
- **Postcode and dimensions can fail the same way.** Check the published ad at [tori.fi/my-items](https://www.tori.fi/my-items) and repair it with `fix-fields`. The whole story is in [docs/LIMITATIONS.md](docs/LIMITATIONS.md).
- **Search and write in Finnish.** Tori's listings are indexed in Finnish, and category names are matched by their Finnish text. Find the right ones with `categories`.
- **Distances are approximate, and each listing costs one request.** Map pins are neighbourhood-level, so trust a distance to a few hundred metres. Use `--pages` to limit a broad search, and geocode once: Nominatim allows [one request a second](https://operations.osmfoundation.org/policies/nominatim/).
- **Automating a marketplace is your decision.** This is for personal use on your own account. Read Tori's terms, and expect a redesign of the listing form to break [`tori/page.py`](tori/page.py).

## Roadmap

Contributions are welcome, in this order. Please keep it free of Playwright and Selenium: raw DevTools keeps the dependency list to one package.

1. Scripting ad deletion. What has been ruled out is in [docs/LIMITATIONS.md](docs/LIMITATIONS.md).
2. A responder or listener for seller messages.
3. Keeping up with Tori's form changes.

## Found a problem?

[Open an issue](../../issues) and say what you ran, what you saw and what you expected.

## License

[MIT](LICENSE)
