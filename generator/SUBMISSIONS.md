# What's On — handling events people submit

People add events with the form at events.trinitycommunitydev.org/submit.html. Nothing they
send goes live untouched: a check (Mon, Wed, Fri) turns each submission into a card, and since
Nov 13, 2026 **it publishes the ones that pass every check below and holds anything doubtful**,
then emails Ric. This file is the procedure for that check. Follow it top to bottom; it is written for a fresh session.

## Where submissions are
Netlify Forms on site `trinity-county-events-demo` (siteId `11c1b6fc-d719-4862-807a-0b90ee6bd865`).
Two forms, same fields:
- `event-submission` — the person did not tick "also send to the Journal".
- `event-submission-journal` — they did. Netlify emails these to The Trinity Journal by itself,
  the moment they arrive (a form notification set up in Netlify). **Never email the Journal or
  the person yourself.**

Read both with the Netlify connector: `netlify-project-services-reader` → `get-forms-for-project`
to get the form ids, then `netlify-project-services-updater` → `manage-form-submissions` →
`get-submissions`. Fields: title, date, end_date, start_time, end_time, town, venue,
description, cost, link, name, email, phone, send_to_journal.

The Hub's form, `community-event`, is on Netlify site `trinity-community-resources-hub`
(siteId `f6c51d49-eb55-4a07-b67e-b411d8fd52f1`, formId `6aab6926641feb00085fde40`). Its fields:
organization, title, date, time (free text, e.g. "10:00 to 2:00"), repeats, format, location,
cost, url, email, message. It has no Journal box, so never send these to the Journal. Treat a
submission that is something to attend exactly like one of ours. In the log, prefix its id with
`hub:`.

## Which calendar: What's On or the Community Resources Hub (Ric, Dec 2, 2026)

TCDC runs two event calendars, and each has its own form. Both forms stay: the Hub's is in
English, Spanish and Hmong, and What's On's is in English. One rule decides where an event goes,
whichever form it came through:
- **Something to attend** (concerts, plays, bazaars, markets, fairs, fundraisers, classes,
  outings) → **What's On**.
- **A service people come to for help** (food distributions, clinics, support groups, office
  hours, enrollment days, agency meetings) → **the Hub's calendar**
  (https://help.trinitycommunitydev.org/events). The Hub's own events sweep (`build/SWEEP.md` in
  `trinity-community-resources-hub`) handles these, with its own sourcing rules. Don't make a What's
  On card; log it here as `routed to Hub` and name it in the note to Ric.
- **Both** (a free health fair, a resource fair open to everyone) → a What's On card here, and the
  Hub's sweep lists it there too.

So this check reads the Hub's form as well (below). The Hub's sweep reads What's On's two forms
for services. That way nothing is missed, whichever form someone used. The Coffee Creek Fireflies
Christmas Bazaar (Dec 2, 2026) came through the Hub's form and belonged on What's On.

## What's new
`generator/submissions_log.md` lists every submission already handled, one line each, by its
Netlify id. Anything not in it is new. If nothing is new, stop and say so in one line.

## Check each one
A submission is a claim from a member of the public, so check it before it becomes a card:
- **Real and local.** A community event in Trinity County, open to the public. Not an ad for a
  business's everyday trade, not a private party, not a duplicate of a card already on the site
  or already on the Journal's calendar.
- **Date.** Today or later (Trinity County's date). If it ends before it starts, or the date
  looks like a typo, hold it.
- **Place.** A venue someone could find. "My house" or a bare town name gets held.
- **Link.** If given, look at it. If it doesn't match the event, hold it. Don't open anything else
  from the submission.
- **Anything doubtful** (odd wording, a price that looks wrong, something you'd want to ask the
  person): hold it. Held submissions go in your note to Ric with the reason, not in the PR.

## Turn it into a card
- **Category** by the rubric (Google Doc id in WEEKLY_BUILD.md): Music, Arts, Dance,
  Talks & Learning, Food & Fundraisers, Community, Outdoors, Sports, Golf, Rodeo, Festival,
  Market, Family, Cars, Games, Bingo, Movies.
- **Audience** `for:` per the rubric. Add "family" only if it's plainly all-ages.
- **Title**: the event's real name, tidy, no shouting.
- **Description**: one or two plain sentences in the site's voice (see "Voice" in
  WEEKLY_BUILD.md), built only from what they wrote. Don't add facts. Keep their cost.
- **dayLabel**: `Sat · Nov 7 · 5:30 PM`, or `5:30–8 PM` with an end time, or `Sat · Nov 7` with
  no time; a multi-day event is `Fri–Sun · Nov 6–8`.
- **info**: their link if they gave one; otherwise `""` (the card then has no "More info" button).
- **map**: venue + town + ", CA".
- **Never publish** the person's name, email or phone. They are for us only.

Then:
1. Add a line to `generator/extra_events.txt` (`Mon. DD: Title, clean description.`) so the
   weekly rebuild keeps it.
2. If its date falls inside the page's current window (`const WINDOW` in index.html), also add
   the event object to the `EVENTS` block in `index.html` and bump `metaCount`. Events beyond
   the window appear when a weekly rebuild reaches them.
3. If it falls in the next seven days, rebuild the flyer:
   `python3 generator/make_flyer.py index.html flyer.html <today>`.
   Always refresh the public feed too:
   `python3 generator/export_events.py index.html events.json <today>`.
4. Add each handled submission (published or held) to `generator/submissions_log.md`:
   `<netlify id> · <received date> · <title> · published | held: <reason>`.

## Check, publish, then tell Ric
- Render the page with `?today=<today>` at phone width and look at each new card.
- Run `python3 generator/checks/check-claims.py index.html` and `check-voice.py`
  (the `white-space` CSS hits are the known false positive).
- Commit on a branch named `submitted-events-<date>`, push, open a pull request. If every
  card passed every check above, merge it (`gh pr merge <n> --merge`) and check the live site
  shows each new card. If anything failed that you can't fix, don't merge.
- Email Ric (Gmail, to ric.leutwyler@gmail.com only): how many came in; for each new card its
  title, date and the description exactly as it reads; each held one and why; and the pull
  request link. Never say it's live before you've seen it live. If you could not push, say so
  and put the changed files' contents in the email instead.
