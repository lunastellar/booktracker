# My Book Tracker

A cozy reading dashboard that keeps your whole reading life in one place.

**Live site:** https://lunastellar.github.io/booktracker/

## Features

- **Dashboard:** yearly reading goal, stats, ratings and a three-row bookshelf of everything you've finished
- **Library:** view your books as a table, covers or shelves, with search and filters
- **Reading log:** a calendar of daily reading sessions and your current streak
- **Up next:** to-be-read list, wishlist, release countdowns and a jar that picks your next book
- **ARC tracking:** review due dates with a countdown
- **Extras:** series progress, saved quotes, book lending, gift planning, a year in review and reading bingo
- **Goodreads import:** bring in your shelves, ratings, dates and reviews from a CSV export
- **Automatic covers:** looked up by title through Open Library and Google Books

## Accounts and privacy

Without an account, your books are saved only in your own browser. With a free account, your library is saved to the site's Supabase database and follows you to any device where you sign in. Each person can read and change only their own library, which Row Level Security enforces on the database. To look up covers, book titles and authors are sent to Open Library and Google Books.

## Built with

HTML, CSS and JavaScript in a single file, with no frameworks. Accounts use [Supabase](https://supabase.com).
