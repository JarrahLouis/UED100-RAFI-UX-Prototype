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

---

## Lighthouse Performance Measurement Reliability

**Date:** 3 December 2026

### Observation

Repeated mobile Lighthouse audits following the first performance optimisation produced substantial variations in performance scores despite no intervening source code modifications.

Observed scores ranged from 63 to above 95, with several results in the low 70s and the majority exceeding 95.

This variability raised concerns regarding the reliability of individual Lighthouse measurements as the sole basis for comparative performance evaluation.

### Methodological Refinement

Following consultation of Google's Lighthouse variability documentation, the performance evaluation methodology was revised to incorporate repeated measurements.

Subsequent formal performance evaluations will consist of five consecutive Lighthouse audits per device configuration, conducted under consistent testing conditions.

The following statistics will be recorded:

- Individual performance scores.
- Median performance score.
- Mean performance score.
- Minimum and maximum scores.
- Performance score range.
- Individual performance metrics.

The median performance score will serve as the primary comparative measure, with the remaining statistics providing context regarding performance consistency.

### Evaluation Criteria

The existing performance target of at least 90 will be applied to the median result rather than an individual audit.

All valid audit results will be retained to avoid selective reporting.

### Limitations

Lighthouse provides simulated laboratory measurements rather than actual customer performance data. Variability may arise from hardware resource availability, browser scheduling, simulated throttling and rendering behaviour.

Earlier single-run measurements will be retained as historical development evidence but interpreted cautiously.

### Reference

Google Chrome. (n.d.). *Score variability*. Lighthouse. GitHub. https://github.com/GoogleChrome/lighthouse/blob/main/docs/variability.md

---

## Interim Performance Optimisation – Repeated Evaluation

**Date:** 3 December 2026

**Development reference:** 3.07.8

**Testing environment:** Chrome, Lighthouse 13.5.0, mobile emulation, simulated throttling, locally hosted prototype.

### Optimisation Implemented

The original menu photograph was identified as a potential contributor to layout instability and inefficient resource prioritisation.

Its loading configuration was changed from eager loading with high fetch priority to lazy loading with low fetch priority. CSS was also introduced to explicitly preserve its displayed aspect ratio.

### Repeated Mobile Lighthouse Results

| Metric | Run 1 | Run 2 | Run 3 | Run 4 | Run 5 | Median |
|---|---:|---:|---:|---:|---:|---:|
| Performance | 96 | 96 | 96 | 96 | 98 | 96 |
| Accessibility | 100 | 100 | 100 | 100 | 100 | 100 |
| Best Practices | 100 | 100 | 100 | 100 | 100 | 100 |
| SEO | 100 | 100 | 100 | 100 | 100 | 100 |
| FCP (s) | 1.24 | 1.24 | 1.05 | 1.22 | 1.06 | 1.22 |
| LCP (s) | 2.71 | 2.71 | 2.70 | 2.71 | 2.41 | 2.71 |
| Speed Index (s) | 1.24 | 1.24 | 1.05 | 1.22 | 1.06 | 1.22 |
| TBT (ms) | 78 | 74 | 0 | 57 | 0 | 57 |
| CLS | 0 | 0 | 0 | 0 | 0 | 0 |

### Statistical Summary

- Number of formal test runs: 5
- Median performance score: 96
- Mean performance score: 96.4
- Minimum performance score: 96
- Maximum performance score: 98
- Performance score range: 2 points
- Runs meeting performance target: 5/5
- Resource transfer size: 1,001,144 bytes in every run
- Lighthouse audit warnings: None

A supplementary sixth audit reportedly achieved a performance score of 98. This result was excluded from the predefined five-run statistical analysis to maintain methodological consistency.

### Findings

All five formal audits recorded zero cumulative layout shift and passed the unsized-images audit.

The median mobile performance score exceeded the established target of 90, while accessibility, best practices and SEO maintained scores of 100.

Largest Contentful Paint remained marginally above the established target of 2.5 seconds, indicating potential for further optimisation.

### Limitations

Earlier exploratory audits produced substantially greater performance variability. Consequently, the latest results demonstrate consistency within the formal testing session but do not establish that intermittent performance degradation has been permanently eliminated.

Earlier single-run measurements are retained as historical development evidence rather than statistically equivalent comparisons.

### Decision

Retain the implemented image sizing and resource prioritisation corrections.

Defer additional responsive image variants, gallery thumbnail optimisation and CSS consolidation until the final refinement phase, when the complete website content and information architecture have been established.

**Status:** Interim overall performance target achieved. Further LCP optimisation remains an outstanding refinement.

---

## Post-Development Accessibility and Security Verification

**Date:** 3 December 2026

**Development reference:** 3.09

### Accessibility Verification

Manual accessibility testing was conducted following the introduction of new interactive components, persistent navigation and CSS animations.

Testing covered keyboard navigation, Windows Narrator screen-reader compatibility and reduced-motion preferences.

No outstanding accessibility issues were reported during these checks.

### Email Validation Correction

