# Approach 2: Fresh Build – Effort Hours Estimate

## Project Overview
Build four new HTML email templates from scratch with dark mode resistance (forced white background, dark text) built into the foundation.

---

## Effort Breakdown

| #  | Task                                                        | Estimated Hours |
|----|-------------------------------------------------------------|-----------------|
|    | **1. Discovery & Planning**                                 |                 |
| 1.1| Review Manulife brand guidelines, existing assets & content | 2               |
| 1.2| Define template structure, layout grid & component library  | 2               |
| 1.3| Research latest dark mode behaviour across target clients   | 3               |
| 1.4| Document dark mode override strategy & fallback plan        | 2               |
|    | **Subtotal – Discovery & Planning**                         | **9**           |

| #  | Task                                                        | Estimated Hours |
|----|-------------------------------------------------------------|-----------------|
|    | **2. Template Development**                                 |                 |
| 2.1| Build base HTML/CSS foundation (table layout, reset styles, meta tags, Outlook conditional comments, dark mode media queries, color-scheme declarations) | 6 |
| 2.2| Master Template – full build with inline styles, responsive layout, dark mode overrides | 8 |
| 2.3| Birthday Template – full build with inline styles, responsive layout, dark mode overrides | 6 |
| 2.4| Existing User Template – full build with inline styles, responsive layout, dark mode overrides | 6 |
| 2.5| New User Template – full build with inline styles, responsive layout, dark mode overrides | 6 |
| 2.6| Image-based text elements for critical copy (dark mode fallback) | 4 |
| 2.7| Client-specific targeting (Gmail selectors, Apple Mail overrides, Outlook Windows workarounds) | 4 |
|    | **Subtotal – Template Development**                         | **40**          |

| #  | Task                                                        | Estimated Hours |
|----|-------------------------------------------------------------|-----------------|
|    | **3. Responsive Design & Cross-Client Compatibility**       |                 |
| 3.1| Mobile-responsive adjustments (all four templates)          | 4               |
| 3.2| Outlook Desktop (Windows) rendering fixes & conditional CSS | 3               |
| 3.3| Gmail (Web, iOS, Android) compatibility adjustments         | 3               |
| 3.4| Apple Mail & iOS Mail optimisation                          | 2               |
| 3.5| Yahoo Mail & other webmail client adjustments               | 2               |
|    | **Subtotal – Responsive & Compatibility**                   | **14**          |

| #  | Task                                                        | Estimated Hours |
|----|-------------------------------------------------------------|-----------------|
|    | **4. Quality Assurance & Testing**                          |                 |
| 4.1| Internal code review & HTML/CSS validation                  | 2               |
| 4.2| Litmus / Email on Acid testing – Light Mode (all clients)   | 3               |
| 4.3| Litmus / Email on Acid testing – Dark Mode (all clients)    | 4               |
| 4.4| Device testing – iOS (iPhone, iPad) & Android (Pixel, Samsung) | 3            |
| 4.5| Bug fixes & rendering adjustments from test results         | 5               |
| 4.6| Re-test after fixes                                         | 3               |
|    | **Subtotal – QA & Testing**                                 | **20**          |

| #  | Task                                                        | Estimated Hours |
|----|-------------------------------------------------------------|-----------------|
|    | **5. Documentation & Handoff**                              |                 |
| 5.1| Testing report – results across all major email clients     | 3               |
| 5.2| Summary document – where forced white holds, partially holds, and does not hold | 2 |
| 5.3| Marketo-ready file packaging & asset handoff                | 2               |
| 5.4| Knowledge transfer / walkthrough with team                  | 1               |
|    | **Subtotal – Documentation & Handoff**                      | **8**           |

---

## Effort Summary

| Phase                                  | Estimated Hours |
|----------------------------------------|-----------------|
| 1. Discovery & Planning               | 9               |
| 2. Template Development               | 40              |
| 3. Responsive Design & Compatibility  | 14              |
| 4. Quality Assurance & Testing        | 20              |
| 5. Documentation & Handoff            | 8               |
| **Total Estimated Effort**            | **91 hours**    |

---

## Assumptions
- Brand assets (logos, images, fonts, colour codes) are provided by Manulife.
- Content/copy for all four templates is provided and finalised before development begins.
- Access to Litmus, Email on Acid, or equivalent testing tool is available.
- Marketo instance access is available for final import validation.
- One round of revisions is included; additional revision cycles would require separate estimation.

## Known Limitations (Impact on Effort)
- Outlook Desktop (Windows) dark mode cannot be fully overridden via CSS/HTML; effort accounts for best-effort workarounds only.
- Gmail strips `<style>` blocks in many contexts; all critical styles are inlined, but some dark mode behaviour remains uncontrollable.
- Android device-level dark mode (Pixel, Samsung) may override email styles at the OS level; testing effort accounts for documenting these scenarios.
- Email client dark mode behaviour may change with future client updates, requiring ongoing maintenance beyond this scope.
