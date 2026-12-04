# michaelhomere-spec.github.io

The top of this GitHub Pages address. It exists for one file:
`.well-known/assetlinks.json`, which tells Android and Chrome that the
**Quick Sign** Android app (`com.sotrel.quicksign`) belongs to this site.
Chrome hands a PDF opened with Quick Sign ("Open with") to the page only
after this check passes. Quick Sign itself is the `Quiksign` repo,
served at https://michaelhomere-spec.github.io/Quiksign/.

- Each Quick Sign app build has its own key. Add the new fingerprint
  (in each release's notes) to `sha256_cert_fingerprints`; keep the old
  ones until no installed app uses them.
- `.nojekyll` keeps GitHub Pages from hiding the `.well-known` folder.
