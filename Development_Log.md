# UED100 - Assessment 2 - RAFI Sydney UX Prototype

## Development Log

### Project Overview

Project: RAFI Sydney mobile menu and booking prototype

Objective:
Improve the mobile menu and venue-specific reservation
experience identified in Assessment 1.

Technologies:

- HTML5
- CSS3
- Vanilla JavaScript
- Visual Studio Code

Framework decision:
Custom CSS rather than Bootstrap 5.

Rationale:
A lightweight implementation supports the mobile
performance recommendations from Assessment 1.
It also provides direct control over responsive
design and accessibility improvements.

### Prototype Scope and Limitations

This prototype focuses on the RAFI North Sydney
mobile menu and reservation journey.

It demonstrates a proposed solution to the
venue-selection and menu-readability problems
identified in Assessment 1.

The prototype does not implement a corresponding
URBNSURF menu, nor does it provide a live
reservation or enquiry-processing system.

Menu items and prices are illustrative only.

Future development could extend the shared
components to URBNSURF and integrate them with
verified restaurant content.

---

## Development Entries

### Entry 001 - Initial Project Setup

Date: 12 November 2026

Files created:

- index.html
- style.css
- script.js
- Assets folder

Changes:
Established the project structure and created
the initial semantic HTML document.

Design rationale:
Semantic HTML improves document organisation
and supports assistive technologies.

Assessment 1 connection:
Addresses recommendations for improved
accessibility and maintainable front-end code.

Testing:

- HTML page opened successfully in a browser.
- Navigation links tested manually.
- Page sections accessible through anchor links.

Status: Completed

---

### Entry 002 - Initial CSS Styling

Date: 13 November 2026

Files modified:

- style.css

Changes:

- Introduced reusable CSS colour variables.
- Applied RAFI-inspired branding.
- Styled header, navigation and footer.
- Added responsive spacing and layout rules.
- Implemented visible keyboard focus indicators.
- Added reduced-motion support.

Design rationale:
Preserve RAFI's established visual identity while
improving readability, consistency and accessibility.

Assessment 1 connection:
Addresses issues concerning mobile readability
and unclear keyboard focus indicators.

Testing:

- CSS successfully loaded in browser.
- Brand colours and layout visually checked.
- Keyboard Tab navigation tested successfully.
- Focus indicators confirmed visible.

Further testing required:

- Mobile viewport testing.
- Colour contrast evaluation.
- Screen-reader testing.
- Cross-browser compatibility.

Status: Completed initial implementation

---

### Entry 003 - Structured Restaurant Menu

Date: 14 November 2026

Files modified:

- index.html
- style.css

Changes:

- Introduced clearly organised menu categories.
- Created reusable menu-item structures.
- Added separate elements for dish names and prices.
- Introduced dietary information labels.
- Added descriptive HTML section headings.
- Applied CSS styling for improved readability.
- Added responsive menu styling for larger screens.
- Included comments explaining design decisions.

Design rationale:
The original RAFI menus were lengthy and text-heavy.
Separating dishes into clearly defined categories
improves visual hierarchy and helps users scan menus
without unnecessary reading effort.

Assessment 1 connection:
Addresses the identified difficulty distinguishing
individual menu items on mobile devices.

Technical decisions:

- Semantic HTML for meaningful content structure.
- CSS Flexbox for dish names and prices.
- Reusable CSS classes for consistent formatting.
- Responsive styling for different screen sizes.
- No JavaScript dependency for essential content.

Sample content:
Dish names and prices are illustrative placeholders.
They must not be presented as verified RAFI offerings.

Testing:

- All three menu categories display correctly
- Dish names, descriptions, prices and dietary labels remain clearly distinguishable
- At a narrow browser width, text wraps correctly.
- Desktop layout visually reviewed
- No layout issues reported during manual testing
- Recorded the 375 × 824 screenshot test

Further testing required:

- Check accessibility using Lighthouse.
- Test keyboard interaction after adding collapsible menu categories.
- Check layouts in additional browsers

Evidence to preserve:

- Screenshot of desktop menu layout.
- Screenshot of mobile menu layout.

Status: Completed initial implementation and manual layout checks.

Next steps:

- Verify the responsive menu layout.
- Implement collapsible menu categories.
- Add venue-specific booking navigation.

---

### Entry 004 - Interactive Menu Categories

Date: 15 November 2026

Files modified:

- index.html
- style.css
- script.js

Changes:

- Added interactive category buttons.
- Introduced expandable menu content containers.
- Added JavaScript event listeners.
- Implemented open and closed menu states.
- Added visual indicators for category states.
- Preserved native keyboard button behaviour.
- Added ARIA attributes for accessibility.
- Implemented progressive enhancement.

Design rationale:
Collapsible menu categories reduce unnecessary
scrolling and allow customers to focus on
relevant menu sections.

Assessment 1 connection:
Addresses the lengthy, text-heavy mobile menu
and recommends more accessible interactions.

Technical decisions:

- Vanilla JavaScript for lightweight interaction.
- CSS classes to control content visibility.
- Native HTML buttons for keyboard accessibility.
- aria-expanded for accessible state information.
- All content remains visible without JavaScript.

Testing:
Pending manual functional and accessibility checks.

Evidence to preserve:

- Screenshot of collapsed mobile categories.
- Screenshot with multiple categories expanded.
- Screenshot of visible keyboard focus.
- Record of JavaScript-disabled behaviour.

Status: Core interactions implemented; visual checks completed, remaining checks pending

Next steps:

- Complete interaction testing.
- Check browser Console for errors.
- Add venue-specific booking navigation.
- Begin implementing the mobile navigation menu.

Bug identified - Duplicate menu content

Observation:
During mobile testing at 375 x 824 pixels,
collapsed menu categories were functioning,
but original menu content remained visible
beneath the interactive menu.

