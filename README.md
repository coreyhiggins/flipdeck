# flipdeck

Turn any PDF into a page-turning flipbook, entirely in your browser.

Drop a file on the page and it is rendered with [pdf.js](https://mozilla.github.io/pdf.js/)
(Mozilla, MPL 2.0) and turned like paper. Nothing is uploaded: every byte of your PDF stays on
your device. A six-page sample deck is built in, so the page works as soon as it loads.

## Try it

Open the live page: **https://coreyhiggins.github.io/flipdeck/**

Or run it locally, no build step:

```
python -m http.server 8000     # or: npx http-server
# then open http://localhost:8000/
```

It is a single `index.html` with no dependencies to install. pdf.js is loaded from a CDN.

## Use

- Drag and drop a PDF, or click the drop zone to choose one.
- Turn pages with the Prev/Next buttons, the arrow keys, or by dragging a page edge.
- Auto-flip: pick an interval in the reader controls.

## Notes

- Independent study project, not affiliated with Issuu or any other publisher.
- The sample deck (`deck.pdf`) is generated with a small script and inlined into the page as
  base64, so the site is one self-contained file.

## License

MIT. See [LICENSE](LICENSE).