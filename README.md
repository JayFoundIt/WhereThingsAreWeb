# wherethingsare.at

Home page for Jay: Where Things Are and its sister apps Wren and Robin. Plain static files, no build step.

- `index.html` is the home page: Jay (blue), Wren (green), Robin (red) and Magpie (violet) side by side on
  wide screens, two by two below 1500 px, stacked on phones. Styles
  and the German/English switch are inline. Nothing is loaded from other hosts.
- `privacy.html` and `imprint.html` (Datenschutz, Impressum) hold both languages; a German browser
  gets German, the links at the top switch. They share `legal.css`.
- `downloads/Wren-<version>.zip` is the notarized Mac build of Wren, zipped with
  `ditto -c -k --sequesterRsrc --keepParent Wren.app Wren-<version>.zip` (keeps the signature and the
  stapled ticket). For a new version, add the new zip and change the link and the size on the page.
- `downloads/Robin-1.0.zip` is Robin's first Mac build, zipped the same way. From 1.1 on,
  `downloads/robin/` holds Robin's zips, release notes and Sparkle's `appcast.xml`, written by
  `scripts/release.sh` in Robin's repository, which also writes `robin-releases.html` and the version
  line in Robin's section.
- `downloads/hummingbird/` holds Hummingbird's alpha: zips, release notes and Sparkle's `appcast.xml`, and
  `downloads/Hummingbird-latest.zip` is the newest, the link handed out. They're written by
  `scripts/release.sh` in Hummingbird's repository, which also writes `hummingbird-releases.html`. The home
  page doesn't offer Hummingbird: the alpha is a development build that runs only on registered Macs.
  `hummingbird-512.png` (cut from that repository's `Icon/hummingbird.png`) is for the What's new page.
- Magpie (violet) is the fourth section of the home page. `downloads/magpie/` holds `Magpie-<version>.zip`
  (the notarized Mac build from `Scripts/release.sh` in Magpie's repository, zipped like Wren's), the Linux
  daemon as `magpied-<version>-linux-<arch>.tar.gz` for amd64, arm64, armhf and 386 with `SHA256SUMS`
  (from `make -C Daemon dist` there). `magpie.html` is the install guide in both languages, and
  `magpie-512.png` is cut from that repository's `Art/Magpie.png` with its white margin cropped off. For a
  new version, replace the files and change the links, version and sizes in `index.html` and `magpie.html`.
- Jay's beta is on TestFlight: https://testflight.apple.com/join/M3QuCw3m
- `404.html` is what GitHub Pages serves for unknown paths.
- `CNAME` tells GitHub Pages the custom domain. `.nojekyll` switches off Jekyll.
- Jay's icons are scaled from `App/Assets.xcassets/AppIcon.appiconset/icon-1024.png` in its
  repository, `wren-512.png` from Wren's `Apps/iOS/Assets.xcassets/AppIcon.appiconset/icon-1024.png`,
  `robin-512.png` from Robin's `Robin/Assets.xcassets/AppIcon.appiconset/icon_512x512@2x.png` (its
  transparent macOS margin cropped off).
- `favicon-32.png`, `apple-touch-icon.png` (on a light background, as iOS fills transparency with black)
  and `birds-192.png`/`birds-512.png` (for the web manifest) show the three birds' heads together,
  composed from the three icons.

Preview locally:

```bash
python3 -m http.server 8765
```

Hosted on GitHub Pages from the `main` branch, root folder.
