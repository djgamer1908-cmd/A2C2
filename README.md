# AI-Assisted Career Compass

A responsive, four-screen career exploration prototype for school students (Classes IX–XII).

## Screens
1. Intro screen with a replaceable school-logo placeholder.
2. Student name and class details.
3. Checklist questionnaire for interests, strengths and favourite subjects.
4. Animated career compass, profile-based career ranking, profession details, future scope and Indian education pathways.

## Run locally
This is a static website with no build step or external dependencies.

- Open `index.html` in a browser, or
- Run a local static server from this folder, for example: `python -m http.server 8000`, then visit `http://localhost:8000`.

## Customisation
- Replace the school-logo placeholder in the first screen with the school's logo.
- Edit the `options` and `careers` data arrays in `index.html` to add or adjust questionnaire choices and career pathways.
- The current recommendation engine is a transparent, local scoring prototype. It does not call an AI service or store student data.

## Important
Career matches are suggestions for exploration, not aptitude-test results or guaranteed outcomes. Stream eligibility, course requirements and entrance exams can change. Verify current requirements with official institutions and a qualified school counsellor.

## Hosting
The site is static and can be hosted on GitHub Pages or another static hosting provider. No backend is configured in this starter version.
