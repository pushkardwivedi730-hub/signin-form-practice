# Sign-In Form Practice — Sign-In UI Demo

> A responsive sign-in form UI built with pure HTML and CSS as a front-end practice project. Demo only.

[![Live Website](https://img.shields.io/badge/Live%20Website-Visit%20Site-4F46E5?style=for-the-badge&logo=githubpages&logoColor=white)](https://pushkardwivedi730-hub.github.io/signin-form-practice/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## 🌐 Live Demo

**Website:** https://pushkardwivedi730-hub.github.io/signin-form-practice/

**Repository:** https://github.com/pushkardwivedi730-hub/signin-form-practice

---

## 📖 About the Project

This is a **front-end practice project** that builds a simple, responsive
sign-in screen UI. The page contains a logo header, a single sample text field,
a submit button, a demo notice and a simple footer.

The goal of the project is to practise **HTML form structure, CSS layout, focus states and
responsive design**. It is a static demo — there is no backend, authentication or data storage.

---

## ✨ Features

- **Minimal sign-in layout** — logo, heading, input and button centred on the page
- **Single sample field** — plain text input used for layout practice
- **HTML5 validation** — the field is marked `required`
- **Custom focus state** — indigo outline when the input is focused
- **Rounded submit button** — with a darker pressed/active state
- **Demo notice text** — styled below the form
- **Responsive design** — dedicated breakpoints for mobile, tablet and desktop widths
- **Local logo asset** — the logo is stored in the repo instead of being hot-linked
- **Separated CSS and JS** — `style.css` for styling and `javascript.js` linked for future logic

---

## 🛠️ Tech Stack

| Technology | Usage |
| --- | --- |
| **HTML5** | Page structure and form markup |
| **CSS3** | Flexbox layout, form styling, focus/active states and media queries |
| **JavaScript** | Linked at the end of the page; reserved for future form validation |
| **GitHub Pages** | Live hosting |

No frameworks, package manager or build step are required.

---

## 📁 Project Structure

```text
signin-form-practice/
├── index.html          # Sign-in page markup
├── style.css           # Layout, form styling and responsive rules
├── javascript.js       # Empty file, ready for future validation logic
├── images/
│   └── logo.svg        # Locally stored demo logo used in the header
├── .gitignore          # Files excluded from Git
└── README.md           # Project documentation
```

---

## 📄 File Overview

| File | Description |
| --- | --- |
| `index.html` | The complete demo page: header logo, "Sign in (Demo)" heading, sample input, submit button, demo notice and footer. Links `style.css` and `javascript.js`. |
| `style.css` | All page styles — CSS reset, flexbox centring, input focus ring, submit-button states, footer layout and responsive media queries. |
| `javascript.js` | Currently empty. It is already linked from `index.html` so client-side validation or other behaviour can be added later. |
| `images/logo.svg` | Simple lock icon used as the demo logo so the header image loads reliably on GitHub Pages. |
| `.gitignore` | Keeps dependencies, environment files, logs, build output and OS junk out of the repository. |
| `README.md` | This documentation file. |

---

## 🚀 Run Locally

No build tools or dependencies are required.

```bash
# 1. Clone the repository
git clone https://github.com/pushkardwivedi730-hub/signin-form-practice.git

# 2. Enter the project folder
cd signin-form-practice
```

Then open `index.html` in any modern browser.

**Optional:** open the folder in VS Code and use the **Live Server** extension for auto-reload.

---

## 🌍 Deployment

The project is deployed with **GitHub Pages** from the `main` branch:

1. Push the latest changes to `main`.
2. GitHub Pages rebuilds automatically.
3. Live URL: **https://pushkardwivedi730-hub.github.io/signin-form-practice/**

To view or change hosting settings: **Repository → Settings → Pages**.

---

## 🎨 Customisation

| What to change | Where |
| --- | --- |
| Heading, placeholder and button text | `index.html` |
| Logo image | Replace `images/logo.svg` |
| Colours and focus ring | `style.css` (`form input[type="submit"]` and `input[type="text"]:focus`) |
| Responsive breakpoints | Media queries at the bottom of `style.css` |
| Form submission behaviour | Add an `action`/`method` to `<form>` in `index.html` |
| Client-side validation | Add logic inside `javascript.js` |

---

## ⚠️ Notes

- This is a **static front-end practice project**. The form does not send data anywhere and
  does not create an account.
- This is a generic UI demo and is **not affiliated with, endorsed by or connected to any company**.
  All branding is generic.
- Please do not use this page to collect real credentials.

---

## 👤 Author

**Pushkar Dwivedi**

- GitHub: [@pushkardwivedi730-hub](https://github.com/pushkardwivedi730-hub)
- Project: [signin-form-practice](https://github.com/pushkardwivedi730-hub/signin-form-practice)
- Live Site: [pushkardwivedi730-hub.github.io/signin-form-practice](https://pushkardwivedi730-hub.github.io/signin-form-practice/)

---

## 📜 License

This practice project is shared for educational and portfolio purposes. No open-source license
is included; please contact the author before reusing the code or branding.
