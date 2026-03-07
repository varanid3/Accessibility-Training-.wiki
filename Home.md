******iOS Accessibility Testing Guide Using VoiceOver (WCAG A & AA)******

**iOS Accessibility Testing Guide Using VoiceOver**
WCAG 2.x Levels A and AA

**WCAG is organized into four principles:**

**1.	Perceivable**

**2.	Operable**

**3.	Understandable**

**4.	Robust**

Each principle includes success criteria. Below are all Level A and AA criteria with practical VoiceOver testing steps.
________________________________________
1. **PERCEIVABLE**
Users must be able to perceive the content.
________________________________________
****1.1 Text Alternatives****
**1.1.1 Non-Text Content (Level A)**
**Images, icons, and controls must have text alternatives.**

How to Test
1.	Turn on VoiceOver.
2.	Swipe right through all elements.
3.	Focus on images and icons.
Pass
VoiceOver reads:
•	“Profile picture”
•	“Search button”
•	“Cart icon, button”
Fail
VoiceOver reads:
•	“Image”
•	“Unlabeled button”
________________________________________
**1.2 Time-Based Media**
(Mostly applies to video/audio content in apps.)
________________________________________
**1.2.1 Audio-only and Video-only (Level A)**
Audio content must have a text alternative.

How to Test
1.	Play audio-only media.
2.	Look for transcript or description.
Pass
Transcript or description available.
________________________________________
**1.2.2 Captions for Pre-Recorded Video (Level A)**
Videos must include captions.

How to Test
1.	Play a video in the app.
2.	Enable captions if available.
Pass
Captions accurately match speech.
________________________________________
**1.2.3 Audio Description or Media Alternative (Level A)**
Visual information must be described.

How to Test
Watch video and confirm:
•	narration explains key visuals
OR
•	text description provided.
________________________________________
**1.2.4 Captions for Live Video (Level AA)**
Live streams must include captions.

How to Test
Open a live video stream.
Pass
Real-time captions appear.
________________________________________
**1.2.5 Audio Description (Level AA)**
Pre-recorded videos include audio descriptions.
________________________________________
1.3 Adaptable Content
________________________________________
**1.3.1 Info and Relationships (Level A)**
Structure must be programmatically defined.
Examples:
•	headings
•	lists
•	form labels

How to Test
Navigate with VoiceOver.
Pass
VoiceOver announces:
•	“Heading”
•	“List”
•	“Button”
•	“Text field”
Fail
Everything reads as plain text.
________________________________________
**1.3.2 Meaningful Sequence (Level A)**
Content order must make sense.

How to Test
Swipe right through the page.
Pass
Logical reading order.
Example:
Title → Description → Input → Button
________________________________________
**1.3.3 Sensory Characteristics (Level A)**
Instructions must not rely only on visual cues.
Fail Example
“Press the green button.”
Pass Example
“Press the submit button.”
________________________________________
**1.4 Distinguishable**
________________________________________
**1.4.1 Use of Color (Level A)**
Color cannot be the only way to convey meaning.

How to Test
Look for messages like:
•	errors
•	status indicators
Fail
Errors shown only in red.
Pass
Error icon + text.
________________________________________
**1.4.2 Audio Control (Level A)**
Audio longer than 3 seconds must have controls.

How to Test
Play audio in the app.
Confirm pause/stop controls.
________________________________________
1.4.3 Contrast (Minimum) (Level AA)
Text contrast must meet minimum ratios.
Required
•	Normal text: 4.5:1
•	Large text: 3:1

How to Test
Use a contrast checking tool or design specs.
________________________________________
1.4.4 Resize Text (Level AA)
Text must scale to 200%.

How to Test
1.	Go to Settings → Accessibility → Display & Text Size
2.	Enable Larger Text
3.	Reopen the app.
Pass
•	Text resizes
•	Layout remains usable
________________________________________
1.4.5 Images of Text (Level AA)
Text should not be embedded in images.

How to Test
Zoom in on text inside images.
Fail
Image-only text not readable by VoiceOver.
________________________________________
2. OPERABLE
Users must be able to interact with the interface.
________________________________________
2.1 Keyboard Accessibility
On mobile this maps to screen reader navigation.
________________________________________
2.1.1 Keyboard Accessible (Level A)
All functionality must be accessible.