Baseline test FV11 identified that the enquiry form accepted email addresses containing a single-label domain, such as name@name.

Additional format validation was implemented to require a dotted domain while preserving existing browser validation and accessible error handling.

Regression testing confirmed that the previously accepted test address was rejected.

### Security Verification

| Test | Result |
|---|---|
| Empty required fields rejected | Pass |
| Invalid email addresses rejected | Pass |
| Whitespace-only required fields rejected | Pass |
| Valid fictional enquiries accepted | Pass |
| HTML test string not interpreted | Pass |
| Script test string not executed | Pass |
| No form data transmitted through Fetch/XHR | Pass |
| Prototype privacy disclaimer retained | Pass |
| No unexpected console errors | Pass |
| Correct external reservation destination | Pass |
| External reservation destination uses HTTPS | Pass |

**Security verification result:** 11/11 passed.

### Limitations

- Client-side validation does not replace server-side validation.
- Email format validation does not verify address ownership or existence.
- Input-handling tests provide limited evidence and do not constitute comprehensive penetration testing.
- The prototype does not implement backend enquiry processing or customer data storage.
- Local hosting does not establish production HTTPS security.
- Manual and automated accessibility testing does not establish full WCAG compliance.

### Outcome

The revised prototype retained its established security and privacy behaviours while introducing additional functionality and improved input validation.

No outstanding security defects were identified within the scope of the conducted tests.

**Status:** Ready for final validation.

---

## Final Cross-Browser Validation

**Date:** 3 December 2026

**Development reference:** 3.10

**Objective:**  
Verify consistent presentation and functionality across supported browsers following completion of prototype development.

**Testing environment:**  
Windows, Microsoft Edge and Mozilla Firefox, using the same browser versions as the baseline evaluation. Desktop and emulated mobile viewports were tested.

| Test | Edge | Firefox |
|---|---|---|
| Logo, header and hero presentation | Pass | Pass |
| Restaurant introduction layout | Pass | Pass |
| Gallery layout and image loading | Pass | Pass |
| Gallery enlargement and dismissal | Pass | Pass |
| Menu accordion functionality | Pass | Pass |
| Dietary filtering and options checkbox | Pass | Pass |
| Persistent navigation and section links | Pass | Pass |
| Responsive

---

## Final Lighthouse Performance Evaluation

**Date:** 3 December 2026

**Development reference:** 3.12

**Testing environment:**  
Google Chrome on Windows, Lighthouse version 13.5.0, locally hosted prototype using Visual Studio Code Live Server.

### Methodology

Five consecutive mobile and five consecutive desktop Lighthouse audits were conducted against the feature-frozen prototype. All results were retained without selective exclusion.

Median values were used as the primary comparative measurement to reduce the influence of individual performance fluctuations.

### Individual Performance Scores

| Run | Desktop | Mobile |
|---|---:|---:|
| 01 | 98 | 80 |
| 02 | 98 | 85 |
| 03 | 98 | 56 |
| 04 | 98 | 85 |
| 05 | 99 | 67 |
| Mean | 98.2 | 74.6 |
| Median | 98 | 80 |
| Range | 1 | 29 |

Accessibility, Best Practices and SEO achieved scores of 100 in all ten audits.

### Median Performance Metrics

| Metric | Desktop | Mobile |
|---|---:|---:|
| First Contentful Paint | 0.33 s | 1.38 s |
| Largest Contentful Paint | 1.07 s | 1.97 s |
| Speed Index | 0.33 s | 1.38 s |
| Total Blocking Time | 0 ms | 197 ms |
| Cumulative Layout Shift | 0.000 | 0.282 |
| Resource transfer | 1,138 KiB | 958 KiB |

### Findings

Desktop performance remained consistently high despite the substantial expansion of multimedia content and interactive functionality.

Mobile performance demonstrated greater variability. Environmental benchmark indices ranged from 424.5 to 2,499.5, suggesting that available processing resources influenced individual audit results.

Mobile Cumulative Layout Shift remained an outstanding concern, with four of the five audits recording approximately 0.282. Lighthouse identified the main content container as the affected element, although the underlying cause was not conclusively established.

### Recommendations

- Investigate mobile layout stability during initial page rendering.
- Introduce additional responsive image sizes where appropriate.
- Optimise resource compression within a production hosting environment.
- Conduct performance evaluation on physical mobile devices before commercial deployment.

### Limitations

The audits were conducted within a simulated, locally hosted environment and do not represent real-world production performance.

The original baseline consisted of individual audits, whereas the final evaluation used five repeated audits per device category. This methodological difference limits direct statistical comparison.

Automated accessibility scores do not establish comprehensive accessibility compliance or replace manual evaluation.

### Outcome

The final prototype maintained excellent desktop performance and maximum automated accessibility, best practices and SEO scores.

Mobile performance and layout stability remain opportunities for future refinement. Further optimisation was deferred to maintain assessment scope and prioritise participant validation.

**Evidence:**  
Ten Lighthouse JSON reports retained within Assessment_3_Evidence/05_Retesting/.