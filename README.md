# freesoundorg-downloader-python

Command-line client for downloading sounds from Freesound.org with your own
account. Authentication uses a normal browser login instead of an API key:
the tool opens a Chromium-based browser, you sign in, and the session cookies
are saved and reused for later requests.

![Console session: browser login, then downloads by URL and by ID](screenshot.png)

## Features

- Browser-based login through the Chrome DevTools Protocol (`nodriver`); no
  Selenium, no WebDriver binary, no API key.
- Picks the first available Chromium browser: Chrome, Edge, Brave, Opera, Chromium.
- Session cookies are stored and validated on start; login is repeated only
  when they expire.
- Interactive console with history (`prompt_toolkit`): paste a sound URL or ID.
- Requests are rate-limited to stay within fair use.

## Install

```bash
git clone https://github.com/nordost8/freesoundorg-downloader-python.git
cd freesoundorg-downloader-python
pip install -r requirements.txt      # or: ./install.sh, or: pip install -e .
```

## Usage

```bash
python freesound_downloader.py                    # interactive console
python freesound_downloader.py --output ./sounds  # custom download folder
```

In the console:

| Input | Action |
| --- | --- |
| `https://freesound.org/people/<user>/sounds/<id>/` or `<id>` | Download the sound |
| `help`, `clear`, `exit` | Console commands |

## How it works

1. Load saved cookies and check the session against Freesound.
2. If the session is missing or expired, open the browser and wait for login.
3. Capture the session cookies after login and store them locally.
4. Use the session for downloads, with delays between requests.

## Limitations and roadmap

- Downloads one sound at a time. Bulk download, packs, and search are planned.
- Requires a Chromium-based browser; Firefox is not supported.
- Tested on Ubuntu 24.04 with Python 3.12.

## Terms

Independent project, not affiliated with Freesound.org. Respect the
Freesound terms of service and the license of each sound.

## License

MIT. See [LICENSE](LICENSE).