Likely cause:
Legacy HTML from Entry 003 was not fully
removed when implementing Entry 004.

Correction implemented:

- Identified obsolete HTML from Entry 003.
- Removed the duplicated menu category markup.
- Retained the interactive Entry 004 components.
- Refreshed the page and visually checked the layout.

Verification:

- Duplicate menu content no longer visible.
- Collapsed categories display correctly.
- Expanded Desserts category displays its content.
- Reservation section follows the menu correctly.

Status: Resolved - visually verified.

Lessons learned:
When replacing HTML components, ensure all
obsolete markup is removed, including matching
opening and closing tags.

This issue also demonstrated the importance
of testing changes incrementally.

---

### Entry 005 - Venue-Specific Booking Navigation

Date: 15 November 2026

Files modified:

- index.html
- style.css

Changes:

- Replaced general RAFI website link.
- Introduced direct North Sydney booking link.
- Added descriptive booking button text.
- Added notice identifying SevenRooms as the
  external reservation service.
- Improved mobile booking button layout.
- Added code comments explaining decisions.

Design rationale:
The original booking journey required customers
to reselect their venue after viewing the menu.

Direct venue-specific navigation removes this
unnecessary step while preserving RAFI's
existing reservation provider.

Assessment 1 connection:
Addresses the primary usability issue identified
during mobile booking journey analysis.

Technical decisions:

- Native HTML hyperlink rather than JavaScript.
- HTTPS destination.
- Descriptive link text for accessibility.
- No customer data collection in the prototype.
- Responsive button styling using CSS.

Testing:

- Verified reservation button displays correctly
  in the 375 x 824 mobile viewport.
- Followed the booking link to SevenRooms.
- Confirmed the destination identifies
  RAFI North Sydney.
- Confirmed the venue address is displayed.
- Confirmed reservation options are available
  without repeating venue selection.
- Visually verified booking notice and layout.

Further testing required:

- Keyboard navigation and activation.
- JavaScript-disabled navigation.
- Cross-browser testing.

Evidence:

- Entry 005_Mobile.png
- Entry 005_Mobile_Reservations.png

Status:
Core booking navigation implemented and
visually verified. Remaining accessibility
checks pending.

Assessment 1 finding addressed:
The unnecessary venue-reselection step has
been eliminated from the prototype journey.

Next steps:

- Verify direct booking destination.
- Implement responsive mobile navigation.
- Prepare submission documentation.

---

### Entry 006 - Responsive Mobile Navigation

Date: 15 November 2026

Files modified:

- index.html
- style.css
- script.js

Changes:

- Added mobile navigation toggle button.
- Implemented responsive navigation layout.
- Introduced JavaScript show/hide functionality.
- Added appropriate ARIA state information.
- Implemented automatic closing after navigation.
- Preserved navigation without JavaScript.
- Retained existing desktop navigation.

Design rationale:
A collapsible mobile navigation menu reduces
the space occupied by navigation controls,
while keeping key destinations accessible.

Assessment 1 connection:
Addresses mobile navigation and accessibility
recommendations identified during the original
website analysis.

Technical decisions:

- Semantic HTML navigation.
- Native button for keyboard functionality.
- CSS media queries for responsive behaviour.
- JavaScript for conditional visibility.
- Progressive enhancement for reliability.

Testing:

- Desktop navigation visually verified.
- Mobile navigation tested at 375 x 824 pixels.
- Hamburger button visible in collapsed state.
- Navigation links displayed vertically when open.
- Button icon changes between open and closed.
- Restaurant menu layout remains intact.
- No horizontal overflow observed in screenshots.

Further testing required:

- Keyboard activation using Enter and Space.
- Navigation link behaviour.
- JavaScript-disabled navigation.
- Cross-browser compatibility.

Evidence:

- Entry 006_Desktop.png
- Entry 006_Mobile.png
- Entry 006_Mobile_Expanded.png

Status:
Responsive navigation implemented and
visually verified. Accessibility testing pending.

Next steps:

- Verify responsive behaviour.
- Implement contact/enquiry form.
- Complete final testing.
- Prepare technical rationale and submission.

---

### Entry 007 - Contact and Enquiry Form

Date: 15 November 2026

Files modified:

- index.html
- style.css
- script.js

Changes:

- Added a contact and enquiry form.
- Added fields for name, email, enquiry
  type and message.
- Added explicit field labels.
- Implemented JavaScript validation.
- Added field-specific error messages.
- Added accessible status feedback.
- Added responsive form styling.
- Added a Contact navigation link.
- Prevented real form submission.

Design rationale:
The form demonstrates interactive user input,
clear error handling and accessible feedback.

It provides a consistent enquiry interface
while maintaining the visual style of the
RAFI prototype.

Technical decisions:

- Semantic HTML form elements.
- CSS for responsive input layouts.
- JavaScript event listeners and validation.
- textContent for safe feedback rendering.
- No backend or customer data storage.
- Dummy information used for testing.

Security considerations:
Client-side validation improves usability
but cannot provide complete security.
Production forms require server-side validation,
secure transport and appropriate data handling.

Testing:

- Confirmed all four form fields display correctly.
- Submitted an empty form and verified that
  field-specific validation messages appeared.
- Confirmed invalid fields display red borders.
- Confirmed a summary error message is displayed.
- Tested successful validation using sample data.
- Verified that successful validation displays
  a confirmation without claiming an enquiry
  was actually sent.
- Confirmed form fields reset after success.

Further testing required:

- Invalid email format and short message tests.
- Keyboard navigation and focus behaviour.
- Responsive testing at 375px width.
- Cross-browser compatibility.

Evidence:

