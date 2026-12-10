# AI Website Copy Generator – Writer's Café

## Project Overview

This project explores how AI-powered prompt engineering can be used to generate structured, customer-focused website copy for local businesses.

Writer's Café, Egmore, Chennai, is used as the real-world business case study.

The project focuses on creating reusable AI prompts that generate professional, friendly and conversion-focused website content.

**Project:** AI Website Copy Generator  
**Case Study:** Writer's Café, Egmore, Chennai  
**Industry:** Café / Restaurant  
**AI Tool:** ChatGPT  
**Repository:** FUTURE_PE_01

---

## Business Selected

### Writer's Café – Egmore, Chennai

Writer's Café was selected as the case study to explore how AI can support website content creation for a local café and restaurant.

The project focuses on three main areas:

- Introducing the business through homepage content.
- Presenting its products and offerings.
- Encouraging visitors to explore the menu, visit the café or get in touch.

**Website:** https://writers.advantagefoods.in/

This is an independent portfolio case study and does not imply an official partnership or endorsement by Writer's Café.

---

## Project Objectives

- Develop reusable AI prompts for website copywriting.
- Generate structured website content for a business.
- Maintain a consistent brand voice.
- Improve AI-generated content through testing and refinement.
- Reduce unsupported information and inaccurate business claims.
- Create content that can be reviewed and adapted for website use.

---

## Prompts Developed

### Prompt 01 – Homepage Copy Generator

Generates structured homepage content to introduce the business and create a strong first impression.

**Key sections:**
- Main headline and subheadline.
- Business introduction.
- Products and services overview.
- Customer experience.
- Calls to action.
- Closing section.

### Prompt 02 – Services and Offerings Page Generator

Generates an organised offerings page that helps visitors understand what the business provides.

**Key sections:**
- Page headline and introduction.
- Offering categories.
- Customer-focused descriptions.
- Customer experience.
- Menu and visit calls to action.

### Prompt 03 – Website CTA Sections Generator

Generates focused calls to action that encourage visitors to take meaningful steps.

**Key sections:**
- Visit CTA.
- Menu / Offerings CTA.
- Contact CTA.
- Button labels and destinations.
- Conversion goals.

---

## Prompt Engineering Approach

Each reusable prompt follows a structured approach:

1. Business Context – Provides the business name, category and location.
2. Objective – Defines the purpose of the website section.
3. Content Structure – Specifies the required sections.
4. Brand Voice – Maintains a consistent writing style.
5. Conversion Focus – Encourages relevant customer actions.
6. Quality Control – Reduces fabricated or unrelated information.
7. Output Format – Organises the generated content for website use.

Additional quality control rules were introduced to improve factual accuracy, relevance, clarity and consistency.

---

## Testing and Evaluation

All three prompts were tested in two rounds using Writer's Café as the case study.

### Round 1 – Initial Testing

The first testing round generated the initial versions of the homepage, services and CTA content.

Issues identified included:

- Unrelated business names and external references.
- Unverified menu items and business details.
- Unsupported customer experience claims.
- Repetitive descriptions.
- Unverified links and contact information.

### Round 2 – Revised Prompt Testing

Additional quality control rules were added to all three prompts.

The revised prompts were executed again using the same business context.

**Improvements observed:**

- More relevant business-specific content.
- Better handling of unverified information.
- Reduced unsupported menu and business claims.
- Clearer CTA destinations and conversion goals.
- More consistent brand voice.

### Remaining Verification

Business details, menu availability, contact information and website destinations still require final confirmation before publication.

Individual testing reports are available in the `evaluation` folder.

**Testing status:** Two prompt testing rounds completed. Final business verification pending.

---

## Repository Structure

```text
FUTURE_PE_01/
│
├── prompts/
│   ├── 01-homepage-prompt.md
│   ├── 02-services-prompt.md
│   └── 03-cta-prompt.md
│
├── website-copy/
│   ├── homepage.md
│   ├── services.md
│   └── ctas.md
│
├── research/
│   └── verification-notes.md
│
├── evaluation/
│   ├── prompt-01-testing.md
│   ├── prompt-02-testing.md
│   └── prompt-03-testing.md
│
└── README.md
