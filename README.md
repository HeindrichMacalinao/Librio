# 📚 Librio

**A dependency-free library management system that runs entirely in your browser.**

Librio lets you browse a book catalog, track loans, and manage library circulation, all through a clean single-page interface with light and dark themes. It's built with plain HTML, CSS, and JavaScript: no framework, no build step, no backend.

<!-- Add a screenshot or GIF here:
![Librio dashboard](./docs/screenshot.png)
-->

## ✨ Features

- **Sign-in with demo accounts** for librarians, students, faculty, and visitors
- **Dashboard** with live stats (total books, available copies, active loans, registrations), recent loans, and quick actions
- **Catalog** with a book grid showing per-title availability (`available / total`)
- **Request available books** from the catalog for pickup at the library desk; the loan period starts when the librarian confirms pickup
- **Role-based borrowing**: students may borrow up to 3 books for 3 days; faculty may borrow up to 5 books for 6 months
- **Add books** to the catalog
- **Dark mode** toggle, remembered between visits
- **Toast notifications** for instant feedback on every action
- **Persistent data** saved in the browser's local storage, synced across open tabs
- **Responsive layout** that adapts from desktop sidebar to a compact mobile nav
- **Safe rendering**: all user-entered text is HTML-escaped before display

## 🚀 Getting Started

### Prerequisites

- A modern browser (Chrome, Firefox, Safari, or Edge)
- Any static file server.

### Run locally

```bash
# Clone the repository
git clone https://github.com/HeindrichMacalinao/Librio.git
cd Librio

# Start a static server (pick one)
python3 -m http.server 8000
# or
npx serve .
```

Then open **http://localhost:8000**.

### Demo accounts

| Role      | Account        | Password       |
| --------- | -------------- | -------------- |
| Librarian | `librarian`    | `admin123`     |
| Faculty   | `12-34567-893` | `faculty123`   |
| Student   | `12-34567-890` | `student123`   |

> ⚠️ These credentials are seed data for demo purposes only. Librio has no server, so passwords are stored in plain text in the browser and in the source code. Do not use it to protect real data.

### Resetting the demo data

All data lives in your browser under the `librio` local-storage key. To restore the original sample books and loans, clear that key from your browser's dev tools (Application → Local Storage) and reload the page.

## 🗂️ Project Structure

```
Librio/
├── index.html   # App shell: #app mount point, #toasts, #modal-root
├── styles.css   # Theming (light/dark), layout, and components
└── src/
    └── main.js  # Seed data, localStorage persistence, views, routing, and actions
```

### How it works

- **State** is held in one object in `main.js` and saved to `localStorage` after every change.
- **Views** are template functions in `main.js` that take the state and return HTML strings.
- **Controller** (`main.js`) uses event delegation: buttons declare `data-action` attributes, and a single click handler updates the state and re-renders.
- **Routing** is hash-based (`#catalog`, `#mybooks`, …), so pages can be bookmarked and the back button works.

## 🛠️ Tech Stack

HTML5 · CSS3 (custom properties for theming) · Vanilla JavaScript · Web Storage API