- Entry 007_Form_Empty.png
- Entry 007_Form_Errors.png
- Entry 007_Form_Success.png

Status:
Core form validation implemented and manually
verified. Remaining accessibility and responsive
checks pending.

Next steps:

- Verify form functionality.
- Complete responsive and accessibility tests.
- Prepare the Figma wireframe and Git repository.
- Write the technical rationale.
- Package final submission files.

---

### Entry 008 - Code Review and Formatting

Date: 15 November 2026

Files reviewed:

- index.html
- style.css
- script.js
- Development_Log.md

Changes:

- Standardised indentation and code formatting.
- Reviewed matching HTML tags.
- Checked CSS and JavaScript organisation.
- Corrected outdated code comments.
- Updated development documentation.
- Reviewed source-code accessibility practices.

Design rationale:
Consistent formatting and clear documentation
improve readability, maintainability and
the ability to identify coding errors.

Testing:

- Reviewed HTML indentation and element nesting.
- Confirmed CSS formatting is consistent.
- Checked JavaScript syntax successfully.
- Verified development log structure and headings.
- Browser regression testing remains outstanding.

Status:
Code formatting and documentation review completed.
Final browser regression testing pending.

---

### Entry 009 - Git Version Control

Date: 15 November 2026

Tools:

- Git
- GitHub
- Visual Studio Code Source Control

Changes:

- Initialised a Git repository in the ASS2 folder.
- Created the initial commit containing the
  working prototype and development documentation.
- Published the repository to GitHub.
- Configured the local main branch to track
  the remote origin/main branch.

Issue encountered:
Git initially attempted to authenticate using
a different GitHub account from the repository
owner, resulting in a 403 permission error.

Resolution:
Corrected the GitHub authentication process
and successfully connected the local repository
to the remote repository.

Verification:

- GitHub repository accessible.
- RAFI_Prototype folder visible.
- Testing_Evidence folder visible.
- Development_Log.md visible.
- Main branch published successfully.
- Local working tree clean at verification.

Repository:
https://github.com/JarrahLouis/UED100-RAFI-UX-Prototype

Status: Completed

---

### Entry 010 - Responsive Wireframe Design

Date: 15 November 2026

Tool:

- Figma

Design deliverables:

- Mobile wireframe
- Desktop wireframe

Changes:

- Created a mobile layout representing the
  responsive RAFI North Sydney prototype.
- Created a desktop layout with horizontal
  navigation and a centred content area.
- Represented expandable restaurant categories.
- Included the direct reservation action.
- Included the demonstration enquiry form.
- Documented the main responsive differences.

Design rationale:
The wireframes demonstrate the proposed layout
and information hierarchy before considering
visual branding and detailed styling.

They support the Assessment 1 recommendations
to improve mobile readability, simplify menu
navigation and reduce unnecessary steps in
the reservation journey.

Evidence:

- Wireframes/Mobile - RAFI North Sydney.png
- Wireframes/Desktop - RAFI North Sydney.png

