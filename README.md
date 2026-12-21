# tm-player

TM Player - a small IPTV player for LG webOS TVs, and the Homebrew Channel repository that delivers its updates.
The same source also builds a Samsung (Tizen) copy of the app.

This repository holds **only the published feed**: `repo.json`, `manifest.json`, the signed-off `.ipk` files and the two icons. The app source is not here.

Homebrew Channel on the TV reads this file:

```
https://raw.githubusercontent.com/tahamohamed1911/tm-player/main/repo.json
```

Short link for typing on a TV remote: `https://is.gd/tmplayer`

---

## 1. Where the source lives

The working copy on the build machine has this layout:

```
app/                    the app itself - the ONLY place to edit
  appinfo.json          webOS manifest; its "version" is the release version
  index.html, js/, css/, img/, lib/, data/, icons
tizen/app/              generated Samsung copy (never edit by hand)
tools/mkrepo.js         writes repo.json + manifest.json from an ipk
tools/build-samsung.sh  rebuilds the Samsung zip from app/
test/                   mock Xtream panel, mock TMDB, browser test scripts
dist/                   built ipk files and the Samsung zip
```

`app/` is shared by both builds, so a change made there reaches the LG TV and the Samsung TV from one edit.

## 2. Build the webOS app (ipk)

The webOS CLI is `ares-package` (from the `@webosose/ares-cli` npm package).

```
cd <working copy>
rm -f dist/com.taha.tmplayer_<version>_all.ipk
ares-package app -o dist
```

Output: `dist/com.taha.tmplayer_<version>_all.ipk`.

`ares-package` minifies the JavaScript inside the ipk. Always test the **unpacked ipk**, not the source tree, before publishing: an ipk is an `ar` archive whose `data.tar.gz` member holds `usr/palm/applications/com.taha.tmplayer/`. Extract that directory and open its `index.html` in the tests.

## 3. Build the Samsung copy (zip)

```
bash tools/build-samsung.sh
```

It copies `js/ css/ img/ lib/ data/ index.html` and the three icons from `app/` into `tizen/app/`, rewrites the `version` in `tizen/app/config.xml` to match `app/appinfo.json`, and writes `dist/tm-player-samsung.zip`.

Signing and installing on a Samsung TV needs Tizen Studio, a certificate profile and the TV in Developer Mode; `tizen/build-and-install.sh` does build + sign + install in one step, and `tizen/INSTALL.md` is the step-by-step guide.

**Rule: both builds carry the same version number and are built from the same `app/`.** Never ship one without the other.

## 4. Regenerate the feed files

`repo.json` and `manifest.json` are generated, never hand-written:

```
node tools/mkrepo.js https://raw.githubusercontent.com/tahamohamed1911/tm-player/main /tmp/repo-<version>
```

That writes `repo.json`, `manifest.json`, `icon160.png`, `icon400.png` and a copy of the ipk into the target directory. Then add a cache-buster to the ipk link in **both** files:

```
"ipkUrl": "https://raw.githubusercontent.com/tahamohamed1911/tm-player/main/com.taha.tmplayer_<version>_all.ipk?v=<version>"
```

### What must match, every time

| Field | Where | Value |
| --- | --- | --- |
| `version` | `app/appinfo.json`, `repo.json` (inside `packages[0].manifest`), `manifest.json`, `tizen/app/config.xml`, the ipk file name | the same version string |
| `ipkSize` | `repo.json`, `manifest.json` | exact byte size of the ipk |
| `ipkHash.sha256` | `repo.json`, `manifest.json` | `sha256sum` of the ipk |
| `ipkUrl` | `repo.json`, `manifest.json` | the ipk file name at the raw URL, plus `?v=<version>` |

If the ipk is rebuilt for any reason, its size and sha256 change: rerun `mkrepo.js`. Never edit a hash by hand.

## 5. Publish, in this order

Upload in **one commit** so the feed never points at a file that is not there yet:

1. `com.taha.tmplayer_<version>_all.ipk`
2. `manifest.json`
3. `repo.json`
4. `icon160.png` and `icon400.png` (only when the icon changed)

Commit message: `TM Player <version>`.

Then verify from outside GitHub, not from the upload page:

```
curl -s "https://raw.githubusercontent.com/tahamohamed1911/tm-player/main/repo.json?v=<version>"
curl -s "https://raw.githubusercontent.com/tahamohamed1911/tm-player/main/manifest.json?v=<version>"
curl -sL "https://raw.githubusercontent.com/tahamohamed1911/tm-player/main/com.taha.tmplayer_<version>_all.ipk?v=<version>" -o /tmp/dl.ipk
sha256sum /tmp/dl.ipk
```

The version in both JSON files must be the new one, and the downloaded file's sha256 must equal `ipkHash.sha256`. Only then is the release live.

### Updating a TV

Homebrew Channel does not refresh a repository on its own. On the TV: remove the TM Player repository entry, add `https://is.gd/tmplayer` again, open TM Player and choose Update. The saved server, username, password and TMDB key stay on the device and survive the update.

## 6. Tests

`test/` contains a mock Xtream panel and a mock TMDB server plus browser scripts (puppeteer-core driving the local Chrome). Two mocks must be running first:

```
PORT=8090 node test/mock-xtream.js &
PORT=8099 node test/mock-tmdb.js &
node test/e2e-home.js
```

Test scripts that spawn their own mocks say so at the top. Point a test at a packaged build by replacing its `APP` constant with the extracted `index.html` path.

## 7. Credentials

Nothing in this repository and nothing inside the ipk or the zip contains a server address, a username, a password, a TMDB key or an OMDb key. They are typed on the device and stored there only. Keep it that way: no test file, log, screenshot or commit may carry them.
