# Smart Housing (Static Prototype)

An early static **HTML, CSS, and JavaScript** prototype demonstrating a housing application form and admin approval table backed by browser `localStorage`.

> **Demo-only note:** There is no backend or real authentication. Admin login checks hardcoded client-side credentials in `login.html`, and `admin.html` does not enforce a session check. Do not use with real user data.

## Files
- `index.html` — Landing page with navigation links
- `apply.html` — Application submission form (`localStorage` key: `apps`)
- `login.html` — Demo admin login page
- `admin.html` — Table listing applications with Approve / Reject actions
- `script.js` — Form submission and table rendering logic
- `style.css` — Basic page styling

## Run Locally
Open `index.html` in a web browser.
