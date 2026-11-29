# A5
## Authors
Names: Emily Yang, Sherry Tram

Emails: emilyy12@uci.edu, smtram@uci.edu

Note: the README template uses the word "app" to mean the "website" OR "mobile app" you build for this project.

## Project Basics
1. What framework(s) did you use?

We used Angular for the components and router, paired with TypeScript for the logic.

2. How can we run your app? Let us know any packages that need to be installed, what folder to start in, and either what file to open or what command(s) to run.

    1. Install Node.js and the Angular CLI: npm install -g @angular/cli
    2. In a terminal, cd into the trivia project folder (the one containing angular.json).
    3. Run npm install, then ng serve.

3. How long, in hours, did it take you to complete this assignment?

It took us around 11 hours to complete this assignment.

4. What online resources did you consult when completing this assignment? List specific URLs, and cite example queries given to any AI tools.

    1. The Trivia API docs for the endpoint, query parameters, and category list: https://the-trivia-api.com/docs/
    2. Angular docs for routing: https://angular.dev/guide/routing
    3. VS Code docs for installing Angular: https://code.visualstudio.com/docs/nodejs/angular-tutorial  
    4. CSS clamp(): https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/clamp
    5. localStorage: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

5. What classmates or other individuals did you consult as part of this assignment? What did you discuss?

We (Emily and Sherry) worked together as partners, discussing how to take on each part, dividing the work, and reviewing each other's code for bugs. We did not consult others for this assignment.

