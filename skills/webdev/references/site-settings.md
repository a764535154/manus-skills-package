# Platform analytics and Manus badge

Use `PUT <config-plane>/config/analytics` with `{"analytics":{"enabled":false}}` to stop platform
Umami and Plausible injection, or `true` to enable it. Existing reports and application-authored
trackers are unchanged.

Use `PUT <config-plane>/config/branding` with `{"branding":{"hideManusBadge":true}}` to hide the
Manus badge and its scripts (including badge analytics), or `false` to show it. This shares the
Dashboard setting and its existing membership rules. To stop both site and badge analytics,
disable site analytics and hide the badge.
Other platform or CDN analytics may remain; do not report that all tracking has stopped.

Save these Web settings separately from other config domains. They apply to newly loaded
published pages within about 60 seconds without republishing. Read `GET <config-plane>/config`
after saving and verify the published page; Dashboard changes appear there too.

## Private API protection

On private websites (`owner` / `team_only`), Manus Gateway blocks unauthenticated backend routes
by default on new projects (including when a protected site is later switched from public to
private). Existing legacy sites remain unprotected until opted in.

Public paths bypass the gateway sign-in. Add only unauthenticated external server-to-server
callbacks that verify their caller (such as `/api/stripe/webhook`, which must verify signatures),
or specific paths the user explicitly asks to expose anonymously on a private site.
**Never add routes called by the website's own frontend** (visitors to a private site sign in
before loading the page, so frontend API calls already carry the session cookie; public sites are
not blocked by the gateway), and never add routes "as a precaution".

- `GET security/api-auth`: inspect `isPublished`, `visibility`, `protectPrivateApi`, and the current `publicPaths`.
- `PUT security/api-auth` with `{"protectPrivateApi": true}`: one-way opt-in for a legacy site
  (cannot be turned back off). Inspect the app for its external callbacks first, enable
  protection, and immediately add those paths so existing integrations keep working.
- `POST security/api-auth/public-paths` with `{"paths":["/api/stripe/webhook"]}`: add public
  paths. Applies immediately; a notice card is shown in chat only when the site is published and
  private.
- `DELETE security/api-auth/public-paths` with `{"path":"/api/stripe/webhook"}`: remove a public
  path immediately.

## Unpublishing and deleting a project

Agents cannot unpublish or delete a project; there is no Agent tool or public API for these actions.
When asked, direct the user to the project panel's Settings -> General in Manus:

- **Websites**: click `Unpublish` under `Publish & Access` to take the site offline, or `Delete`
  under `Website actions -> Delete website` at the bottom (owner-only, confirmed by typing the
  shown space ID).
- **Mobile apps and games**: open the project panel from the original task rather than
  `/app/websites`, then use `Delete` under `Project actions -> Delete project` at the bottom
  (owner-only, confirmed by typing the shown space ID; mobile apps and games have no separate
  `Unpublish` button, and `Delete project` also takes them offline).

Deleting a task does not delete the project or its published deployment. Never open `manus.im` or
ask the user to sign in to Manus in the browser to unpublish or delete a project.
