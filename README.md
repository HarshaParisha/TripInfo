# TripInfo

TripInfo is a single-file static web app for planning an 8-day South India pilgrimage route with:

- route maps
- hotel suggestions
- senior-friendly guidance
- emergency contacts
- fuel-stop planning
- temple timing and rules
- checklist tracking with local browser persistence

## Project structure

- `index.html` — the entire TripInfo experience, including styles and interactivity
- `README.md` — project and deployment notes
- `vercel.json` — deployment-friendly static-site settings

## Run locally

Open `index.html` directly in a browser, or use a local static server if you prefer.

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the repository in Vercel.
3. Keep the root directory as the project root.
4. Vercel will serve `index.html` as the site entry point.

## Notes

- The page is fully static and does not require a build step.
- Checklist states are saved in the browser using `localStorage`.
- The UI uses Tabler Icons from a CDN, so internet access is required for the icons to render.

## Contact

For updates or questions: **harshaparisha@gmail.com**
