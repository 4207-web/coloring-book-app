# Coloring Book Page Builder

A one-page web app for writing, reviewing and previewing coloring-book pages.

This repo holds **only the app**. No book content lives here. The app signs in to a separate private content repo with a fine-grained GitHub token, reads the page files there, and saves each change back as a commit.

- Use it at: https://4207-web.github.io/coloring-book-app/
- Or download `index.html` and open it in a browser.

Sign-in asks for the GitHub username, the content repo name, and a token that has access to that one repo with **Contents: Read and write**. The token is kept in your browser only and is sent nowhere except api.github.com. **Sign out** clears it.
