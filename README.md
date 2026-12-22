# Crypto Price Tracker

A React dashboard that requests the top 100 cryptocurrencies by market cap from CoinGecko and displays prices in INR, trading volume, market cap, and 24-hour price changes. Search filters the fetched results by coin name. The app fetches once on load; it does not stream prices or poll for updates.

[Hosted demo](https://crypto-price-tracker-ten.vercel.app) — prices may not appear if the upstream CoinGecko API is unavailable.

## Run locally

With Node.js and npm installed, run from the repository root:

```sh
npm install
npm start
```

If `npm start` fails with `ERR_OSSL_EVP_UNSUPPORTED` on Node.js with OpenSSL 3, the locked Webpack 4.44.2 needs the legacy provider. In a POSIX-compatible shell, retry with this temporary workaround for the start command only:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm start
```

Open [http://localhost:3000](http://localhost:3000). The app serves its dashboard at `/`; there is no project backend or API route. The browser calls CoinGecko's `/api/v3/coins/markets` endpoint directly, so results depend on network access and a successful response. Failed requests are logged in the browser console.

The application code does not read any project-specific environment variables. No `.env` setup or API key is used by the current request.
