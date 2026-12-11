# Change Tracker

Log of every change made to this project. Newest entries go at the top.

Each entry records: timestamp, description, files changed, effect, and commit.

---

## 2026-12-11 10:46:19 +0530 — Make SPOC email optional on signup

**Description**
The "MongoDB SPOC Email" field on the login/signup page is no longer mandatory.
- Removed the `required` attribute from the input and labelled it "(optional)".
- The server now validates the SPOC email format and looks it up in the `spocDetail` collection only when a value is provided.
- When no SPOC email is given, the user profile is saved without a `spoc` field. An existing stored `spoc` is not overwritten with an empty value.

**Files changed**
- `app/frontend/src/components/Login.js`
- `app/functions/api/auth/signup.js`
- `app/server/session.js`

**Effect**
- Users can sign in with only organization name, name, and email.
- A SPOC email that is entered but not registered still returns a 401 error.
- The SPOC check is no longer a gate on access. Anyone with the portal URL can sign in with a name and email.
- Profiles created without a SPOC have no `spoc` data, and the portal UI does not use it.
- The legacy FastAPI backend (`app/backend/server.py`) is unchanged and still requires the SPOC email. Vercel does not use it.

**Commit:** `4419c58`
