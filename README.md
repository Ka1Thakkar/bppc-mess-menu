# SSMS Mess Menu

The weekly mess menu for students at BITS Pilani, an initiative by SSMS.

**Live:** [ssms-pilani.in](https://ssms-pilani.in)

## Features

- Opens on today's menu, with a page for each day of the week.
- Breakfast, lunch and dinner on one screen, laid out for phones and desktops.
- Mess timings that switch between summer and winter by month.
- A page listing the SSMS GC members.

## Built with

Next.js 13 (App Router), React 18, TypeScript, Tailwind CSS, NextUI and Framer Motion.

## Run it locally

```bash
git clone https://github.com/Ka1Thakkar/bppc-mess-menu.git
cd bppc-mess-menu
npm install
```

The day pages load the menu from an API. Put its address in `.env.local`:

```bash
NEXT_PUBLIC_API_URL=
```

It should return a list with one entry per day:

```json
[
  {
    "day": "Monday",
    "breakfast": ["Poha"],
    "lunch": ["Dal tadka", "Chapati"],
    "dinner": ["Rajma masala", "Plain rice"]
  }
]
```

Then run `npm run dev` and open [localhost:3000](http://localhost:3000).

## Where things are

| Path | What it holds |
|---|---|
| `app/<day>/page.tsx` | The page for each day |
| `data/timings.js` | Summer and winter timings |
| `data/gc_members.js` | GC members |

## Contributors

[Ka1Thakkar](https://github.com/Ka1Thakkar), [HimanshuAggarwal1404](https://github.com/HimanshuAggarwal1404) and [Marutatmaj](https://github.com/Marutatmaj).
