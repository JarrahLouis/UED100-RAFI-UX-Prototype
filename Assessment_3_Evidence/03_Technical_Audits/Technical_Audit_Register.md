# Technical Audit Register

**Project:** RAFI North Sydney UX Prototype  
**Subject:** UED100 – User Experience Design  
**Baseline prototype commit:** 15d5789

## A01 / A02 – Baseline Mobile Lighthouse Audit

**Date:** 1 December 2026  
**Tool:** Google Lighthouse 13.5.0  
**Browser:** Google Chrome 156  
**Environment:** VS Code Live Server (localhost)  
**Mode:** Navigation  
**Device:** Mobile  
**Throttling:** Simulated, 4× CPU slowdown

### Category Scores

| Category | Baseline | Revised |
|---|---:|---:|
| Performance | 100 | Pending |
| Accessibility | 100 | Pending |
| Best Practices | 100 | Pending |
| SEO | 100 | Pending |

### Performance Metrics

| Metric | Baseline | Revised |
|---|---:|---:|
| First Contentful Paint | 0.91 s | Pending |
| Largest Contentful Paint | 1.36 s | Pending |
| Speed Index | 0.91 s | Pending |
| Total Blocking Time | 0 ms | Pending |
| Cumulative Layout Shift | 0.025 | Pending |
| Total page transfer size | 99 KiB | Pending |

### Findings

The original prototype achieved the maximum Lighthouse score across all four evaluated categories. Performance measurements indicate a lightweight and efficient front-end implementation under the selected laboratory testing conditions.

### Design Implications

Subsequent revisions should improve visual presentation, multimedia content and usability while preserving the existing technical strengths. Additional assets should be optimised to minimise performance degradation.

### Limitations

Automated accessibility scores do not establish full WCAG compliance. Manual accessibility and assistive technology testing remain necessary. Local hosting and simulated network conditions limit the generalisability of performance results to production environments.

### Evidence

- A01_A02_Baseline_Lighthouse_Mobile.png
- A01_A02_Baseline_Lighthouse_Mobile.json

---

---

## A01 / A02 – Baseline Desktop Lighthouse Audit

**Date:** 1 December 2026  
**Tool:** Google Lighthouse 13.5.0  
**Browser:** Google Chrome 156  
**Environment:** VS Code Live Server (localhost)  
**Mode:** Navigation  
**Device profile:** Desktop  
**Throttling:** Simulated, 1× CPU slowdown

### Category Scores

| Category | Baseline | Revised |
|---|---:|---:|
| Performance | 100 | Pending |
| Accessibility | 100 | Pending |
| Best Practices | 100 | Pending |
| SEO | 100 | Pending |

### Performance Metrics

| Metric | Baseline | Revised |
|---|---:|---:|
| First Contentful Paint | 0.28 s | Pending |
| Largest Contentful Paint | 0.36 s | Pending |
| Speed Index | 0.32 s | Pending |
| Total Blocking Time | 0 ms | Pending |
| Cumulative Layout Shift | 0.000 | Pending |
| Total page transfer size | 99 KiB | Pending |

### Testing Observation

The initial desktop audit displayed the prototype using a narrow viewport. The browser window was subsequently maximised and the audit repeated to capture the intended desktop layout. All four Lighthouse category scores remained at 100.

### Findings

The prototype demonstrated excellent laboratory performance across both mobile and desktop audit profiles. All selected performance thresholds were satisfied.

### Evidence

- A01_A02_Baseline_Lighthouse_Desktop.png
- A01_A02_Baseline_Lighthouse_Desktop.json

---

## A03 – Baseline Responsive Design Evaluation

**Date:** 1 December 2026  
**Tool:** Chrome Developer Tools – Device Toolbar  
**Method:** Manual functional and visual inspection

### Viewport Configuration

| Device | Width | Height |
|---|---:|---:|
| Mobile | 390 px | 844 px |
| Tablet | 768 px | 1024 px |
| Desktop | 1440 px | 900 px |

