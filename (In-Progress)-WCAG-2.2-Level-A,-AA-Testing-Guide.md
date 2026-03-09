**1.1 Text Alternatives**

**1.1.1 Non-Text Content (Level A)**

**Objective:** All non-text content must have a text alternative.

**Manual Testing Steps:**

- Identify all images, icons, charts, buttons, and complex graphics.
- Inspect HTML alt attributes or ARIA labels.
- Confirm each meaningful element has descriptive text.
- Check decorative images use alt="".
- Use a screen reader to verify accurate reading of alternatives.

**Pass Condition:** All meaningful non-text content is accessible via text alternatives.

**Fail Examples:**

- Missing alt attributes
- Descriptive alt does not match image meaning
- Decorative images have non-empty alt

**1.2 Time-Based Media**

**1.2.1 Audio-only and Video-only (Prerecorded) (Level A)**

**Objective:** Provide alternatives for audio-only or video-only content.

**Manual Testing Steps:**

- Identify audio-only files; confirm transcript exists.
- Identify video-only files; confirm text descriptions of visual content exist.
- Verify content matches original meaning.

**Pass Condition:** Users can access content without sight or hearing.

**1.2.2 Captions (Prerecorded) (Level A)**

**Objective:** Provide captions for all prerecorded audio content.

**Manual Testing Steps:**

- Play video content.
- Enable captions.
- Confirm dialogue, speaker identification, and important sounds are included.
- Check timing matches audio.

**Pass Condition:** Accurate captions exist for all audio content.

**1.2.3 Audio Description or Media Alternative (Prerecorded) (Level A)**

**Objective:** Provide alternative for important visual content.

**Manual Testing Steps:**

- Identify visual-only content that conveys meaning.
- Confirm audio description track or text alternative is available.
- Confirm users can activate the description.

**Pass Condition:** Visual content meaning is available without sight.

**1.2.4 Captions (Live) (Level AA)**

**Objective:** Provide captions for live audio content.

**Manual Testing Steps:**

- Identify live streams or broadcasts.
- Enable live captions.
- Confirm captions appear in near real-time and match speech.

**Pass Condition:** Live captions exist for all audio content.

**1.2.5 Audio Description (Prerecorded) (Level AA)**

**Objective:** Provide audio description for prerecorded videos.

**Manual Testing Steps:**

- Identify visual-only information in video.
- Confirm audio description track exists.
- Test track activation.

**Pass Condition:** Users who cannot see the video can understand all visual content.

**1.3 Adaptable**

**1.3.1 Info and Relationships (Level A)**

**Objective:** Ensure information and relationships are programmatically determinable.

**Manual Testing Steps:**

- Inspect headings, lists, tables, and labels.
- Confirm semantic HTML structure and use of ARIA roles.
- Use screen reader to confirm relationships are preserved.

**Pass Condition:** Relationships are exposed programmatically.

**1.3.2 Meaningful Sequence (Level A)**

**Objective:** Content is presented in a meaningful order.

**Manual Testing Steps:**

- Turn off CSS.
- Read content visually and via screen reader.
- Confirm logical order.

**Pass Condition:** Content remains understandable without CSS.

**1.3.3 Sensory Characteristics (Level A)**

**Objective:** Instructions must not rely solely on sensory characteristics.

**Manual Testing Steps:**

- Identify instructions relying on shape, color, size, or location.
- Confirm alternative cues (text, shape, symbols) exist.

**Pass Condition:** Instructions understandable without sensory cues.

**1.3.4 Orientation (Level AA)**

**Objective:** Content must function in both portrait and landscape orientation.

**Manual Testing Steps:**

- Rotate device orientation.
- Test content and functionality in both orientations.

**Pass Condition:** All functionality works in either orientation.

**1.3.5 Identify Input Purpose (Level AA)**

**Objective:** Input fields have programmatically determinable purposes.

**Manual Testing Steps:**

