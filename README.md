# Quote Keeper

A quote of the day and new quotes from an outside API, with a built-in list when the service is down, and a searchable list of saved quotes you can copy.

**Live app:** https://quote-keeper-ly2k.onrender.com

**Built for:** Workora Full Stack Development, Task 4 (Quote Generator with History)

![Screenshot of the app](screenshot.png)

## What it does

- Displays a quote of the day that stays the same until midnight, India time.
- Fetches new quotes from DummyJSON, with a built-in list as a fallback when the service is slow or unavailable.
- Saves quotes without duplicates.
- Allows users to search and remove saved quotes.
- Copies quotes to the clipboard.

## Technologies used

- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- DummyJSON Quotes API

## Start it on your computer

1. Install Node.js 22 or newer.
2. Open this project folder in the terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open http://localhost:3000 in your browser.

To clear the saved quotes, stop the server and run `npm run reset`.

## API

| Method | Address | What it does |
|---|---|---|
| GET | `/api/quotes/random` | Returns a new quote. |
| GET | `/api/quotes/today` | Returns the daily quote, which stays the same until midnight in India. |
| GET | `/api/favorites?q=` | Returns saved quotes and supports searching. |
| POST | `/api/favorites` | Saves a quote and prevents duplicates. |
| DELETE | `/api/favorites/:id` | Removes a saved quote. |

Every error comes back as JSON.

## How I checked it

- Ran `npm run check` to test the API locally.
- Tested generating new quotes, saving quotes, copying quotes, searching saved quotes, and removing quotes manually.
- Tested the deployed application using `node check-api.mjs https://quote-keeper-ly2k.onrender.com`.
- All 14 out of 14 automated API checks passed on the live application.

## What this project taught me

Through this project, I learned how to connect a frontend with a backend using Node.js and Express, work with an external API, and manage saved quotes using API routes. Handling duplicate quotes, input validation, and fallback quotes was challenging but helped me understand backend development better. I also gained practical experience testing APIs and deploying a full-stack application using GitHub and Render.

## Future improvements

- Add user accounts and personal quote collections.
- Use a persistent database for storing saved quotes.
- Add more categories and options to filter quotes.