### Test Results

| Test criterion | Mobile | Tablet | Desktop |
|---|---|---|---|
| No unintended horizontal scrolling | Pass | Pass | Pass |
| Text readable without zooming | Pass | Pass | Pass |
| Navigation visible and functional | Pass | Pass | Pass |
| Menu categories expand and collapse | Pass | Pass | Pass |
| Images scale without distortion | Pass | Pass | Pass |
| Reservation buttons accessible | Pass | Pass | Pass |
| Enquiry form fits viewport | Pass | Pass | Pass |
| No overlapping or clipped content | Pass | Pass | Pass |

**Total checks:** 24  
**Passed:** 24  
**Failed:** 0  
**Pass rate:** 100%

### Findings

No functional or visual layout failures were identified during manual testing at the three selected viewport dimensions.

### Design Implications

The existing responsive architecture provides a suitable foundation for further visual and multimedia improvements. Subsequent changes should preserve the responsive behaviour demonstrated during baseline testing.

### Limitations

Browser-based viewport emulation does not fully reproduce physical device characteristics or differences between browser rendering engines. Cross-browser testing and participant testing remain necessary.

### Evidence filenames

- A03_Baseline_Mobile_390x844.png
- A03_Baseline_Tablet_768x1024.png
- A03_Baseline_Desktop_1440x900.png

---

---

## A02.1 – Baseline Manual Keyboard Accessibility Evaluation

**Date:** 1 December 2026  
**Browser:** Google Chrome 156  
**Method:** Manual keyboard-only interaction  
**Environment:** VS Code Live Server (localhost)  
**Reference criteria:** WCAG 2.1 – 2.1.1 Keyboard, 2.1.2 No Keyboard Trap, 2.4.3 Focus Order and 2.4.7 Focus Visible

### Test Results

| Test criterion | Result |
|---|---|
| All interactive elements can receive keyboard focus | Pass |
| Focus indicator is clearly visible | Pass |
| Focus order follows a logical sequence | Pass |
| Mobile navigation can be operated using the keyboard | Pass |
| Menu categories can be expanded and collapsed | Pass |
| Reservation links can be activated | Pass |
| All enquiry form fields can be reached | Pass |
| Form submission button can be activated | Pass |
| No keyboard traps are encountered | Pass |
| Reverse navigation using Shift + Tab works correctly | Pass |

**Total checks:** 10  
**Passed:** 10  
**Failed:** 0  
**Pass rate:** 100%

### Findings

The baseline prototype supported keyboard-only navigation across the tested interactive elements. Visible focus indicators provided clear visual feedback, and no keyboard traps or illogical focus sequences were identified during testing.

### Design Implications

Existing keyboard accessibility features should be preserved during subsequent visual and functional refinements. Any additional interactive components must remain operable without requiring a mouse.

### Limitations

Successful keyboard navigation does not establish full WCAG compliance. Screen-reader compatibility and additional manual accessibility criteria require separate evaluation.

### Evidence

- A02_Baseline_Keyboard_Focus.png

---

---

## A02.2 – Baseline Screen-Reader Accessibility Evaluation

**Date:** 1 December 2026  
**Assistive technology:** Microsoft Windows Narrator  
**Browser:** Google Chrome 156  
**Environment:** VS Code Live Server (localhost)  
**Method:** Manual assistive technology testing

### Test Results

| ID | Test criterion | Result |
|---|---|---|
| SR01 | Page title announced correctly | Pass |
| SR02 | Headings announced meaningfully | Pass |
| SR03 | Navigation links announced correctly | Pass |
| SR04 | Image alternative text communicated | Pass |
| SR05 | Collapsible menu categories and states announced | Pass |
| SR06 | Mobile navigation control identified correctly | Pass |
| SR07 | Reservation link purposes communicated | Pass |
| SR08 | Form fields and associated labels announced | Pass |
| SR09 | Form validation errors communicated | Pass |
| SR10 | Successful form submission feedback communicated | Pass |

