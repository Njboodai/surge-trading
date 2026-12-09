# Deploy surge live from your iPhone (free)

You need three things: free data keys, a free Cloudflare account, and the file surge-live-worker.js.

## 1. Get the free data keys (Safari)
1. OANDA (main feed, real bid and ask): create a free OANDA demo (fxTrade Practice) account on oanda.com. In the practice hub open "Manage API Access" and generate a token. Write down the token and your account ID (looks like 101-001-1234567-001). I could not verify OANDA's current sign-up flow or whether demo accounts are open in Kuwait. If OANDA refuses, skip it and use step 2 and 3 only (signals stay off in that mode, see below).
2. Finnhub (second feed): register free at finnhub.io and copy your API key.
3. Twelve Data (candle history and price check): log in at twelvedata.com, open your dashboard and copy your API key.

## 2. Create the Worker (Safari, dash.cloudflare.com)
1. Sign up free at dash.cloudflare.com. If the editor looks cramped, tap aA in Safari and choose "Request Desktop Website".
2. Workers & Pages, then Create, then "Hello World" template. Name it surge-live. Tap Deploy.
3. Tap "Edit code". Tap inside the editor, select all, delete.
4. In Chat, open the file surge-live-worker.js, select all, copy. Go back to the Cloudflare editor and paste. Tap Deploy.

## 3. Add your keys as secrets
Worker, then Settings, then Variables and Secrets, then Add. Add these (type Secret unless noted):
- OANDA_TOKEN
- OANDA_ACCOUNT (type Text)
- FINNHUB_KEY
- TWELVEDATA_KEY
- ACCESS_CODE: any password you choose. Strongly recommended: without it anyone who finds your URL can use your keys.
Tap Deploy after adding them.

## 4. Check it
Open https://surge-live.YOURNAME.workers.dev/health . It must show true next to each provider you set up. It never shows the keys. Then open the main address, enter your access code, and watch the status chip.

## What the chip means
- LIVE: a tick arrived in the last 30 seconds from the active provider.
- STALE, DISCONNECTED, MARKET CLOSED, CONNECTING: signals are switched off and the price is greyed out.
- Signals only run when OANDA supplies both the candles and the live ticks. If the page falls back to Finnhub, signals stay off because the sources are different.
