# 21. The Question: the holiday push with 1000 Lives

Runs 1 December 2026 to 16 January 2027, alongside the decision-week plan in
`18-december-campaign.md`. Nothing here replaces it.

Every winter break, students get asked "so what's next?" at every meal, and
the moment a gap year comes up the next question is "who's paying for that?"
This push answers both with two free projects:

- **1000 Lives** ([1000-lives.vercel.app](https://1000-lives.vercel.app))
  simulates 1,000 versions of the next five years. It is for people who don't
  know what they want yet.
- **Gap Year Platform** answers the money question with the catalog, and the
  deadline emails catch whoever is ready to act.

Line: **Run it 1,000 times. Then find the ones that pay you.**

The full brief, with every caption, script and post, lives outside this repo.
What this file holds is the part that touches this site.

## The rules still hold

- **No paid ads for this site.** `ACQUISITION.md` rules them out and this
  push keeps that. The optional paid boost is for 1000 Lives posts only.
- **Nothing implies endorsement.** No "best", no "recommended", no ranking.
- **Numbers come from the live catalog on the day they go out.** See below.

## Numbers used, and when they were checked

Checked against the live catalog on **29 November 2026**, category by
category, with `/programs?category=X` and `/programs?category=X&money=participant_pays`.
All matched `campaign/figures.md`, so that file's figures had not drifted.

| Category | Pay you | Charge you |
|---|---|---|
| Paid work | 61 | 1 |
| Conservation | 40 | 8 |
| Service | 34 | 11 |
| Travel and study | 32 | 47 |
| Teaching abroad | 29 | 5 |
| Trades | 13 | 3 |
| Health | 11 | 0 |
| Research | 8 | 3 |
| Outdoor | 4 | 15 |

Totals on the homepage the same day: **232 pay, 93 charge.** Recheck before
each send week. If anything moved, the images have to be re-rendered (see
Assets).

## Assets

Images are rendered from HTML in the 1000 Lives repo
(`skyspeak/five-year-run`, `campaign/creatives.html`, regenerate with
`campaign/render.sh`). The ones for this site use its own palette and type:

| Image | Size | For | When |
|---|---|---|---|
| [Who's paying for that?](https://1000-lives.vercel.app/campaign/images/gyp-feed-whos-paying.png) | 1080×1350 | Parents | 24 Dec – 1 Jan |
| [Pay versus charge](https://1000-lives.vercel.app/campaign/images/gyp-story-pay-vs-charge.png) | 1080×1920 | Parents, stories | 24 Dec – 1 Jan |
| [Deadlines aren't on break](https://1000-lives.vercel.app/campaign/images/gyp-feed-deadlines.png) | 1080×1350 | Graduating seniors | 13 Dec – 12 Jan |
| [Two answers](https://1000-lives.vercel.app/campaign/images/joint-feed-two-answers.png) | 1080×1350 | Everyone | 13 – 23 Dec |

The deadlines image names two programs: Fulbright Austria USTA (15 Jan) and
the Carnegie Gaither Junior Fellows (16 Jan). Both pay, and both were on the
homepage's closing-soon list on 29 November.

## How traffic flows between the two

| From | To | `ref` code |
|---|---|---|
| 1000 Lives holiday page, both cards | `/programs`, `/deferral-letter` | `hol-1000` |
| 1000 Lives results screen | `/programs` | `1000-results` |
| This site's `/start` page | 1000 Lives | `gyp-start` (recorded on their side, not ours) |
| Instagram, LinkedIn, Facebook posts | any page | `hol-ig`, `hol-li`, `hol-fb` |
| Counselor emails | as before | keep `dec-{schoolcode}` |

Signups already record `ref`, so the handoff is measurable with the query in
`ACQUISITION.md`:

```sql
SELECT referrer, COUNT(*) FROM people
WHERE referrer LIKE 'hol-%' OR referrer = '1000-results'
GROUP BY 1;
```

## Calendar, this site's part

| Date | Do |
|---|---|
| 1 Dec | Recheck figures. Fix the three blockers below |
| 8 Dec | Find the first large early-decision release date |
| Decision week | Everything in `18-december-campaign.md`, then the "Two answers" post |
| 13 Dec – 12 Jan | "Deadlines aren't on break" for graduating seniors |
| 24 Dec – 1 Jan | The two parent images, and answers in parent groups (answer, never start) |
| 5 Jan | First monthly digest, from `campaign/calendar.md` |
| 12 Jan | Last reminder for the 15 and 16 January deadlines |

## Fix before 13 December

- **Signup emails may only reach Gautam's inbox.** `campaign/calendar.md`
  Week 0 found `RESEND_FROM_EMAIL` set to Resend's shared test sender. Sign up
  from a second address and confirm the email arrives. If it doesn't, every
  signup this push produces is lost.
- **`/admin/review` returns 503** (checked 29 November): `ADMIN_USER` and
  `ADMIN_PASSWORD` are still empty, so corrections sent in during the push
  can't be approved.
- **Young Adults in Global Mission appears twice** in the homepage's
  closing-soon list on 29 November, once as "You pay" and once as "Pays you".
  A parent who notices that will doubt the rest. None of the images mention
  it.

## Not this

- Don't let the 1000 Lives framing ("we ran 1,000 simulations") leak into
  claims about real programs. Simulated numbers are labelled as illustrations
  over there and never appear in anything about this catalog.
- Don't quote the simulated "happiest first move" as advice about any real
  program.