**Total checks:** 10  
**Passed:** 10  
**Failed:** 0  
**Pass rate:** 100%

### Observations

The evaluator had no previous experience using Windows Narrator but was able to become familiar with its basic operation within a short period. The screen reader communicated the tested website sections accurately and clearly. No failures were identified across the ten selected evaluation criteria.

### Findings

The baseline prototype demonstrated effective interoperability with Windows Narrator during the selected testing scenarios. These findings complement the automated Lighthouse accessibility results and manual keyboard accessibility evaluation.

### Design Implications

Subsequent prototype revisions should preserve meaningful semantic structures, accessible control labels, interaction states and audible feedback. Additional multimedia and interactive components should be evaluated using the same assistive technology.

### Limitations

Testing was conducted using one screen reader and browser combination by a novice screen-reader user. The results do not establish universal assistive technology compatibility or full WCAG compliance.

### Assessment 2 Feedback Reference

F06 – Cross-browser and screen-reader testing.

---

---

## A08 – Baseline Cross-Browser Compatibility Evaluation

**Date:** 2 December 2026  
**Environment:** Windows 11 / VS Code Live Server (localhost)  
**Method:** Manual visual and functional testing

### Browser Configuration

| Browser | Version | Rendering engine |
|---|---|---|
| Google Chrome | 156 | Blink |
| Microsoft Edge | 158.0.4370.45 | Blink |
| Mozilla Firefox | 161.0 | Gecko |

Google Chrome was evaluated during the preceding baseline technical audits. Microsoft Edge and Mozilla Firefox were subjected to additional structured compatibility testing.

### Test Results

| Test criterion | Edge | Firefox |
|---|---|---|
| Page loads and renders correctly | Pass | Pass |
| Typography, colours and images display correctly | Pass | Pass |
| Navigation links function correctly | Pass | Pass |
| Menu categories expand and collapse | Pass | Pass |
| Responsive navigation operates correctly | Pass | Pass |
| Reservation links reach the intended destination | Pass | Pass |
| Invalid form entries trigger validation | Pass | Pass |
| Valid demonstration form submission succeeds | Pass | Pass |
| Keyboard focus indicators remain visible | Pass | Pass |
| No unexpected layout or interaction issues | Pass | Pass |

**Total checks:** 20  
**Passed:** 20  
**Failed:** 0  
**Pass rate:** 100%

### Findings

No functional compatibility issues were identified during the selected tests. The prototype demonstrated consistent behaviour across Chromium-based browsers and Firefox's Gecko rendering engine.

### Design Implications

The existing lightweight HTML, CSS and JavaScript architecture provides a suitable foundation for further development. Subsequent visual and functional improvements should preserve compatibility across the tested browsers.

### Limitations

Testing was conducted on a single operating system. Safari and the WebKit rendering engine have not yet been evaluated. Browser-based responsive testing does not fully replicate physical mobile device behaviour.

### Assessment 2 Feedback Reference

F06 – Cross-browser and screen-reader testing.

### Evidence

- A08_Baseline_Edge.png
- A08_Baseline_Firefox.png

---

---

## A04 – Baseline Console and Network Evaluation

**Date:** 2 December 2026  
**Browser:** Google Chrome 156  
**Tool:** Chrome Developer Tools – Console and Network panels  
**Environment:** VS Code Live Server (localhost)  
**Method:** Manual runtime inspection with browser caching disabled during network testing

### Test Results

| Test criterion | Result |
|---|---|
| No unexpected JavaScript errors on page load | Pass |
| No JavaScript errors during navigation | Pass |
| No JavaScript errors during menu interactions | Pass |
| No JavaScript errors during form validation | Pass |
| No JavaScript errors during form submission | Pass |
| No failed resource requests | Pass |
| No unexpected third-party requests | Pass |
| No observed transmission of enquiry form data | Pass |

