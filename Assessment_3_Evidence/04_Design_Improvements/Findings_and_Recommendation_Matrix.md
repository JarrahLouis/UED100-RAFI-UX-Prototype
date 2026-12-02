# Findings and Recommendation Matrix

**Project:** RAFI North Sydney UX Prototype  
**Subject:** UED100 – User Experience Design  
**Date:** 2 December 2026

## 1. Purpose

This document consolidates findings from Assessment 2 lecturer feedback, baseline technical evaluation and participant usability testing into an evidence-based development specification.

The primary objective is to improve the experiential and commercial effectiveness of the restaurant website without compromising its existing technical reliability, accessibility or functional usability.

## 2. Consolidated Recommendation Matrix

| ID | Evidence | Identified limitation | Proposed improvement | Priority | Validation method |
|---|---|---|---|---|---|
| R01 | F01, EQ03, participant feedback | Limited photography and representation of restaurant atmosphere | Introduce an immersive hero image and optimised photography gallery | High | EQ03, Lighthouse, responsive testing |
| R02 | F02, EQ02, unanimous participant feedback | Insufficient menu variety and dining information | Expand representative menu content, categories, pricing and dietary indicators | High | EQ02, T01 |
| R03 | F03, EQ01, EQ04 | Basic visual presentation and typography | Establish a cohesive visual identity using refined typography, colour, spacing and composition | High | EQ01, EQ04, accessibility testing |
| R04 | F04, EQ05, participant feedback | Limited ability to generate interest in visiting the restaurant | Introduce restaurant storytelling, atmosphere and dining experience content | High | EQ05 |
| R05 | P09 | Online reservations do not accommodate all user preferences | Provide a prominent telephone reservation alternative | Medium | Functional testing and participant feedback |
| R06 | P03, T03 | Submission action overlooked by one participant | Improve visual hierarchy and clarity of the enquiry submission button | Medium | T03 completion and assistance rates |
| R07 | P09, T03 | Potential mobile form interaction difficulty | Review field sizing, spacing, readability and mobile interaction | Medium | Responsive testing and participant retesting |
| R08 | Technical finding T01 | Email validation permits addresses without a domain suffix | Implement additional email format validation and meaningful error feedback | Medium | FV11 and regression testing |
| R09 | F05 | Insufficient academic justification of design decisions | Support design decisions with relevant academic and professional sources | High | Final report review |
| R10 | F06, baseline technical evaluation | Accessibility and compatibility require continued verification following redesign | Preserve semantic HTML, keyboard navigation, screen-reader support and responsive behaviour | High | Comparative technical audits |
| R11 | F07 | Revised prototype requires participant validation | Repeat original usability tasks and supplementary experience questionnaire | High | Comparative participant results |
| R12 | F08 | Development process requires transparent documentation | Maintain incremental Git commits, development records and comparative evidence | High | Repository and documentation review |

## 3. Design Principles

### Create Desire

Communicate the personality, atmosphere, food and dining experience of RAFI through purposeful visual and written content.

### Inform Decisions

Provide sufficient information to support informed dining decisions, including representative menu items, dietary information and venue details.

### Facilitate Action

Maintain intuitive and accessible pathways for reservations and enquiries while accommodating differing user preferences.

### Preserve Technical Excellence

Maintain strong performance, accessibility, security and cross-browser compatibility throughout the development process.

## 4. Proposed Success Criteria

| Metric | Baseline | Revised target |
|---|---|---|
| Overall task completion | 100% | 100% |
| Independent task completion | 96.7% | At least 96.7% |
| Mean SUS score | 90.5 | At least 85 |
| Supplementary experience score | 21.5 | At least 75 |
| Lighthouse performance | 100 | At least 90 |
| Lighthouse accessibility | 100 | Maintain 100 where achievable |
| Email domain validation | Fail | Pass |
| Observed XSS execution | None | None |
| Responsive design checks | All passed | All passed |
| Cross-browser compatibility checks | All passed | All passed |

These targets are project-specific evaluation objectives rather than universal industry benchmarks.

## 5. Implementation Sequence

### Phase 1 – Visual and Multimedia Improvements

Address R01, R03 and R04 through improvements to the visual identity, landing section, photography and restaurant storytelling.

### Phase 2 – Menu and Navigation Improvements

Address R02 and R05 through expanded menu content, improved information architecture and alternative reservation pathways.

### Phase 3 – Interaction, Accessibility and Security Improvements

Address R06, R07, R08 and R10 through form refinement, validation improvements and accessibility preservation.

### Phase 4 – Validation and Documentation

Address R09, R11 and R12 through academic research, comparative participant testing, technical regression testing and development documentation.

## 6. Scope and Constraints

The revised prototype will remain focused on RAFI North Sydney.

The project will retain its existing front-end architecture using HTML, CSS and JavaScript. A production database, payment processing system and functional enquiry backend are outside the proposed development scope.

External reservations will continue to be handled through the existing third-party reservation platform.

Restaurant content, pricing, contact details and imagery should be verified before inclusion. Illustrative content must be identified where appropriate.

Additional functionality should be introduced only where it supports identified user needs or business objectives.

## 7. Evaluation Limitations

The participant sample is limited and does not represent the entire potential customer population.

The supplementary experience questionnaire is a custom project-specific measure and has not undergone formal psychometric validation.

Reservation conversion and actual customer purchasing behaviour are outside the scope of this evaluation.

Potential commercial benefits will therefore be discussed as evidence-informed implications rather than demonstrated financial outcomes.

## 8. Outcome

The recommendation matrix establishes a traceable relationship between evaluation evidence, proposed design changes and subsequent validation activities.