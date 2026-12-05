# claude-todo-demo

A clean, modern single-page to-do list app. Everything — HTML, CSS and JavaScript — lives in one file: `index.html`. No build step, no dependencies.

## Features

- Add tasks with a priority (low, medium, high)
- Mark tasks complete, edit them (double-click or the pencil icon), delete them with undo
- Filter by All / Active / Done, and search
- Drag and drop to reorder
- Progress ring showing how much is done
- Light and dark themes (follows your system setting by default)
- Tasks are saved in the browser's localStorage, so they survive a page refresh
- Responsive layout for phones and desktops
- Keyboard shortcuts: `/` focuses the input, `Ctrl/Cmd + Z` undoes a delete

## Run it

Open `index.html` in any modern browser.

## Deploy

Because it's a single static file, any static host works:

- **GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root.
- **Netlify / Vercel / Cloudflare Pages:** import the repo, no build command, publish directory is the root.