**Total checks:** 8  
**Passed:** 8  
**Failed:** 0

### Network Resource Analysis

| Resource | HTTP status | Transfer size |
|---|---|---|
| HTML document | 200 | 14.6 kB |
| CSS stylesheet | 200 | 20.4 kB |
| JPEG photograph | 200 | 55.0 kB |
| JavaScript file | 200 | 10.9 kB |
| WebSocket | 101 | 0.0 kB |

**Total requests:** 5  
**Total transferred:** 101 kB  
**DOMContentLoaded:** 203 ms

### Findings

All required website resources loaded successfully. No unexpected runtime errors or third-party requests were reported during the selected testing scenarios.

The observed WebSocket connection is consistent with the automatic refresh functionality provided by the Live Server development environment.

Successful demonstration enquiry form submission generated no new network requests, supporting the intended client-side-only operation of the prototype.

### Design Implications

Subsequent revisions should preserve runtime reliability, minimise unnecessary external dependencies and maintain the privacy-conscious behaviour of the demonstration enquiry form.

Photography accounts for approximately 54.5% of the baseline transfer size. Additional multimedia assets should therefore be carefully optimised.

### Limitations

Testing was conducted within a local development environment. The absence of observed network requests does not establish comprehensive application security or production infrastructure security.

### Evidence

- A04_Baseline_Console.png
- A04_Baseline_Network_Page_Load.png
- A04_Baseline_Network_Form_Submission.png

---

---

## A05 – Baseline Input Validation and Form Security Evaluation

**Date:** 2 December 2026  
**Browser:** Google Chrome 156  
**Environment:** VS Code Live Server (localhost)  
**Method:** Manual positive, negative and edge-case input testing

### Test Results

| ID | Test criterion | Result |
|---|---|---|
| FV01 | Empty form submission prevented | Pass |
| FV02 | Missing name rejected | Pass |
| FV03 | Invalid email address rejected | Pass |
| FV04 | Incomplete email address rejected | Pass |
| FV05 | Missing enquiry type rejected | Pass |
| FV06 | Missing message rejected | Pass |
| FV07a | Whitespace-only name rejected | Pass |
| FV07b | Whitespace-only message rejected | Pass |
| FV08 | Accented characters and apostrophes accepted | Pass |
| FV09 | Long message handled without interface failure | Pass |
| FV10 | Valid demonstration submission successful | Pass |
| FV11 | Email address without domain suffix rejected | Fail |

**Total checks:** 12  
**Passed:** 11  
**Failed:** 1  
**Pass rate:** 91.7%

### Technical Finding T01 – Insufficient Email Validation

**Severity:** Low

**Test input:** `name@name`

**Expected behaviour:** The form rejects an email address without a domain suffix, in accordance with the proposed business requirements.

**Observed behaviour:** The form accepts the address, displays successful validation feedback and clears the input fields.

### Findings

The prototype demonstrated effective validation of required fields, whitespace-only inputs and common invalid email formats. However, the existing email validation permits addresses without a domain suffix.

Although this behaviour is permitted by standard HTML email validation, it does not adequately satisfy the intended requirements of a public-facing restaurant enquiry form.

### Potential Business Impact

Acceptance of unsuitable email addresses could prevent restaurant staff from responding to customer enquiries in a production implementation, potentially resulting in lost reservation opportunities.

### Recommended Improvement

Implement additional email format validation requiring a domain suffix while preserving support for legitimate email address variations. Provide meaningful error feedback when the additional validation requirement is not satisfied.

### Limitations

Client-side validation cannot establish whether an email address exists or is capable of receiving messages. A production implementation would also require server-side validation.

### Evidence

- A05_Baseline_Empty_Form.png
- A05_Baseline_Invalid_Email.png
- A05_Baseline_Valid_Submission.png

The FV11 result was documented through direct observation. A duplicate successful submission screenshot was considered unnecessary because the form automatically clears its input fields following successful validation.