- Inspect input fields for autocomplete attributes.
- Confirm correct purpose values (e.g., name, email, tel).

**Pass Condition:** Input purpose is correctly identified programmatically.

**1.4 Distinguishable**

**1.4.1 Use of Color (Level A)**

**Objective:** Do not rely on color alone to convey information.

**Manual Testing Steps:**

- Remove color (grayscale or colorblind simulator).
- Confirm information remains perceivable.

**Pass Condition:** All information is accessible without color.

**1.4.2 Audio Control (Level A)**

**Objective:** Users must be able to pause, stop, or adjust audio.

**Manual Testing Steps:**

- Play auto-start audio.
- Confirm controls exist for pause, stop, and volume.

**Pass Condition:** Users can control audio playback.

**1.4.3 Contrast (Minimum) (Level AA)**

**Objective:** Text must have sufficient contrast for readability.

**Manual Testing Steps:**

- Use a contrast checker tool.
- Verify normal text ≥ 4.5:1 and large text ≥ 3:1.

**Pass Condition:** Text meets minimum contrast requirements.

**1.4.4 Resize Text (Level AA)**

**Objective:** Users must be able to resize text up to 200% without loss of content or functionality.

**Manual Testing Steps:**

- Increase browser text zoom to 200%.
- Verify text remains readable and content is not clipped.

**Pass Condition:** Content remains usable at 200% text size.

**1.4.5 Images of Text (Level AA)**

**Objective:** Avoid using images of text unless necessary.

**Manual Testing Steps:**

- Identify images containing text.
- Confirm actual text can be used instead.

**Pass Condition:** Text images used only when necessary (e.g., logo).

**1.4.10 Reflow (Level AA)**

**Objective:** Content must reflow at 320px width without horizontal scrolling.

**Manual Testing Steps:**

- Resize browser to 320px width.
- Scroll vertically and verify content remains accessible.

**Pass Condition:** No horizontal scrolling needed; content remains usable.

**2.1 Keyboard Accessible**

**2.1.1 Keyboard (Level A)**

**Objective:** All functionality must be operable using a keyboard alone without requiring a mouse.

**Manual Testing Steps**

**Keyboard-only navigation test**

- Disconnect or avoid using the mouse.
- Place focus at the top of the page.
- Use the following keys to navigate:
  - Tab → move forward through interactive elements
  - Shift + Tab → move backwards
  - Enter → activate links and buttons
  - Spacebar → activate buttons and checkboxes
  - Arrow keys → operate menus, dropdowns, radio buttons, sliders
- Attempt to access:
  - Main navigation
  - Buttons
  - Links
  - Form fields
  - Menus
  - Modals
  - Carousels
  - Dialogs
- Confirm each component can be:
  - Focused
  - Operated
  - Closed (if applicable)
- Verify no functionality requires a mouse hover or click.

**Pass Condition**

All features and controls can be accessed and operated using only the keyboard.

**Fail Examples**

- Dropdown menu only opens on hover.
- Button cannot be activated with Enter or Space.
- Form element cannot receive keyboard focus.

**2.1.2 No Keyboard Trap (Level A)**

**Objective:** Users must be able to move focus away from any component using the keyboard.

**Manual Testing Steps**

- Navigate using the Tab key.
- Enter interactive components such as:
  - Modal dialogs
  - Embedded widgets
  - Rich text editors
  - Maps
- Attempt to exit using:
  - Tab
  - Shift + Tab
  - Esc
- Confirm focus can move outside the component.

**Pass Condition**

Keyboard focus can always move away from a component.

**Fail Examples**

- Focus becomes stuck in a modal.
- Embedded widget traps focus.

**2.1.4 Character Key Shortcuts (Level A)**

**Objective:** Single-key shortcuts must be disableable or require modifier keys.

**Manual Testing Steps**

- Identify keyboard shortcuts triggered by a single key (example: press "S" to search).
- Confirm one of the following exists:
  - Shortcut can be turned off
  - Shortcut can be remapped
  - Shortcut requires modifier keys (Ctrl/Alt)

