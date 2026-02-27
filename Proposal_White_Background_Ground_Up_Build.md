# Proposal: Ground-Up Build — Forced White Background Email Templates

---

## Objective

Build four new email templates from the ground up, engineered to **force a white background with dark text** — actively overriding and resisting dark mode colour inversion across as many email clients and devices as possible, with dark mode override techniques built into the foundation of each template.

---

## Scope

- Design and develop four new HTML email templates (Master, Birthday, Existing User, and New User) from scratch, with forced-white, dark-mode-resistant structure and styling built in from the start.
- Implement best practices for email HTML, including inline CSS, proper use of meta tags, conditional comments for Outlook, and fallback styling for clients that strip style blocks.
- Ensure all templates are responsive and render correctly across desktop, web, and mobile email clients — maintaining the forced white background and dark text in both light and dark mode.
- Test across different email clients and document the results.

---

## Deliverables

- Four fully coded, production-ready HTML email templates with forced-white dark mode overrides built in.
- A testing report showing results across major email clients (Apple Mail, Outlook Desktop, Outlook Web, Gmail, Yahoo Mail, and popular devices on both iOS and Android).
- A summary describing where the forced white background holds, partially holds, and does not hold.
- Source files and assets handed off in a format ready for import into Marketo.

---

## Approach

Because these templates are being built from scratch, we can take a more structural approach to forcing a white background — embedding the override logic into the foundation rather than layering it on top of existing code.

1. **Foundation-first dark mode overrides** — Meta tags, colour scheme declarations, and dark mode media queries designed to force white backgrounds and dark text will be embedded from the start, not layered on as afterthoughts.
2. **Inline-first styling** — All critical styles (background colours, text colours, borders) will be inlined directly on elements to force the intended appearance, reducing the risk of email clients stripping or overriding them.
3. **Hybrid layout structure** — Templates will use a hybrid of table-based layout (for Outlook compatibility) and modern CSS (for clients that support it), ensuring maximum cross-client rendering while preserving the forced white background.
4. **Image-based fallbacks for critical text** — Where live text is at high risk of being inverted by dark mode (resulting in white-on-white), we will recommend or implement image-based alternatives to guarantee visibility against the forced white background.
5. **Client-specific conditional logic** — Outlook conditional comments and targeted selectors for clients like Gmail and Apple Mail will be included where applicable to reinforce the forced white appearance.

---

## Known Limitations

Even with dark mode overrides built into the foundation, email client behaviour is not fully controllable. The forced white background may not hold in the following scenarios:

1. **Outlook Desktop for Windows** — Uses its own rendering engine for dark mode. CSS and HTML overrides are largely ineffective here, meaning the forced white background has very limited success in this client.
2. **Outlook Web and 365** — Uses its own dark mode selectors, which can strip out or ignore our forced styling. This often leads to inconsistent results where the white background may partially or fully revert to dark.
3. **Gmail on Android, iOS, and the web** — Handles dark mode differently across platforms and often removes style blocks entirely. There is no reliable CSS-based method to force a white background in Gmail's dark mode.
4. **Some Android devices** (e.g., Pixel, Samsung) — Can aggressively invert colours and ignore most forced styling attempts. The white background may not hold on these devices.
5. **Apple Mail** — Responds best to dark mode overrides and is the most likely client to respect the forced white background. However, certain device-level settings may still shift white to a light grey.
6. **Live text inversion** — Even when a white background is successfully forced, email clients may still invert live (coded) text in dark mode, resulting in white text on a white background. This is a core limitation. Using images for critical text is the only reliable workaround to maintain readability against the forced white background.
7. **Email client updates** — Email clients regularly update how they handle dark mode. Overrides that successfully force a white background today may stop working after a client update, so ongoing maintenance may be needed.

---

## What Changes Compared to the Override Approach

| | Override approach | Ground-up build |
|---|---|---|
| **Starting point** | Existing templates | Brand new templates |
| **Dark mode strategy** | Forced-white overrides layered on top of existing code | Forced-white overrides built into the foundation |
| **Risk of CSS conflicts** | Higher — existing styles may clash with forced overrides | Lower — no legacy code to conflict with |
| **Cross-client consistency** | Best effort given existing constraints | Better baseline, though same client-side limitations apply |
| **Maintenance** | Harder — override layers add complexity | Easier — cleaner, more predictable codebase |
| **Effort** | Lower | Higher |

---
