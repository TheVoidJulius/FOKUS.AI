# FOKUS.AI

FOKUS.AI is a single-page focus planner. You type a goal (for example "Study for my maths exam tomorrow"), and Claude breaks it into a timed list of tasks with short breaks. You tick tasks off, watch a progress ring fill up, chat with an AI coach when you lose momentum, and ask for a short session summary at the end.

## Features

- **Plan generation** - turns a goal into 5-10 timed tasks using the Claude API
- **Progress tracking** - completion ring and done/remaining counters, with confetti when everything is done
- **AI coach** - short, encouraging chat replies that know your goal and progress
- **Session summary** - a three-sentence recap of what you finished and what is left
- **Demo mode** - a sample plan and canned coach replies, no API key needed
- **Themes** - light, aurora and sunset themes plus a custom accent colour picker

## Running it

There is no build step or server. Open `Frontend/index.html` in a modern browser (an internet connection is needed for the three.js and Lenis scripts loaded from a CDN).

- Click **Try Demo** to use the app without an API key, or
- Paste an Anthropic API key (from [console.anthropic.com](https://console.anthropic.com)) into the **Connect Claude API** box.

The key is saved in your browser's `localStorage` and is sent only to `api.anthropic.com`, directly from the browser. Because the key lives in the browser, use this setup for personal or local use only; do not host the page publicly with a shared key.

## Project layout

```
Frontend/
  index.html   all markup, styles and JavaScript for the app
```