Figma design:
(https://www.figma.com/design/pzGVRCAuj9jtx5QNlpZJqz/UED100---RAFI-North-Sydney-UX-Prototype?node-id=1-3&t=nFp5nup7Unacz07b-1)

Status:
Completed — mobile and desktop wireframes exported

---

### Entry 011 - Lighthouse Mobile Audit

Date: 15 November 2026

Tool:

- Google Chrome Lighthouse
- VS Code Live Server

Test environment:

- Mobile Lighthouse simulation.
- Prototype served over local HTTP.
- Performance, Accessibility, Best Practices
  and SEO categories enabled.

Initial audit:

- Performance: 70
- Accessibility: 100
- Best Practices: 96
- SEO: 90

Observation:
Lighthouse warned that Chrome extensions
negatively affected page-load performance.

Clean audit:

- Performance: 100
- Accessibility: 100
- Best Practices: 100
- SEO: 90

Testing decision:
Repeated the audit in Chrome Incognito to
reduce interference from browser extensions.

Assessment 1 comparison:
The original RAFI website recorded mobile
Performance 57 and Accessibility 77.

The prototype achieved 100 for both in the
clean Lighthouse audit. Results are not
directly equivalent because the prototype
contains less content and runs locally.

Limitations:
Automated accessibility scoring does not
replace manual keyboard or screen-reader tests.
Lighthouse scores may vary between test runs.

Evidence:

- Lighthouse_Mobile_Initial.png
- Lighthouse_Mobile_Incognito.png

Status:
Mobile Lighthouse audit completed.

---

### Entry 012 - Multimedia Integration

Date: 15 November 2026

Files modified:

- index.html
- style.css
- Assets/RAFI-Seafood-Platter-500x333.jpg

Changes:

- Added a RAFI food photograph to the menu.
- Used semantic figure and figcaption elements.
- Added descriptive alternative text.
- Applied responsive image styling.
- Preserved the image's aspect ratio.
- Added loading and decoding attributes.

Design rationale:
Restaurant photography adds visual context
and strengthens the connection between the
prototype and RAFI's dining experience.

The image is displayed separately from the
illustrative menu items to avoid presenting
sample dishes as genuine menu offerings.

Performance considerations:
The image uses a relatively small source file
and responsive dimensions to limit unnecessary
page weight.

Testing:

- Mobile layout verification pending.
- Desktop layout verification pending.
- Updated Lighthouse audit pending.

Status:
Implemented - awaiting verification.

Performance testing:

- Re-ran mobile Lighthouse after adding the image.
- Performance: 87
- Accessibility: 100
- Best Practices: 100
- SEO: 91

Observation:
Performance decreased compared with the
previous image-free prototype.

Investigation:
The photograph appears within the initial
mobile viewport. Its loading priority was
reviewed as a potential contributor to LCP.

Further action:

- Test eager loading and high fetch priority.
- Record the subsequent Lighthouse results.
- Preserve both reports for Assessment 3.

Testing:

- Confirmed restaurant photograph displays in
  the mobile prototype.
- Ran mobile Lighthouse after image integration.
- Initial Performance score: 87.
- Accessibility: 100.
- Best Practices: 100.
- SEO: 91.
- Identified image loading priority as a
  possible contributor to reduced performance.
- Changed image loading from lazy to eager.
- Added fetchpriority="high".
- Repeated the mobile Lighthouse audit.
- Final Performance score: 100.
- Final Accessibility score: 100.
- Final Best Practices score: 100.
- Final SEO score: 91.

Evaluation:
The initial image integration achieved a mobile
Lighthouse Performance score of 87.

Changing the above-the-fold image from lazy to
eager loading and adding high fetch priority
corresponded with an improved score of 100.

Final mobile Lighthouse results:

- Performance: 100
- Accessibility: 100
- Best Practices: 100
- SEO: 91

Limitations:
Lighthouse results can vary between runs.
The observed improvement does not establish
that loading priority was the sole cause.

Status:
Completed and verified through mobile testing.

---

## Design Decision Register

### DD-001: Use Custom CSS

Decision:
Develop responsive layouts using custom CSS
rather than the Bootstrap framework.

Reason:
The prototype has a relatively limited scope.
Custom CSS avoids unnecessary framework
dependencies and provides greater control.

Alternative considered:
Bootstrap 5 responsive components.

Trade-off:
Custom CSS requires more manual development
and cross-browser testing.

Validation planned:
Lighthouse performance and responsive testing.

---

## Outstanding Tasks

### Completed

- [x] Establish semantic HTML structure.
- [x] Implement RAFI-inspired CSS styling.
- [x] Create structured restaurant menu.
- [x] Implement interactive menu categories.
- [x] Remove duplicate menu markup.
- [x] Implement direct North Sydney booking link.
- [x] Implement responsive mobile navigation.
- [x] Implement demonstration enquiry form.
- [x] Apply final HTML and CSS corrections.
- [x] Re-test form after validation improvements.
- [x] Complete keyboard accessibility checks.
- [x] Test navigation with JavaScript disabled.
- [x] Test mobile, tablet and desktop layouts.
- [x] Complete wireframe documentation.
- [x] Establish Git repository.
- [x] Run Lighthouse accessibility and performance audits.
- [x] Prepare 200-word technical rationale.

### Remaining

- [ ] Package final submission ZIP.

---

## Assessment 3 Preparation

Preserve:

- Original prototype screenshots.
- Records of design decisions.
- Bugs and fixes.
- Test results and feedback.
- Before-and-after comparisons.
- Lighthouse audit results.

---

# Assessment 3 – Testing, Validation and Prototype Refinement

## Entry 3.01 – Project Setup and Version Control

**Date:** 30 November 2026

**Objective:**  
Establish a separate development environment for Assessment 3 while preserving the original Assessment 2 prototype as a baseline for comparative evaluation.

**Actions completed:**
- Duplicated the Assessment 2 project into a separate ASS3 workspace.
- Retained the original source code, multimedia assets, wireframes, testing evidence and Git history.
- Established a structured directory for Assessment 3 testing and evaluation evidence.
- Verified the existing Git repository and remote configuration.
- Created a dedicated `assessment-3` branch from baseline commit `15d5789`.
- Configured Git exclusions to protect confidential participant testing evidence.

**Rationale:**  
Maintaining a separate working environment preserves the original prototype and supports reliable before-and-after comparisons. Incremental version control will provide a transparent record of development decisions and respond to Assessment 2 feedback regarding the frequency and documentation of Git commits.

**Outcome:**  
The Assessment 3 development environment has been established without modifying the original prototype.

**Next step:**  
Review and formally document Assessment 2 feedback and establish a structured improvement plan.

---

## Entry 3.02 – Assessment 2 Feedback Review and Improvement Planning

**Date:** 1 December 2026

**Objective:**  
Establish a structured improvement plan based on the feedback received for Assessment 2.

**Actions completed:**
- Reviewed lecturer feedback across all four Assessment 2 marking criteria.
- Identified eight areas for improvement, designated F01–F08.
- Created a Feedback Response Matrix documenting proposed improvements and their justification.
- Established a reference system to link feedback, usability findings, recommendations, implementation and validation evidence.

**Evidence:**  
`Assessment_3_Evidence/01_Baseline/Assessment_2_Feedback_Response.md`

**Rationale:**  
A structured feedback response plan ensures that prototype refinements address identified shortcomings rather than relying solely on subjective design preferences. Establishing traceable references supports transparent evaluation and evidence-based decision-making.

**Outcome:**  
A preliminary improvement plan has been established. No changes to the original prototype have been made.

**Next step:**  
Develop a structured usability testing plan, participant consent documentation, test scenarios and questionnaires.

---

## Entry 3.03 – Usability Testing Methodology and Documentation

**Date:** 1 December 2026

**Objective:**  
Establish a structured and repeatable usability testing methodology to evaluate the original and revised RAFI North Sydney prototypes.

**Actions completed:**
- Developed a structured usability test plan.
- Defined three representative participant tasks with measurable success criteria.
- Prepared participant information and consent documentation.
- Developed a standardised moderator observation sheet.
- Prepared a System Usability Scale (SUS) questionnaire and qualitative feedback questions.
- Established an Excel-based results workbook to calculate and compare usability metrics.
- Defined participant confidentiality and evidence storage procedures.

**Evidence:**
- `Assessment_3_Evidence/01_Baseline/Usability_Test_Plan.md`
- `Assessment_3_Evidence/02_Participant_Testing/`

**Rationale:**  
A consistent testing methodology supports meaningful comparison between prototype versions. Combining quantitative usability metrics with qualitative observations allows design decisions to be justified using evidence rather than subjective preference.

**Outcome:**  
Usability testing documentation has been prepared. Participant recruitment and baseline testing remain pending.

**Next step:**  
Conduct baseline technical audits covering accessibility, responsiveness, performance and security.

---

## Entry 3.04 – Baseline Technical Evaluation

**Date:** 1–2 December 2026

**Objective:**  
Establish a comprehensive technical baseline for the original Assessment 2 prototype before implementing further design and functional improvements.

**Actions completed:**
- Established a local development environment using VS Code Live Server.
- Conducted mobile and desktop Lighthouse audits.
- Evaluated responsive behaviour at three standardised viewport dimensions.
- Conducted manual keyboard accessibility testing.
- Evaluated assistive technology compatibility using Windows Narrator.
- Conducted cross-browser testing using Chrome, Edge and Firefox.
- Inspected runtime console messages and network resource requests.
- Conducted positive, negative and edge-case form validation tests.
- Evaluated XSS handling through controlled input testing and source code inspection.
- Verified the external HTTPS reservation destination.
- Documented findings, limitations and supporting evidence in the Technical Audit Register.

**Key findings:**
- Lighthouse achieved scores of 100 across all four categories on both mobile and desktop.
- 90 of 91 recorded manual technical checks passed.
- One input validation weakness was identified: acceptance of email addresses without a domain suffix.
- No script execution or enquiry data transmission was observed during the selected local testing scenarios.
- External console errors and warnings were identified on the SevenRooms reservation platform.

**Evidence:**  
`Assessment_3_Evidence/03_Technical_Audits/`

**Rationale:**  
Establishing a technical baseline allows subsequent improvements to be evaluated against measurable results. Combining automated audits, manual testing and source code inspection provides a more comprehensive evaluation than reliance on automated testing alone.

**Outcome:**  
Baseline technical evaluation has been completed. The original prototype remains unchanged, preserving its suitability for comparative usability testing.

**Next step:**  
Conduct baseline participant usability testing using the previously established testing methodology and documentation.

---

## Entry 3.05 – Baseline Participant Usability Evaluation

**Objective:**  
Evaluate the original prototype through structured participant testing and establish quantitative and qualitative evidence to inform subsequent design improvements.

**Actions completed:**
- Conducted moderated usability testing with ten participants.
- Evaluated three representative user tasks across thirty task attempts.
- Recorded task completion rates, completion times, errors and moderator assistance.
- Collected System Usability Scale responses.
- Analysed qualitative participant feedback.
- Identified potential limitations associated with the simplicity of the original prototype.
- Documented aggregated findings in the Baseline Usability Evaluation.

**Key findings:**
- Overall task completion rate of 100%.
- Independent task completion rate of 96.7%.
- Mean SUS score of 90.5.
- All participants identified insufficient menu content and limited restaurant appeal.
- Almost all participants commented on the basic nature of the interface.
- One participant expressed a preference for telephone-based reservations.
- A potential ceiling effect was identified in the baseline usability measurements.

**Evidence:**  
`Assessment_3_Evidence/01_Baseline/Baseline_Usability_Evaluation.md`

**Rationale:**  
Combining quantitative task performance with qualitative participant feedback provides a more comprehensive understanding of the user experience. The findings demonstrate that functional usability and commercial engagement are distinct considerations in restaurant website design.

**Outcome:**  
Baseline participant testing has been completed. The results support further development of visual presentation, menu content, restaurant storytelling and alternative reservation pathways while preserving the existing usability strengths.

**Next step:**  
Consolidate lecturer feedback, technical findings and participant feedback into a prioritised findings and recommendation matrix.

---

## Entry 3.06 – Findings and Recommendation Matrix

**Date:** 2 December 2026

**Objective:**  
Translate lecturer feedback, technical evaluation findings and participant usability results into a prioritised development specification.

**Actions completed:**
- Consolidated findings from the three evaluation sources.
- Established twelve traceable development recommendations.
- Defined implementation priorities and validation methods.
- Established measurable comparative evaluation targets.
- Defined the proposed development sequence and scope.
- Established guiding principles addressing both functional usability and experiential quality.

**Evidence:**  
`Assessment_3_Evidence/04_Design_Improvements/Findings_and_Recommendation_Matrix.md`

**Rationale:**  
The baseline evaluation demonstrated that strong technical performance and successful task completion do not necessarily establish the commercial effectiveness of a restaurant website. The revised development strategy therefore prioritises visual engagement, content adequacy and perceived professionalism while preserving existing usability strengths.

**Outcome:**  
An evidence-based development specification has been established to guide prototype refinement.

**Next step:**  
Commence visual identity, multimedia and restaurant experience improvements.

---

## Entry 3.07.4 – Brand Identity and Responsive Header

**Date:** 3 December 2026

**Recommendations addressed:** R03, R10

**Objective:**  
Establish a cohesive visual identity and improve the presentation and accessibility of the primary website navigation.

**Actions completed:**
- Introduced CSS custom properties for colours, typography and spacing.
- Implemented authentic RAFI branding.
- Introduced serif headings and refined body typography.
- Redesigned the desktop navigation layout.
- Implemented a responsive mobile header.
- Introduced a prominent reservation button on desktop and mobile.
- Preserved existing navigation functionality and keyboard accessibility.
- Conducted eleven interim regression checks.

**Testing results:**  
All eleven interim regression checks passed.

**Further refinement opportunities:**
- Remove the white background from the supplied logo asset.
- Introduce subtle navigation and accordion transitions.
- Ensure animations respect reduced-motion preferences.
- Expand the desktop content layout during subsequent development.

**Evidence:**
- 3.07.4_Header_Desktop.png
- 3.07.4_Header_Mobile.png

**Outcome:**  
The revised header establishes a more professional visual identity while preserving existing functional usability.

**Next step:**  
Develop an immersive photographic hero section to communicate the restaurant experience and encourage further engagement.

---

## Entry 3.07.5 – Immersive Photographic Hero Section

**Date:** 3 December 2026

**Recommendations addressed:** R01, R03, R04

**Objective:**  
Improve the initial user experience through immersive photography, refined typography and purposeful calls to action that communicate the restaurant's dining experience.

**Actions completed:**
- Introduced a full-width photographic hero section.
- Implemented responsive image selection using the HTML picture element.
- Prioritised hero image loading using fetchpriority.
- Introduced fluid typography using CSS clamp().
- Implemented responsive photographic cropping using object-fit.
- Introduced gradient overlays to support text readability.
- Added prominent reservation and menu navigation actions.
- Updated the browser page title.
- Preserved the existing menu, reservation and enquiry components.

**Technical results:**

| Metric | Desktop | Mobile |
|---|---|---|
| Hero image transfer size | 260 kB | 75.4 kB |
| Total page transfer | 375 kB | 190 kB |
| Network requests | 7 | 7 |
| Hero image HTTP status | 200 | 200 |

Responsive image selection achieved a 71% reduction in hero image transfer size for the mobile viewport.

**Design rationale:**  
Baseline participant feedback identified insufficient visual engagement and limited communication of the restaurant experience. The selected hero photograph depicts shared dining and social interaction, supporting the commercial objective of encouraging prospective customers to consider visiting RAFI.

**Development observations:**  
An initial layout issue occurred because the updated stylesheet had not been saved. Saving the stylesheet resolved the issue without requiring additional CSS changes.

**Limitations:**  
Network measurements were collected in a local development environment without throttling. Further performance and accessibility evaluation will be conducted following completion of the redesign.

**Evidence:**
- 3.07.5_Hero_Desktop.png
- 3.07.5_Hero_Mobile.png

**Outcome:**  
The prototype now provides a substantially richer initial visual experience while demonstrating efficient responsive image delivery.

**Next step:**  
Develop the restaurant introduction and experience sections.

---

## Entry 3.07.6 – Restaurant Introduction and Editorial Composition

**Date:** 3 December 2026

**Recommendations addressed:** R01, R03, R04

**Objective:**  
Improve the communication of the restaurant's identity, atmosphere and dining experience through an editorial combination of authentic photography and engaging written content.

**Actions completed:**
- Introduced a dedicated restaurant introduction section.
- Implemented an asymmetrical two-column desktop layout using CSS Grid.
- Developed a responsive single-column mobile layout.
- Incorporated authentic photography of the RAFI Arbour.
- Implemented lazy loading and explicit image dimensions.
- Refined introductory copy to communicate the social dining experience.
- Introduced contrasting italic typography to strengthen visual hierarchy.
- Added an About navigation destination.
- Introduced an editorial menu link with subtle interaction animation and reduced-motion support.

**Technical results:**

| Metric | Desktop | Mobile |
|---|---|---|
| Total page transfer | 560 kB | 376 kB |
| Network requests | 8 | 8 |
| Arbour image transfer | 180 kB | 180 kB |
| Successful image requests | 4/4 | 4/4 |

**Design rationale:**  
Baseline participants unanimously identified insufficient content to make the restaurant enticing. The introduction section addresses this finding by communicating the venue's atmosphere and personality rather than focusing exclusively on transactional functionality.

The combination of authentic photography, editorial typography and restaurant storytelling is intended to improve visual engagement, perceived professionalism and interest in visiting the venue.

**Further refinement opportunities:**
- Consider a smaller mobile variant of the Arbour photograph.
- Monitor overall page length and navigation efficiency as additional sections are introduced.

**Evidence:**
- 3.07.6_Introduction_Desktop.png
- 3.07.6_Introduction_Mobile.png

**Outcome:**  
The prototype now incorporates a responsive editorial introduction that communicates the restaurant experience and provides a natural transition between the hero section and subsequent content.

**Next step:**  
Develop a responsive photographic gallery showcasing the restaurant's food, beverages and dining environments.

---

## Entry 3.07.7 – Responsive Interactive Photography Gallery

**Date:** 3 December 2026

**Recommendations addressed:** R01, R03, R04, R10

**Objective:**  
Communicate the diversity and atmosphere of the restaurant through an engaging, responsive and accessible photographic gallery.

**Actions completed:**
- Introduced a dedicated photography gallery section.
- Developed an asymmetrical desktop composition using CSS Grid.
- Implemented a responsive two-column mobile layout.
- Incorporated five optimised, locally hosted RAFI photographs.
- Introduced a contrasting deep olive background.
- Implemented photographic enlargement using the native HTML dialog element.
- Added keyboard interaction and focus restoration.
- Implemented multiple dialog dismissal methods.
- Introduced subtle hover transitions and reduced-motion support.
- Preserved progressive enhancement through standard image links.
- Used safe DOM properties for dynamic image and caption updates.
- Added a Gallery navigation destination.

**Testing results:**  
All seventeen interim regression checks passed, including visual presentation, gallery interaction, keyboard accessibility, reduced-motion behaviour and preservation of existing functionality.

**Technical results:**

| Metric | Desktop | Mobile |
|---|---|---|
| Total transferred | 1,185 kB | 1,001 kB |
| Network requests | 13 | 13 |
| Successful image requests | 9/9 | 9/9 |
| Gallery image transfer | 612.9 kB | 612.9 kB |

Opening the photographic enlargement dialog produced no additional recorded network requests or transferred data in the captured desktop comparison.

**Design rationale:**  
Baseline participant feedback identified limited visual engagement, insufficient representation of the restaurant atmosphere and a lack of meaningful content beyond the predefined usability tasks.

The gallery addresses these findings through authentic photography, editorial composition and user-controlled interaction. The implementation provides additional opportunities for exploration while preserving accessible navigation and user control.

**Security considerations:**  
Dynamic captions are populated using textContent rather than HTML interpretation. Enlarged photographs use existing locally hosted image assets.

**Limitations:**  
Network measurements were collected in a local development environment and represent cumulative transfers recorded during gallery inspection. Production performance and initial loading behaviour require further evaluation.

**Further refinement opportunities:**
- Evaluate responsive image variants for larger gallery photographs.
- Assess overall page length and navigation efficiency.
- Consider additional gallery refinements following participant retesting.

**Evidence:**
- 3.07.7_Gallery_Desktop.png
- 3.07.7_Gallery_Mobile.png
- 3.07.7_Gallery_Dialog.png

**Outcome:**  
The prototype now incorporates a responsive, interactive photographic gallery that substantially enriches the restaurant experience while maintaining the functionality demonstrated in interim regression testing.

**Next step:**  
Conduct interim technical audits of the completed visual and multimedia improvements.

---

## Entry 3.07.8–3.07.9 – Interim Technical Evaluation and Performance Optimisation

**Date:** 3 December 2026

**Objective:**  
Evaluate the technical impact of the visual and multimedia redesign and address identified performance regressions without compromising experiential quality.

**Actions completed:**
- Conducted interim mobile and desktop Lighthouse audits.
- Identified a mobile performance regression from the original baseline.
- Investigated detailed Lighthouse JSON diagnostics.
- Identified layout instability and inefficient image loading priorities.
- Corrected the original menu photograph's loading configuration and CSS aspect ratio.
- Conducted further performance audits.
- Identified substantial variability between individual Lighthouse measurements.
- Refined the evaluation methodology to incorporate five consecutive audits and median-based reporting.
- Analysed five exported mobile Lighthouse JSON reports.

**Results:**

| Evaluation milestone | Mobile performance | Desktop performance |
|---|---:|---:|
| Assessment 2 baseline | 100 | 100 |
| Initial visual redesign | 72 | 98 |
| Initial optimisation | 87 | 98 |
| Repeated optimised evaluation | 96 (median) | Not repeated |

All five formal repeated mobile audits achieved performance scores of at least 96, with accessibility, best practices and SEO consistently achieving 100.

Cumulative Layout Shift was zero across all five formal audits.

**Critical reflection:**  
Initial evaluation relied excessively on individual Lighthouse measurements. Subsequent testing demonstrated that substantial variation could occur without intervening source code changes. This prompted a refinement of the technical evaluation methodology to improve measurement reliability and reduce the influence of individual anomalous results.

The redesign also demonstrated the importance of balancing technical efficiency with experiential quality rather than pursuing perfect automated performance scores at the expense of meaningful content.

**Outstanding refinements:**
- Further Largest Contentful Paint optimisation.
- Responsive Arbour image variants.
- Responsive gallery thumbnail delivery.
- Transparent logo asset.
- Navigation and accordion transitions.
- CSS consolidation.
- Final performance consistency evaluation.

**Outcome:**  
The visual and multimedia redesign has achieved its interim overall performance target while retaining the richer photographic and interactive experience.

**Next step:**  
3.08 – Menu and Navigation Improvements.

---

## Entry 3.08 – Menu, Navigation and Contact Improvements

**Date:** 3 December 2026

**Objective:**  
Address identified shortcomings in menu content, dietary information, navigation efficiency and customer contact options.

**Actions completed:**
- Replaced the four illustrative menu items with 33 authentic RAFI food dishes.
- Incorporated nine cocktails and 36 wine selections.
- Preserved authentic pricing, dietary classifications and seafood provenance information.
- Retained the restaurant's allergen disclaimer.
- Implemented interactive dietary filtering.
- Distinguished between existing dietary suitability and alternative preparations.
- Introduced accessible dietary filter result announcements.
- Added subtle accordion and mobile navigation opening animations.
- Implemented persistent header navigation.
- Revised navigation order to reflect the page structure.
- Restyled the reservation and contact sections.
- Retained the external SevenRooms booking destination.
- Introduced a clickable telephone contact option.
- Preserved the demonstration-only enquiry form.

**Design rationale:**  
All baseline participants identified insufficient menu content. The expanded menu addresses this finding while dietary filtering provides meaningful additional functionality. Persistent navigation supports efficient access to key sections as the website has increased in length.

The telephone contact option directly responds to participant 09's stated preference for speaking with restaurant staff rather than booking online.

**Scope management:**  
Development was deliberately limited to content and functionality relevant to the assessment requirements and identified usability findings. A complete commercial website reconstruction, additional menu sourcing, backend integration and unnecessary architectural complexity were excluded.

**Testing:**  
Interim regression testing was conducted throughout implementation. Final accessibility, performance, cross-browser and participant validation will follow completion of the remaining refinements.

**Outcome:**  
The prototype now provides a substantially more authentic and informative restaurant experience while retaining its original core functionality.

**Next step:**  
3.09 – Accessibility, Security and Final Refinements.

---

## Entry 3.09 – Accessibility, Security and Final Refinements

**Date:** 3 December 2026

**Objective:**  
Resolve remaining identified defects and verify accessibility, security and privacy behaviours before concluding prototype development.

**Actions completed:**
- Corrected the email validation defect identified during baseline testing.
- Introduced a clearer email validation error message.
- Removed the visible white logo background through CSS blending.
- Verified keyboard navigation.
- Conducted screen-reader compatibility checks.
- Verified reduced-motion behaviour.
- Conducted eleven security and privacy regression checks.
- Confirmed continued functionality of the demonstration enquiry form.
- Verified the external HTTPS reservation destination.

**Testing results:**  
All eleven security and privacy regression checks passed. No outstanding accessibility issues were reported.

**Evidence:**
- 3.09.1_Email_Validation_Correction.png
- Technical_Audit_Register.md

**Scope management:**  
Further cosmetic enhancements and additional functionality were deliberately excluded to maintain alignment with the assessment requirements and available development time.

**Outstanding limitations:**
- Production backend processing is outside the prototype scope.
- Comprehensive accessibility certification and penetration testing have not been undertaken.
- Additional image optimisation remains a potential future enhancement, subject to final performance results.

**Outcome:**  
All planned prototype features and identified development corrections have been implemented.

**Feature freeze:**  
No additional functionality or cosmetic enhancements will be introduced unless subsequent validation identifies a significant defect requiring correction.

**Next step:**  
3.10 – Cross-Browser Validation.

---

## Entry 3.10 – Final Cross-Browser Validation

**Date:** 3 December 2026

**Objective:**  
Validate the feature-complete prototype across different browser engines.

**Actions completed:**
- Conducted desktop and mobile viewport testing in Microsoft Edge and Mozilla Firefox.
- Completed twelve regression checks per browser.
- Confirmed browser versions remained consistent with baseline testing.
- Captured four representative screenshots.
- Updated the Technical Audit Register.

**Results:**  
All 24 regression checks passed. No compatibility defects were identified within the tested environments.

**Limitations:**  
Safari and physical mobile device compatibility remain outside the scope of this evaluation.

**Outcome:**  
The prototype demonstrated consistent presentation and functionality across the tested browsers. No source code modifications were required.

**Next step:**  
3.11 – Participant Retesting.

---

## Entry 3.11 – Participant Retesting and Comparative Evaluation

**Objective:**  
Evaluate whether the revised prototype addressed the usability and experiential shortcomings identified during baseline testing.

**Methodology:**  
Ten original participants evaluated the feature-complete prototype using three task scenarios, the System Usability Scale and the original five supplementary experience statements.

Sixty task attempts and twenty questionnaire sets were available across the baseline and revised testing rounds.

**Results:**

| Metric | Baseline | Revised |
|---|---:|---:|
| Independent completion | 96.67% | 100% |
| Overall completion | 100% | 100% |
| Mean task completion time | 17.53 s | 15.20 s |
| Total errors | 1 | 0 |
| Mean SUS | 90.50 | 97.75 |
| Mean experience score | 21.50 | 98.00 |

**Key findings:**
- All participants improved their SUS and supplementary experience scores.
- Mean task completion time decreased by 13.3%.
- Reservation task completion time decreased by 56.6%.
- The supplementary experience score increased by 76.5 points.
- All participants strongly agreed that the revised website encouraged them to consider dining at RAFI.
- No participant required assistance during revised task testing.

**Qualitative retesting findings:**

All ten participants remarked on the substantial improvement in the prototype's visual presentation. Participants reported that the revised interface was easier to navigate despite containing considerably more content.

One participant commented that the revised prototype more closely resembled a modern website, while another initially believed they were viewing the restaurant's actual website.

Participant P09 acknowledged that the revised interface was significantly more visually appealing, describing it as “prettier”, but maintained a preference to “pick up the phone to speak to a real human” when arranging a reservation.

This feedback reinforced the importance of accommodating different user preferences rather than assuming that improved digital usability will necessarily change established customer behaviours. The introduction of a clickable telephone number provided an alternative contact pathway consistent with this participant's stated needs.

The qualitative findings supported the improvements recorded through the System Usability Scale, supplementary experience questionnaire and task completion measurements.

**Limitations:**  
The small participant sample, potential familiarity effects, revised menu task wording and ceiling effects associated with high questionnaire scores limit generalisability. The supplementary experience questionnaire measures subjective perceptions and stated intentions rather than actual commercial conversion.

**Outcome:**  
The revised prototype demonstrated improved functional usability and substantially improved experiential outcomes. No further feature development was considered necessary based on the recorded quantitative results.

**Evidence:**  
04_Usability_Results.xlsx and associated participant testing records retained within the private participant testing evidence directory.

---

## Entry 3.12 – Final Technical Evaluation

**Date:** 3 December 2026

**Objective:**  
Evaluate the technical performance of the feature-frozen prototype and identify remaining limitations.

**Actions completed:**
- Conducted five consecutive desktop Lighthouse audits.
- Conducted five consecutive mobile Lighthouse audits.
- Retained all ten audit reports without selective exclusion.
- Calculated median performance scores and supporting metrics.
- Compared results with baseline and interim evaluations.
- Investigated mobile performance variability and layout instability.
- Updated the Technical Audit Register.

**Results:**

| Category | Baseline | Final Desktop | Final Mobile |
|---|---:|---:|---:|
| Performance | 100 | 98 | 80 |
| Accessibility | 100 | 100 | 100 |
| Best Practices | 100 | 100 | 100 |
| SEO | 100 | 100 | 100 |

**Key findings:**  
Desktop performance remained consistently high. Mobile performance demonstrated greater variability and an outstanding layout stability issue. Environmental benchmark measurements suggested that available computing resources contributed to variability between individual audits.

Despite the reduction in automated performance scores, participant retesting demonstrated improved task efficiency, perceived usability and substantially improved experiential outcomes.

**Design decision:**  
Further performance optimisation was deferred in accordance with the feature freeze. Remaining mobile performance limitations were documented as recommendations for future development.

**Outcome:**  
The prototype demonstrated improved user experience while maintaining strong technical performance overall. All planned technical evaluation activities were completed.

**Next step:**  
3.13 – Written Report and Evidence Appendix.