# Email Subscription Page

A "coming soon" landing page with an email signup form. Visitors enter their address, a small Node/Express server adds it to a [Brevo](https://www.brevo.com) contact list, and they land on a thank-you page.

**[Live demo →](https://eika12345.github.io/email-subscription/)**

The live demo runs in demo mode (see [Demo mode](#demo-mode)): it skips the server, so no emails are collected.

---

## Features

- **Email signup form.** A labelled email field and a "Notify Me" button, with browser validation for the address format.
- **Brevo integration.** The server adds each address to a Brevo contact list through the Brevo API, so you can email subscribers later from Brevo.
- **API key stays on the server.** The browser never sees the Brevo key. It is read from an environment variable.
- **Clear error handling.** Server errors, a missing email and an unreachable server each show an alert instead of failing silently.
- **Demo mode for static hosting.** On `github.io` the page skips the network request, shows a "Demo only" note and goes straight to the confirmation page.
- **Full-screen background image.** A cover-sized background with an adjustable dark overlay.
- **Themeable.** Colours, corner radius and shadow are CSS custom properties in one `:root` block.
- **Responsive.** Tighter spacing and a smaller heading at 768px and below, and the form wraps on narrow screens.
- **Keyboard friendly.** Visible focus styles on the input and button, and the field has a proper `<label>`.

---

### Testing your Brevo setup

`test.js` sends one contact straight to Brevo, which is a quick way to check that your key and list ID work before involving the page. Fill in the key and list ID at the top, then run `node test.js`. Don't commit it with a real key in it.

---

## How it works

1. The visitor enters an email address and presses **Notify Me**.
2. The page sends it to the server:

   ```js
   fetch("http://localhost:3000/api/subscribe", {
     method: "POST",
     headers: { "Content-Type": "application/json" },
     body: JSON.stringify({ email }),
   });
   ```

3. The server checks that an email was sent, then calls Brevo's `POST /v3/contacts` with the address and your list ID. `updateEnabled: true` means an address that already exists is updated rather than rejected.
4. If the server answers `{ "success": true }`, the visitor is sent to `success.html`.
5. Otherwise an alert shows the `error` message, or "Something went wrong." if there isn't a plain-text one.
6. If the server can't be reached at all, an alert asks the visitor to try again later.

### API

**`POST /api/subscribe`**

Request body:

```json
{ "email": "someone@example.com" }
```

| Result                     | Status         | Body                                               |
| -------------------------- | -------------- | -------------------------------------------------- |
| Added to the list          | 200            | `{ "success": true, "data": ... }`                 |
| No email in the request    | 400            | `{ "error": "Email is required." }`                |
| Email already subscribed   | 400            | `{ "error": "This email is already subscribed." }` |
| Brevo rejected the request | Brevo's status | `{ "error": ... }`                                 |
| Server or network failure  | 500            | `{ "error": "..." }`                               |

**`GET /`** is a health check that returns a plain-text message.

---

## Demo mode

When the page runs on a `github.io` address it:

- shows the note "Demo only: no emails are actually collected"
- skips the network request
- redirects straight to `success.html`

```js
const isDemo = location.hostname.endsWith("github.io");
```