### Assessment 2 Feedback Reference

F04 – Strengthen connections between technical design decisions and business requirements.

---

---

## A06 – Baseline Cross-Site Scripting (XSS) Evaluation

**Date:** 2 December 2026  
**Browser:** Google Chrome 156  
**Environment:** VS Code Live Server (localhost)  
**Method:** Controlled input testing and JavaScript source code inspection

### Test Results

| ID | Test criterion | Result |
|---|---|---|
| XSS01 | Script-based input does not execute | Pass |
| XSS02 | HTML event-handler input does not execute | Pass |
| XSS03 | HTML markup is not rendered as executable content | Pass |
| XSS04 | Special characters are handled safely | Pass |

**Total checks:** 4  
**Passed:** 4  
**Failed:** 0

### Testing Observation

The initial XSS04 test string was rejected because it did not satisfy the minimum message length requirement of ten characters. The test was repeated using a longer string containing special characters. The form subsequently accepted the input without unexpected behaviour or observed script execution.

### Source Code Inspection

Inspection of script.js confirmed the following defensive programming measures:

- Validation and status messages are displayed using textContent.
- No executable uses of innerHTML or eval() were identified.
- User input is not reflected into dynamically generated HTML.
- Default browser form submission is prevented using event.preventDefault().
- Input fields are cleared following successful demonstration validation.
- Form submission is enabled only after the JavaScript submission handler is registered.

### Findings

No script execution, unintended HTML rendering or unexpected interface behaviour was observed during the selected test scenarios.

The existing implementation demonstrates appropriate defensive handling of input within the limited scope of the front-end prototype.

### Design Implications

Subsequent development should preserve safe DOM manipulation practices and avoid introducing unsafe rendering of user-supplied content.

### Limitations

The prototype does not include server-side processing, persistent data storage or dynamic rendering of submitted messages. Consequently, these results do not establish comprehensive protection against all forms of XSS.

A production implementation would require additional security controls, including context-appropriate output encoding and server-side validation.

### Evidence

- Manual XSS test results recorded in this register.
- Original RAFI_Prototype/script.js source code.
- Baseline Git commit 15d5789.

---

---

## A07 – Baseline HTTPS and External Dependency Evaluation

**Date:** 2 December 2026  
**Browser:** Google Chrome 156  
**Environment:** VS Code Live Server (localhost)  
**Method:** Source code inspection, network inspection and external reservation destination verification

### Test Results

| Test criterion | Result |
|---|---|
| Correct RAFI North Sydney reservation service opens | Pass |
| Final reservation destination uses HTTPS | Pass |
| No browser certificate or connection security warnings | Pass |

**Total checks:** 3  
**Passed:** 3  
**Failed:** 0

### Verified Reservation Destination

https://www.sevenrooms.com/explore/rafi/reservations/create/search/

### Third-Party Console Observations

Inspection of the external SevenRooms reservation platform identified the following console messages:

- FullStory analytics initialisation messages.
- HTTP 403 response associated with an authentication token refresh request.
- HTTP 404 response associated with a missing favicon.
- A performance warning concerning a preloaded resource.

These messages originated from the external reservation platform rather than the locally hosted prototype. No interruption to the intended reservation navigation was observed.

### Findings

The prototype successfully directs users to the correct reservation platform using HTTPS. No unexpected external dependencies were observed during the preceding local page-load audit, and no enquiry form data transmission was observed.

### Design Implications

External reservation integrations introduce dependencies beyond the direct control of the website developer. Although the prototype can provide an appropriate and secure navigation pathway, the availability, performance and security of the destination platform remain dependent on the third-party provider.

### Limitations

The prototype is hosted locally using HTTP over a loopback address. Production TLS certificates, HTTPS enforcement, security headers and server-side security controls have not been evaluated.

The absence of browser certificate warnings does not constitute a comprehensive security assessment of the external reservation platform.

### Evidence

- A07_Baseline_HTTPS_Reservation.png