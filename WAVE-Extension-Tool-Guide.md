**Guide: How to Use the WAVE Web Accessibility Evaluation Tool**

**Introduction**

The **WAVE Web Accessibility Evaluation Tool** is a browser extension that helps evaluate webpages for accessibility issues. It identifies errors, alerts, and accessibility features directly on a webpage so developers and designers can improve usability for people with disabilities.

WAVE visually highlights accessibility issues and provides explanations to help users understand and fix them.

**1\. Installing the WAVE Extension**

The WAVE extension is available for the following browsers:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge

**Steps to Install**

- Open your web browser.
- Go to the browser's extension store.
- Search for **"WAVE Evaluation Tool."**
- Click **Add Extension** or **Install**.
- Once installed, a WAVE icon will appear in your browser toolbar.

**2\. Opening WAVE on a Webpage**

To analyze a webpage using WAVE:

- Navigate to the webpage you want to evaluate.
- Click the **WAVE icon** in your browser toolbar.

The page will reload with WAVE's accessibility overlay, showing icons that represent accessibility issues and features.

**3\. Understanding WAVE Icons**

WAVE uses different icons and colors to represent various accessibility results.

**Errors (Red Icons)**

Errors indicate definite accessibility problems that should be fixed.

Examples include:

- Missing alternative text for images
- Form inputs without labels
- Empty links or buttons

These issues should be prioritized for fixing.

**Alerts (Yellow Icons)**

Alerts represent potential issues that require human review.

Examples include:

- Suspicious or unclear alt text
- Redundant links
- Long alternative text

Alerts are not always errors but should be examined carefully.

**Features (Green Icons)**

Feature icons highlight accessibility elements that are implemented correctly.

Examples include:

- Properly labeled form fields
- ARIA landmarks
- Accessible navigation elements

These icons help identify positive accessibility practices.

**Structural Elements (Blue Icons)**

Structural icons show the layout and organization of the webpage.

Examples include:

- Headings (H1 through H6)
- Lists
- Navigation regions

This helps users verify that the page structure is logical and well organized.

**ARIA Indicators (Purple Icons)**

These icons show the use of ARIA attributes that help assistive technologies interpret webpage content.

Examples include:

- ARIA roles
- ARIA labels
- ARIA landmarks

**4\. Using the WAVE Sidebar Panel**

When WAVE runs on a page, a sidebar appears that organizes accessibility information into tabs.

**Summary**

The Summary tab shows the total number of:

- Errors
- Alerts
- Structural elements
- ARIA attributes

This provides a quick overview of the page's accessibility status.

**Details**

The Details tab lists each detected issue along with an explanation.

When you click on an issue:

- The corresponding element on the page is highlighted.
- WAVE provides a description of the problem.
- Suggested fixes or guidance may also be provided.

**Structure**

The Structure tab displays the heading hierarchy of the webpage.

Example structure:

H1 Page Title  
H2 Section  
H3 Subsection

This helps verify that headings are used in a logical order.

**Contrast**

The Contrast tab identifies potential color contrast problems between text and background colors.

Low contrast can make text difficult to read, particularly for users with visual impairments.

**5\. Inspecting an Accessibility Issue**

To investigate an issue found by WAVE:

- Click the icon displayed on the webpage.
- The sidebar will show:
  - A description of the issue
  - Why the issue affects accessibility
  - Possible solutions or recommendations

Example:

Error: Missing Alternative Text  
Fix: Add an alt attribute that clearly describes the image.