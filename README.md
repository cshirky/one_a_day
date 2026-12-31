# One a Day

Thirty-one days of making things with AI, January 2027: https://cshirky.github.io/one_a_day/

- `index.html` is the whole page. Drag a card onto another to swap their days; open a card to edit it, add notes or record impressions. Parts of a multi-day project always stay in order.
- `plan.json` is the plan. The position of an id in `order` is its day of the month.
- `NOTES/` holds notes and reports.

## Sync

Edits save in the browser. To save them here too, choose Connect Sync on the page and paste a fine-grained GitHub token limited to this repo, with Contents set to read and write. Do that once per browser. The token stays in that browser's storage, which is shared by every page on `cshirky.github.io`, so keep it limited to this repo and give it an expiry date.

Notes and impressions sync to `plan.json` too, so anyone can read them here. To keep them out, turn off “Include notes and impressions in sync” in the page's sync settings; earlier versions stay in the repo's history.

## Emails

Two Claude scheduled tasks read `plan.json` from the `main` branch and send Gmail messages at 7:00 am and 10:00 pm New York time during January 2027. Manage them at https://claude.ai/code/routines. Changes that haven't been synced don't reach the emails.

## Run locally

`python3 -m http.server 8000`, then open http://localhost:8000/
