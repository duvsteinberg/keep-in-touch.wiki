The engine answers one question: **who is worth showing today?** It never scores how much someone matters to you. The full spec is [ENGINE.md](https://github.com/duvsteinberg/keep-in-touch/blob/main/ENGINE.md).

## On day one

Before you've tapped anything, the app makes a first guess from what's already in each contact:

- **Raises the guess:** starred or favorite; a family word in the name (Mom, Dad, Grandma, Uncle…); a Family or Friends label; a birthday, nickname or relationship saved; a personal mobile number; a full first and last name.
- **Lowers it:** looks like a business (Pizza, Ltd, a hotline, a wig shop, a garage…); a job or service in the name or job title (plumber, lawyer, therapist, Dr.…); saved as a company; a business label; only a work number; no name saved.
- **Left out entirely:** no phone number, fax only, service numbers (short codes, \*numbers, 1-800 and 1-700), and anyone you tag Business or Don't suggest.
- **Duplicates are merged** when they share a number (`(212) 555-0123` and `+1 212-555-0123` are the same person).

## As you use it

| You tap | It learns |
|---|---|
| Call | Worth surfacing |
| We talked | More so, and when you last talked |
| Spoke this week / month | You're in touch; they wait a while |
| Spin again | "Not now" (a weak, temporary signal) |
| Friend / Family | Raises them and sets a usual rhythm |
| "I'd have called anyway" | Nudges them a little less: the app is worth most for calls that wouldn't happen otherwise |

- **Rhythm:** once you've talked to someone twice, it learns how often you usually talk and brings them back around when they're due.
- **Not just the top score:** each pick is a weighted random draw, so it doesn't show the same few people forever.
- **Someone new to try:** one spin in five tries someone it knows little about, so quiet contacts aren't written off for lack of data. You can change this in Settings.
- **It never sees your call history.** It knows only what you tap in the app.

## How we know it works

The engine was tested on 1,500 simulated contact books before it ever met a real one, and its keyword rules are general words, never names. Results are in [SIM-REPORT.md](https://github.com/duvsteinberg/keep-in-touch/blob/main/sim/SIM-REPORT.md).