## Requirements
### Overall
6. How many assignment points do you believe you completed (replace the *'s with your numbers)?

12/10
- 1/1 Styling
- 1/1 Re-used Component
- 1/1 Multiple pages
- 2/2 Interactivity
- 3/3 Advanced feature
- 2/2 Use of design/ accessibility principle (1 base + 1 bonus)
- 2/2 Overall compelling submission (1 base + 1 bonus)

### Part 1: Styling
7. In a couple of sentences, describe what **styling** you applied to your app to differentiate it from your framework's default components. Make sure to point out your colors, font, and other CSS property.

We styled the app around a custom identity called "whileuwait" instead of Angular's defaults. All colors are CSS variables: a blue (#2372A3) for headings and primary actions, a pale sky blue (#D3F1FB) for tiles, chips, and answer buttons, a cream (#FEFDF9) card color, dark gray (#454545) body text, and muted red (#A94545) and green (#3A7D4A) for wrong and right answers. Headings, questions, and scores use a chunky, rounded display typeface (BPchildfatty, loaded with @font-face), while body text uses Instrument Sans. All copy is lowercase for a calm, casual tone. The page background is a full-bleed sky photo, and every screen sits on a cream card over it. Rounded shapes run throughout: answer options, chips, and history rows are full pills (border-radius: 999px), and stat tiles and the score use 24px corners. Interactive elements respond to the user with hover tints, a slight press-scale on answers, and a countdown bar that drains smoothly and turns red in the last five seconds. A dark theme flips the palette and swaps the background to a night-sky image. The red and green are lightened in dark mode so they stay readable on the darker card.

### Part 2: Basic features
In a couple of sentences each, describe your app's ...

8. re-usable components.

- CardComponent wraps all four pages in the same container with a size option for the wider quiz card.
- ButtonComponent is the primary/outline button, used on the start, results, and stats pages. It can act as a link or a form submit.
- SegmentedComponent is a segmented toggle that works with Angular forms, used twice on the start page (timer on/off, difficulty).
- ScoreRowComponent shows one sparkle per question and appears on both the quiz (progress as you go) and results (final summary, animated).
- IconButtonComponent is the pause/resume button on the quiz.
- AttributionComponent is the Trivia API credit shown on the start and quiz pages.

9. pages.

There are four routed pages. The start page (/) lets the player choose timer, difficulty, and categories. The quiz page (/quiz) shows one of five questions at a time with four answer options. The results page (/results) shows the score, a sparkle row, a summary of the settings used, and "Return home" and "Play again" buttons. The stats page (/stats) shows total games played, average accuracy, and a scrollable list of recent games. Route guards send players back to the start page if they open the quiz or results without a game in progress.

10. interactive feature(s).

Players choose settings with segmented controls and toggleable category chips, where at least one must stay selected. During the quiz, they pick an answer and get immediate feedback. The correct answer turns green with a check mark, a wrong pick turns red with an x, and the correct answer stays on screen for a couple of seconds before the next question loads. In timed mode, a countdown bar and number run for each question, and running out of time counts as wrong. A pause button freezes the timer and blurs and locks the question so players can't stall to look up answers. A row of sparkles fills in as the game progresses, and "Play again" reuses the settings with fresh questions.

### Part 3: Advanced feature
11. What advanced feature did your app implement? In **about a paragraph**, describe the feature, making sure to justify how it meaningfully impacts the user experience.

We implemented Option 1: fetching data from a public API. Every game is built from live questions requested from The Trivia API, a public REST API that supports CORS and needs no authorization, so the app queries it directly from the browser. A service takes the player's chosen difficulty and categories from the start screen and sends them as query parameters (limit=5, categories=…, difficulties=…). It then converts the response into the app's own question model and shuffles the correct and incorrect answers together. The app shows a loading state while the request runs and an error message if it fails, with a specific message for rate-limit responses.

This meaningfully shapes the experience in three ways. First, the player's choices on the start screen change which questions they get, so the settings feel like they matter. Second, each round pulls a fresh random set, so "play again" with the same settings doesn't become memorization the way a hard-coded question list would. Third, the questions come from a large maintained database, so the game doesn't run out of content. The app also keeps lifetime stats on the device so players can see how they improve across games.

### Part 4: Design & accessibility
12. In about a paragraph, describe the design or accessibility principle that your app demonstrates, making sure to justify both **WHY that principle mattered** to prioritize for your app specifically, and HOW that principle is demonstrated in your app's functionality.

Our app demonstrates accessible site features, specifically for players with color-vision deficiency and for screen reader users. This mattered for a trivia game in particular because the moment that defines it is the instant feedback after an answer, and the usual way to show it is a green or red button. A player who can't distinguish red from green gets no information from that, and a screen reader user gets none from a visual change at all. A countdown timer has the same problem, since a draining bar is purely visual. In our app, feedback is delivered in several channels at once. The right answer gets a check mark and a wrong pick gets an x, so shape carries the meaning even without color. A plain-language message ("correct!", "not quite. the answer was…", "time's up! the answer was…") appears in an aria-live="polite" region, so a screen reader announces the result and the correct answer without the user searching the page. The timer exposes its value as text with role="timer" and visually hidden "seconds left" wording, while the decorative bar is hidden from assistive technology with aria-hidden, so screen reader users get the number once without a bar or per-second chatter. The check/x marks are also aria-hidden, because the live message already says the same thing and the user would otherwise hear it twice. Finally, the pause button freezes the timer and sets the question and answers to inert while blurring them. A player using a screen reader, switch device, or slower input method can stop the clock without being able to stall or peek at answers.

Our app also demonstrates responsive site design. This mattered because the app is built for passing time, which means people will open it on whatever device is in their hand, including a phone in a waiting room, or a laptop between tasks. A quiz that only works on a wide screen would fail the people it's meant for. The layout adapts in four ways. First, sizes are fluid instead of fixed: the logo, titles, questions, score, and sparkle row all use clamp() with viewport units, so text and graphics scale smoothly between phone and desktop sizes rather than jumping at breakpoints. Second, spacing and heights scale with the viewport's height too (for example, answer buttons use min-height: clamp(64px, 11vh, 120px)), so the whole quiz fits on a short laptop screen or a phone without needing to scroll the page. Third, each page changes its layout at small widths. On the start page, labels move from beside each control to above it, and the category chips reflow from a 3-over-2 arrangement into two columns with the last chip spanning the full width. On the quiz page, the 2×2 answer grid becomes a single column, the sparkle row and timer shrink, and the buttons get touch-friendly heights. Fourth, content that can grow is contained: the recent-games list scrolls inside its own box instead of stretching the page, the results buttons wrap onto separate lines when needed, and the question and feedback areas reserve their space so the layout doesn't jump as content changes. Each page is capped at a maximum width (760px, or 1280px for the quiz), so the app stays readable on large monitors too.