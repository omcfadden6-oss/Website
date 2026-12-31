# Olivia McFadden | Personal portfolio

[View the live portfolio](https://liv-website-delta.vercel.app/)

I’m a Physics with Astrophysics student at the University of Glasgow and Head of Vehicle Dynamics Concept at UGRacing. I built this site to share my programming projects, write about motorsport and keep a record of what I’m learning.

## What you’ll find on the site

- **Projects** — write-ups of the questions I’ve explored with code and the methods I used.
- **Race reviews** — my take on the strategy and on-track decisions that shaped a race.
- **Learning log** — notes from my independent study of race car design and vehicle dynamics.

### Featured analysis

**Where did Antonelli gain time on Verstappen in qualifying at Monaco in 2026?**

I used Python and FastF1 to compare their laps corner by corner. Plotting the time gap against distance helped me pinpoint where it changed. I then compared braking, throttle, gear selection and racing lines to explore how each driver traded speed at the apex for speed on exit.

[Explore the analysis in the Jupyter notebook](https://github.com/omcfadden6-oss/Motorsport-Projects/blob/main/FastF1/monaco_quali2026.ipynb)

## How the site is built

I use [Astro](https://astro.build/) with HTML, CSS and JavaScript to build the site, Git and GitHub to track changes, and Vercel to deploy it.

- [`src/`](./src/) contains the site’s source code.
- [`public/`](./public/) holds static files, including my CV.
- [`astro.config.mjs`](./astro.config.mjs) configures Astro.
- [`package.json`](./package.json) lists dependencies and npm scripts.

## Run locally

With Git, Node.js and npm installed, run the following commands in a terminal.

```sh
git clone https://github.com/omcfadden6-oss/Website.git
cd Website
npm ci
npm run dev
```

Open the local URL printed in the terminal, usually [localhost:4321](http://localhost:4321).

To check the production build, stop the development server with `Ctrl+C`, then run the following commands from the project root.

```sh
npm run build
npm run preview
```
