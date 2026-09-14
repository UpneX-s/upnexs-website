# UpneX Voice Agent — landing page

Marketing site for the UpneX AI voice agent for property management companies.

Single static page, no build step and no dependencies. Fonts load from Google Fonts;
everything else is inline. Open `index.html` directly, or serve the folder.

## Deploy

Any static host works. The page is self-contained.

- **GitHub Pages** — Settings → Pages → deploy from `main`, root.
- **Netlify / Vercel** — point at the repo, no build command, publish directory `.`
- **Own domain** — drop `index.html` at `upnexs.com/voice-agent`.

## Editing

Copy lives directly in `index.html`. The two things most likely to change:

- **Pricing** — the `#pricing` section. Currently $150 setup, 50¢/talking minute.
- **The coverage grid** — the `paint()` function at the bottom. Office hours are
  Mon–Fri 09:00–15:59, which is 35 of 168 hours (21%). Change the condition there
  if the comparison should reflect different hours.

## Notes

Names Retell, ElevenLabs and OpenAI as subprocessors. That disclosure is deliberate —
client agreements generally require naming who processes call audio. Keep it.