How to Test
Use only VoiceOver gestures:
•	swipe
•	double tap
Complete key flows:
•	login
•	navigation
•	forms
Fail
Elements cannot be focused.
________________________________________
2.1.2 No Keyboard Trap (Level A)
Users must be able to leave any component.

How to Test
Enter modal dialogs or widgets.
Confirm you can swipe away or exit.
________________________________________
2.2 Enough Time
________________________________________
2.2.1 Timing Adjustable (Level A)
Users must be able to extend time limits.

How to Test
Login sessions or timed forms.
Confirm warning or extension option.
________________________________________
2.2.2 Pause, Stop, Hide (Level A)
Moving or auto-updating content must be controllable.

How to Test
Look for:
•	carousels
•	auto-scrolling banners
Confirm pause control.
________________________________________
2.3 Seizures and Physical Reactions
________________________________________
2.3.1 Three Flashes or Below Threshold (Level A)
Content must not flash excessively.

How to Test
Check animations or videos.
Ensure no rapid flashing.
________________________________________
2.4 Navigable
________________________________________
2.4.1 Bypass Blocks (Level A)
Users should skip repetitive content.
Mobile Test
Check for navigation shortcuts or headings.
________________________________________
2.4.2 Page Titled (Level A)
Screens must have clear titles.
How to Test

When screen loads:
VoiceOver should read the screen title.
Example:
“Checkout screen.”
________________________________________
2.4.3 Focus Order (Level A)
Focus order must follow visual layout.
Test
Swipe through the screen.
Confirm logical sequence.
________________________________________
2.4.4 Link Purpose (Level A)
Links must describe their purpose.
Pass
“View order details.”
Fail
“Click here.”
________________________________________
2.4.5 Multiple Ways (Level AA)
Content should be reachable in more than one way.
Examples:
•	search
•	navigation
•	categories
________________________________________
2.4.6 Headings and Labels (Level AA)
Headings and labels must describe content.
Test
Navigate sections.
Confirm headings make sense.
________________________________________
2.4.7 Focus Visible (Level AA)
Focused element must be visually highlighted.
Test
Navigate with VoiceOver.
Look for visible focus indicator.
________________________________________
3. UNDERSTANDABLE
Content must be understandable.
________________________________________
3.1 Readable
________________________________________
3.1.1 Language of Page (Level A)
Primary language must be defined.
Test
VoiceOver pronunciation should match the language.
________________________________________
3.1.2 Language of Parts (Level AA)
Language changes must be identified.
Example:
Spanish text in English UI.
VoiceOver should switch pronunciation.
________________________________________
3.2 Predictable
________________________________________
3.2.1 On Focus (Level A)
Focus should not trigger unexpected actions.
Fail
Navigating to a field automatically submits a form.
________________________________________
3.2.2 On Input (Level A)
Changing inputs should not cause unexpected changes.
________________________________________
3.2.3 Consistent Navigation (Level AA)
Navigation should appear in the same order across screens.
________________________________________
3.2.4 Consistent Identification (Level AA)
Components should be labeled consistently.
Example:
“Search” should not become “Find.”
________________________________________
3.3 Input Assistance
________________________________________
3.3.1 Error Identification (Level A)
Errors must be clearly identified.
Test
Submit form with invalid data.
VoiceOver should announce error.
________________________________________
3.3.2 Labels or Instructions (Level A)
Form inputs must have labels.
Test
Focus on fields.
VoiceOver reads:
“Email, text field.”
________________________________________
3.3.3 Error Suggestion (Level AA)
Error messages must suggest fixes.
Example:
“Password must be at least 8 characters.”
________________________________________
3.3.4 Error Prevention (Level AA)
Important actions must include confirmation.
Example:
Deleting an account.
________________________________________
4. ROBUST
Content must work with assistive technologies.
________________________________________
4.1.1 Parsing (Level A)
Code must not break assistive technologies.
Mobile Testing
Use accessibility tools to verify proper UI element roles.
________________________________________
4.1.2 Name, Role, Value (Level A)
Elements must expose:
•	name
•	role
•	state
Test
Focus elements.
VoiceOver should read:
•	“Submit, button”
•	“Notifications, switch, on”
________________________________________
