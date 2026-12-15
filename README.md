# AlmaBridge

A complete, responsive alumni networking and student mentorship portal. The site is a self-contained static application: no install, server, database, or build step is required.

## Open the portal

1. Unzip `AlmaBridge-Portal.zip`.
2. Open `alma-bridge/index.html` in any modern web browser.
3. Choose **Sign in with demo account** to explore immediately, or enter an email address and a password of at least four characters.

Changes are stored locally in the browser using `localStorage`.

## Included features

- Login and demo account, navigation and account sign-out.
- Personalized home dashboard, activity statistics and alumni recommendations.
- Searchable alumni directory with field filters and mentor match scores.
- Mentor introductions and a personalized message inbox with working chat.
- Student and alumni community feed, post creation, and reactions.
- Campus events and saved RSVPs.
- Editable student profile and privacy, visibility, and notification settings.
- Responsive desktop and mobile layouts.

## Project structure

```text
alma-bridge/
├── index.html
├── app.js
├── styles.css
├── README.md
└── assets/
    └── logo.svg
```

## Notes

Demo alumni, events, and sign-in are sample content; the app does not connect to a campus identity provider or shared network service. Google Fonts and profile photos use external image/font URLs; all navigation, dashboard, and application behavior works from the included files, and profile photos use illustrative sample portraits.
