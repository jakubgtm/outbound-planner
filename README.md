# Outbound planner

A one-page cold email calculator. Start from the number of meetings you want each month, or from your daily email volume. It shows:

- the emails per day you need
- the mailboxes and domains to send them safely
- what it costs
- the pipeline and revenue it can bring in

It's a single HTML file with no build step and no dependencies apart from the Poppins font.

## Use it

- Open `index.html` in any browser, or
- use the hosted version on GitHub Pages (Settings → Pages).

## How it works

1. **Funnel:** reply rate → interested replies → meetings booked → meetings held → deals. There are three presets: Starting out, Established and Optimized. You can also enter your own rates.
2. **Sending setup:** about 20–25 emails per mailbox per day and 3 mailboxes per domain, plus backup and growth mailboxes. You can change all of these under "Sending setup".
3. **Cost:** Woodpecker list prices (USD, December 2026), monthly or annual, for Google/Microsoft or alternative mailboxes. Use "Custom quote" to override the total with your own price, for example the price you charge a client.

All numbers are estimates based on typical campaign benchmarks, not a guarantee.

## Make it yours

Fork the repo and edit `index.html`:

- **Colours:** the CSS variables at the top (`--green`, `--ink`, `--paper` and so on). Dark mode has its own set.
- **Name and subtitle:** the `<h1>` and `.sub` lines in the header.
- **Font:** swap the Google Fonts link and the `font-family` on `body`.
- **Prices:** the `TIERS` array (plan prices and included warm-ups), plus `WARMUP` and `DOMAIN_MO` in the script.
- **Funnel defaults:** the `PRESETS` object.

Built by Jakub Śliwa (Woodpecker) with Claude. Free to fork and rebrand.