**Pass Condition**

Users cannot accidentally trigger functions with single keys.

**Fail Examples**

Typing in a form triggers unintended actions.

**2.2 Enough Time**

**2.2.1 Timing Adjustable (Level A)**

**Objective:** Users must be able to extend time limits.

**Manual Testing Steps**

- Identify any timed processes:
  - Login sessions
  - Quizzes
  - Checkout sessions
- Observe if time limits expire automatically.
- Verify users can:
  - Turn off the time limit
  - Extend the time limit
  - Receive a warning before expiration.

**Pass Condition**

Users can extend time or disable time limits.

**2.2.2 Pause, Stop, Hide (Level A)**

**Objective:** Moving, blinking, or scrolling content must be controllable.

**Manual Testing Steps**

- Identify moving content:
  - Carousels
  - News tickers
  - Animated banners
- Check if movement lasts longer than **5 seconds**.
- Confirm the presence of controls to:
  - Pause
  - Stop
  - Hide movement.

**Pass Condition**

Users can stop or pause motion.

**2.3 Seizures and Physical Reactions**

**2.3.1 Three Flashes or Below Threshold (Level A)**

**Objective:** Content must not flash more than three times per second.

**Manual Testing Steps**

- Identify flashing animations or videos.
- Use a flashing analysis tool if necessary.
- Confirm flashes do not exceed three per second.

**Pass Condition**

No flashing content exceeds seizure thresholds.

**2.4 Navigable**

**2.4.1 Bypass Blocks (Level A)**

**Objective:** Users must be able to skip repeated navigation.

**Manual Testing Steps**

- Load the page.
- Press Tab once.
- Verify presence of **Skip to Content** link.
- Activate link using Enter.
- Confirm focus moves directly to main content.

**Pass Condition**

Keyboard users can bypass navigation menus.

**2.4.2 Page Titled (Level A)**

**Objective:** Each page must have a descriptive title.

**Manual Testing Steps**

- Inspect the browser tab.
- Confirm title describes the page content.
- Check HTML &lt;title&gt; tag.

**Pass Condition**

Page titles clearly describe the page.

**2.4.3 Focus Order (Level A)**

**Objective:** Focus moves through content in a logical order.

**Manual Testing Steps**

- Use Tab to navigate through the page.
- Observe order of focus movement.
- Confirm sequence follows the visual layout.

**Pass Condition**

Focus order preserves meaning and usability.

**2.4.4 Link Purpose (In Context) (Level A)**

**Objective:** Link purpose must be clear from text or surrounding context.

**Manual Testing Steps**

- Identify all links.
- Confirm link text describes the destination.
- Test with a screen reader using a **links list**.

**Pass Condition**

Users can understand link purpose without guessing.

**Fail Examples**

- "Click here"
- "Read more"

**2.4.5 Multiple Ways (Level AA)**

**Objective:** Users must have multiple ways to locate content.

**Manual Testing Steps**

Confirm at least two of the following exist:

- Search
- Site map
- Navigation menu
- Related links
- Table of contents

**Pass Condition**

Users have multiple ways to find pages.

**2.4.6 Headings and Labels (Level AA)**

**Objective:** Headings and labels describe topic or purpose.

**Manual Testing Steps**

- Inspect headings.
- Confirm they describe content below them.
- Use screen reader heading navigation.

**Pass Condition**

Headings accurately describe sections.

**2.4.7 Focus Visible (Level AA)**

**Objective:** Keyboard focus must be clearly visible.

**Manual Testing Steps**

- Navigate with Tab.
- Observe focus indicator.
- Confirm focus is clearly visible on all interactive elements.

**Pass Condition**

Users can easily see where keyboard focus is located.

**2.5 Input Modalities**

**2.5.1 Pointer Gestures (Level A)**

**Objective:** Complex gestures must have simple alternatives.

