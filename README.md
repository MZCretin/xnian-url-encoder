# URL Encoder and Decoder

Percent-encode a single query value or decode a URL component, including spaces and non-Latin text.

**[Try the live online demo](https://xnian.app/text/url-encoder/?utm_source=github&utm_medium=referral&utm_campaign=url_encoder)**

## Run locally

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open http://localhost:4321/. Use `npm run build` to generate a static site in `dist/`.

## How to use the URL Encoder and Decoder

1. **Try it.** Replace the sample with your text. Check the result before copying or downloading it.

## Frequently asked questions

### What should I check when using URL Encoder and Decoder?

Encode one query value at a time. Encoding a whole address will also escape the URL separators. A plus sign stays literal when decoding. Example — A B+C → A%20B%2BC

## License

[MIT](LICENSE). Third-party npm packages retain their own licenses.
