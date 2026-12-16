# Before we meet (beta)

A patient form to fill out before a biopsychosocial interview. One HTML file, 12 short pages, no server.

## How it works

1. Open `index.html`. Only the initials are required.
2. Follow-up questions appear when an answer calls for them.
3. The last page shows what was answered and what was skipped.
4. **Save my answers** downloads `before-we-meet-YYYYMMDD-HHMM.csv`.
5. **Save and stop here** works from any page. **Open my saved file** on the first page puts the answers back later.

## Where the answers go

Nowhere except the device they were typed on. The page blocks every network request in its Content Security Policy, so it cannot send answers. They stay in the browser tab until it is closed or **Erase everything** is used, and in the CSV once it is saved.

**Never commit a patient's CSV to this repository.** `.gitignore` blocks every CSV except the made-up sample.

How a patient's CSV gets to the clinician is not solved here. Use only a channel approved for patient information.

## The CSV

| Column | What it holds |
|---|---|
| `id` | Short name for the question. It does not change between versions. |
| `page` | Page title |
| `question` | The wording the person saw |
| `answer` | Their answer. Several choices are separated by `; ` |
| `status` | `answered` or `skipped` |

A skipped question means it was not answered. It never means "no". A follow-up that never appeared has no row. An answer that starts with `=`, `+`, `-` or `@` gets a leading apostrophe so a spreadsheet does not run it as a formula.

`sample/made-up-answers.csv` shows the format with invented answers.

## Left off on purpose

Suicide, self-harm, harm to others, substance use, trauma events, weight, purging and exercise are asked live. This form is not monitored and says so on the first page.

The page "Stress over the past month" uses the 20 items of the PCL-5 (National Center for PTSD, public domain). The page does not show a score.