**Manual Testing Steps**

- Identify gestures such as:
  - pinch
  - swipe
  - drag
- Confirm single-tap or click alternative exists.

**Pass Condition**

All gesture functionality can be performed with simple inputs.

**2.5.2 Pointer Cancellation (Level A)**

**Objective:** Prevent accidental activation.

**Manual Testing Steps**

- Click interactive elements.
- Confirm action occurs on **release**, not **down event**.
- Confirm users can cancel actions before release.

**Pass Condition**

Users can cancel pointer actions.

**2.5.3 Label in Name (Level A)**

**Objective:** Accessible name must match visible label.

**Manual Testing Steps**

- Inspect button labels.
- Check accessible name via accessibility inspector.
- Confirm accessible name includes visible label text.

**Pass Condition**

Visible label appears in accessible name.

**2.5.4 Motion Actuation (Level A)**

**Objective:** Motion-based actions must have alternatives.

**Manual Testing Steps**

- Identify features triggered by motion (e.g., shake).
- Confirm alternative control exists.
- Verify motion detection can be disabled.

**Pass Condition**

Motion features are optional.

**2.5.7 Dragging Movements (Level AA)**

**Objective:** Drag actions must have non-drag alternatives.

**Manual Testing Steps**

- Identify drag interactions (drag and drop).
- Confirm alternative controls exist:
  - buttons
  - menus
  - keyboard commands

**Pass Condition**

Drag functionality can be completed without dragging.

**2.5.8 Target Size (Minimum) (Level AA)**

**Objective:** Interactive targets must be at least **24px by 24px**.

**Manual Testing Steps**

- Identify clickable elements.
- Measure clickable area using browser dev tools.
- Confirm minimum size or sufficient spacing.

**Pass Condition**

Targets are large enough to activate easily.

**3.1 Readable**

**3.1.1 Language of Page (Level A)**

**Objective:** The default human language of each webpage must be programmatically identifiable.

**Manual Testing Steps**

- Open the page in a browser.
- Inspect the HTML element using developer tools.
- Locate the &lt;html&gt; tag.
- Confirm the lang attribute is present.
- Verify the language code correctly reflects the page language (e.g., lang="en" for English).
- Test using a screen reader:
  - Load the page in NVDA, JAWS, or VoiceOver.
  - Confirm the screen reader announces text using the correct language pronunciation.

**Pass Condition**

The &lt;html&gt; element includes the correct language attribute and screen readers interpret text correctly.

**Fail Examples**

- Missing lang attribute.
- Incorrect language specified.

**3.1.2 Language of Parts (Level AA)**

**Objective:** If a passage of content is written in a different language, that language must be programmatically identified.

**Manual Testing Steps**

- Identify content written in a different language (quotes, phrases, etc.).
- Inspect the element containing the foreign language.
- Confirm it includes a lang attribute indicating the correct language.
- Test with a screen reader:
  - Navigate to the section.
  - Verify pronunciation changes appropriately.

**Pass Condition**

Language changes are properly identified in the code.

**3.2 Predictable**

**3.2.1 On Focus (Level A)**

**Objective:** Components should not initiate unexpected changes when they receive focus.

**Manual Testing Steps**

- Navigate through the page using the Tab key.
- Observe whether focus on elements triggers:
  - Page navigation
  - Modal windows
  - Content changes
- Confirm that focus alone does not trigger actions.

**Pass Condition**

No context changes occur when elements receive focus.

**Fail Examples**

- Tabbing to a dropdown automatically navigates to another page.
- Focus triggers form submission.

**3.2.2 On Input (Level A)**

**Objective:** Changing the value of a component must not automatically cause a change of context.

**Manual Testing Steps**

- Identify form controls (dropdowns, checkboxes, radios).
- Change the value of the control.
- Observe whether the page automatically:
  - Navigates
  - Submits the form
  - Changes context
- Confirm that users must explicitly confirm the action.

**Pass Condition**

