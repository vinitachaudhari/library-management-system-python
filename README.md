# Library Management Website

A single-page web app to manage a library: **dashboard, books, members, issue books, return books, fines and history**.
Built with plain HTML, CSS and JavaScript (no installation, no libraries).

## Features
- Dashboard: titles, copies on shelf, members, issued books, overdue list, fines, copies by category
- Add, search and remove books (adding the same title again adds copies)
- Register members
- Issue books (default 14 days, max 3 per member, no double issue)
- Return books with automatic late fine (Rs. 5 per day)
- Full loan history
- Data is saved in your browser (localStorage); works on mobile and in dark mode

## How to run
Double-click `index.html` to open it in Chrome, Edge or Firefox.

## Put it online with GitHub Pages (free)
1. Upload `index.html` and `README.md` to a new GitHub repository.
2. Go to **Settings > Pages**, choose branch `main` and folder `/ (root)`, then Save.
3. Your site opens at `https://<your-username>.github.io/<repository-name>/`.

## Note
Data is stored per browser, so each person who opens the site has their own library data. A shared database (Firebase, Supabase or Flask + SQLite) is a good next step.

## Author
Your Name
