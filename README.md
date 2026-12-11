# NutriLens: food and nutrient tracker (PWA)

You take  a photo of a meal (or describe it). An AI vision model lists each food with an estimated portion in grams, plus 19 nutrients: calories, protein, carbs, fat, fibre, saturated fat, sugars, sodium, cholesterol, calcium, iron, potassium, magnesium, zinc and vitamins A, C, D, B12 and folate. You can correct names and grams before saving. The app then tracks the day against your targets.

## Files
- `index.html`: the whole app (HTML, CSS and JS in one file, with no build step)
- `manifest.webmanifest`: install metadata (name, colours, icons)
- `sw.js`: service worker that caches the app shell so it opens offline
- `icons/`: 192 px, 512 px and maskable 512 px icons

## Deploy
Upload the folder to any static HTTPS host, such as Netlify, Vercel, GitHub Pages, Cloudflare Pages or your own nginx. Service workers and the camera only work over HTTPS (localhost is fine for testing).

```
cd nutrilens && python3 -m http.server 8080   # local test
```

On Android Chrome, open the site and choose "Install app". On iPhone Safari, use Share, then "Add to Home Screen".

## AI provider
Go to **Goals → Photo analysis** and pick Gemini, Anthropic Claude or OpenAI, then paste an API key. Leave the model blank to use the defaults:
- Gemini: `gemini-2.5-flash` (has a free tier; a good place to start)
- Anthropic: `claude-sonnet-5-5`
- OpenAI: `gpt-4o-mini`

The key is stored in the browser's localStorage, and the browser sends it straight to the provider. That's fine for personal use. **For a public or commercial launch**, keep the key off the client: add a small server endpoint (for example a Cloudflare Worker or a Node/Express route) that takes the image and calls the model. Then change `analyse()` in `index.html` to POST to that endpoint.

The prompt (`PROMPT` in `index.html`) asks for Indian dishes, katori and plate size cues, and cooking oil or ghee. It also requests values based on IFCT 2017 and USDA data. Change it to suit your market.

## Data
The log is stored per day in localStorage under the keys `nl:d-YYYY-MM-DD`. Targets are stored in `nl:cfg`. Goals → Your data has export and import as JSON. To add sync or accounts, replace `load()`, `save()` and `allDays()`. They are the only storage functions, so Firebase, Supabase or your own API can go in their place.

## Accuracy
Estimates from photos are usually within 20–30% for portion size. That's fine for spotting trends and nutrient gaps, but it's not a clinical measurement. The app says this on screen.