Changes only occur after user confirmation.

**3.2.3 Consistent Navigation (Level AA)**

**Objective:** Repeated navigation components appear in a consistent order.

**Manual Testing Steps**

- Navigate multiple pages within the site.
- Compare the location and order of:
  - Primary navigation
  - Search
  - Footer navigation
- Confirm they remain consistent.

**Pass Condition**

Navigation placement and order remain consistent across pages.

**3.2.4 Consistent Identification (Level AA)**

**Objective:** Components with the same function must be identified consistently.

**Manual Testing Steps**

- Identify repeating components such as:
  - Search buttons
  - Help icons
  - Navigation links
- Verify the labels and icons remain consistent across pages.

**Pass Condition**

Identical functionality uses consistent labeling.

**3.2.6 Consistent Help (Level A)**

**Objective:** Help mechanisms must appear in a consistent location.

**Manual Testing Steps**

- Identify help features:
  - Contact links
  - Chat widgets
  - Help center links
- Navigate to multiple pages.
- Confirm help components appear in the same relative location.

**Pass Condition**

Help options remain consistently located.

**3.3 Input Assistance**

**3.3.1 Error Identification (Level A)**

**Objective:** Errors must be clearly identified to users.

**Manual Testing Steps**

- Submit forms with invalid data.
- Confirm error messages appear.
- Verify errors are clearly explained.

**Pass Condition**

Users are informed when errors occur.

**3.3.2 Labels or Instructions (Level A)**

**Objective:** Form fields must include labels or instructions.

**Manual Testing Steps**

- Inspect each form input.
- Confirm a visible label is present.
- Verify labels are programmatically associated using &lt;label&gt;.

**Pass Condition**

All form inputs include clear labels.

**3.3.3 Error Suggestion (Level AA)**

**Objective:** Suggestions should be provided when errors occur.

**Manual Testing Steps**

- Submit incorrect form values.
- Review error messages.
- Confirm suggestions explain how to fix the issue.

**Pass Condition**

Helpful suggestions guide the user.

**3.3.4 Error Prevention (Legal, Financial, Data) (Level AA)**

**Objective:** Users must be able to review and correct critical submissions.

**Manual Testing Steps**

- Identify forms involving:
  - financial transactions
  - legal agreements
  - data submissions
- Confirm at least one of the following exists:
  - Review screen
  - Confirmation step
  - Undo functionality

**Pass Condition**

Users can correct mistakes before final submission.

**3.3.7 Redundant Entry (Level A)**

**Objective:** Users should not have to re-enter previously provided information.

**Manual Testing Steps**

- Complete a multi-step form.
- Move to the next step.
- Confirm previously entered data is auto-filled or selectable.

**Pass Condition**

Users are not forced to re-enter identical information.

**3.3.8 Accessible Authentication (Minimum) (Level AA)**

**Objective:** Authentication should not rely solely on cognitive tests.

**Manual Testing Steps**

- Attempt to log into the system.
- Identify authentication requirements such as:
  - memorizing passwords
  - solving puzzles
  - recognizing objects
- Confirm alternative authentication options exist:
  - password managers
  - copy/paste allowed
  - biometric login

**Pass Condition**

Authentication methods support assistive technologies.

**4.1.2 Name, Role, Value (Level A)**

**Objective:** UI components must expose name, role, and value to assistive technologies.

**Manual Testing Steps**

- Inspect interactive elements.
- Confirm accessible properties exist for:
  - buttons
  - form controls
  - widgets
- Use accessibility inspector tools.

**Pass Condition**

Assistive technologies can identify and interact with controls.

**4.1.3 Status Messages (Level AA)**

**Objective:** Status updates must be announced to assistive technologies.

**Manual Testing Steps**

- Perform actions that trigger status messages:
  - form submission
  - search results
  - cart updates
- Use a screen reader.
- Confirm updates are announced without moving focus.

**Pass Condition**

Users are informed of updates through assistive technology.