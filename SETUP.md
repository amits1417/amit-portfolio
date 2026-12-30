# Amit Sharma portfolio — setup

## Files
- `index.html` — the website
- `admin.html` — the admin panel (opens at `/admin` once deployed)
- `config.js` — Firebase database settings
- `data.js` — default content, used until the first publish from the admin
- `assets/` — logos, CV, graphics, skill icons

## Firebase rules (the lock)
Firebase console, project **amit-portfolio-f0d71**, Realtime Database, **Rules** tab. Everyone can read the
website content; only the admin account (by its User UID) can change it. Everything else is closed.

```json
{
  "rules": {
    "v2": {
      ".read": true,
      ".write": "auth != null && auth.uid === 'dGxGGkJzNjQMv0j1zDkEmJMtaek2'"
    },
    "v2_media": {
      ".read": true,
      ".write": "auth != null && auth.uid === 'dGxGGkJzNjQMv0j1zDkEmJMtaek2'"
    }
  }
}
```

## Admin login
- `/admin` opens with the email and password of the account in Firebase, Authentication, Users.
- It stays logged in on that device until you press "Log out".
- Change the password: Admin, Profile, Admin password. Forgot it: "Forgot password?" on the login page sends a reset link.
- If the account is ever deleted and made again, its User UID changes: put the new one in the rules above.

## Using the admin
- **Landscape / Shorts:** paste a YouTube link or a Cloudflare R2 `.mp4` link → Add. R2 videos play a muted preview on the site.
- **Graphics:** Upload images (resized automatically) or paste an image link.
- On every item: **AI** = AI label on/off, eye = hide, arrows/drag = order, bin = delete.
  A note at the bottom of the site explains the AI label.
- **Skills:** rename, set level (click the bars), change logo and colour, add/remove tools.
- **Profile:** name, badge, availability, showreel (the only video with a title), numbers, contact, experience.
- **Preview** shows your unsaved changes on the site. **Save & publish** puts them live.
