| **WCAG** | **Requirement** | **How to Test with TalkBack** | **Expected Outcome** |
| --- | --- | --- | --- |
| **1.1.1 Text Alternatives (A)** | Non-text content must have text alternatives | Swipe to each image, icon, or media; TalkBack should read contentDescription | Meaningful label announced; decorative items skipped if empty description |
| **1.2.1 Audio-only & Video-only (A)** | Provide alternatives for audio/video-only content | Play audio/video; verify transcript or alternative | Text alternative is available and readable |
| **1.2.2 Captions (A)** | Captions for prerecorded audio | Play video; check captions displayed or read via TalkBack | Captions available, synchronized |
| **1.2.3 Audio Description (A)** | Audio description for video | Play video; verify alternative narration for visual info | Visual info conveyed via audio description |
| **1.2.4 Captions (Live) (AA)** | Captions for live audio content | Stream live audio; ensure captions are generated | Live captions visible/readable |
| **1.2.5 Audio Description (AA)** | Audio description for all prerecorded video | Play video; listen if visual info is described | All key visual info described |
| **1.4.1 Use of Color (A)** | Color not sole means of conveying info | Navigate app with TalkBack; check for labels or text | Meaning conveyed without color alone |
| **1.4.3 Contrast (Minimum) (AA)** | Text contrast ≥ 4.5:1 | Inspect text; swipe with TalkBack | Text is readable; visual contrast sufficient |
| **1.4.4 Resize Text (AA)** | Text can resize up to 200% | Increase font in Android; swipe through content with TalkBack | Text remains readable, content not clipped |
| **1.4.5 Images of Text (AA)** | Avoid text as images | Verify text is selectable/readable | No critical info only in images |
| **1.4.11 Non-text Contrast (AA)** | Non-text UI elements contrast ≥ 3:1 | Inspect buttons, icons; swipe with TalkBack | Important UI elements visually distinguishable |
| **1.4.12 Text Spacing (AA)** | Text spacing adjustable | Increase spacing via Android settings; swipe with TalkBack | Text remains readable and layout preserved |
| **1.4.13 Content on Hover or Focus (AA)** | Content visible when focused | Use TalkBack focus; observe dynamic content | No content lost when focus or hover applied |

| **WCAG** | **Requirement** | **TalkBack Test Steps** | **Expected Outcome** |
| --- | --- | --- | --- |
| **2.1.1 Keyboard (A)** | All functionality operable via keyboard | Swipe & double-tap with TalkBack; check focus | All interactive elements reachable and operable |
| **2.1.2 No Keyboard Trap (A)** | Cannot get stuck in elements | Navigate forward/backward | Focusable elements navigable in both directions |
| **2.2.1 Timing Adjustable (A)** | Users have enough time | Trigger timed tasks; extend or pause | Warnings provided; user can extend time |
| **2.2.2 Pause, Stop, Hide (A)** | Moving, blinking content can be stopped | Observe animations, auto-scrolling | User can pause or hide motion |
| **2.3.1 Three Flashes or Below Threshold (A)** | No seizure-inducing flashes | Observe animations | No flashes ≥ 3 per second |
| **2.4.1 Bypass Blocks (A)** | Skip navigation links | TalkBack swipe to main content | User can bypass repeated blocks |
| **2.4.2 Page Titles (A)** | Page titles descriptive | Swipe to app header | TalkBack reads clear, descriptive title |
| **2.4.3 Focus Order (A)** | Logical navigation order | Swipe through items | Order matches reading flow |
| **2.4.4 Link Purpose (A)** | Links are descriptive | Navigate links with TalkBack | Purpose understandable out of context |
| **2.4.5 Multiple Ways (AA)** | More than one navigation method | Access pages via menu, search, or link | User can reach content via multiple ways |
| **2.4.6 Headings and Labels (AA)** | Headings and labels describe topic | Swipe through headings | TalkBack reads clear, meaningful headings |
| **2.4.7 Focus Visible (AA)** | Focus indicator visible | Use TalkBack focus | Element in focus visibly highlighted |
| **2.5.1 Pointer Gestures (A)** | Functionality works with gestures | Navigate gestures via TalkBack | All functions reachable by single gestures |
| **2.5.2 Pointer Cancellation (A)** | Touches not accidentally triggered | Test button taps | Action requires deliberate touch |
| **2.5.3 Label in Name (A)** | UI control name matches visible label | Swipe to buttons | TalkBack announces label correctly |
| **2.5.4 Motion Actuation (A)** | Device motion not required | Test interactions | User can perform actions without shaking/motion |
| **2.5.5 Target Size (AA)** | Touch targets ≥ 44x44 dp | Navigate buttons with TalkBack | Tap area large enough for easy interaction |

| **WCAG** | **Requirement** | **TalkBack Test Steps** | **Expected Outcome** |
| --- | --- | --- | --- |
| **3.1.1 Language of Page (A)** | Programmatically define language | Navigate text with TalkBack | Pronunciation matches language attribute |
| **3.1.2 Language of Parts (AA)** | Language changes programmatically marked | Switch sections with TalkBack | Correct language used for each part |
| **3.2.1 On Focus (A)** | No unexpected changes on focus | Swipe to input fields | Focus does not trigger unexpected changes |
| **3.2.2 On Input (A)** | User-initiated changes predictable | Enter text/select items | Only intended change occurs |
| **3.2.3 Consistent Navigation (AA)** | Navigation consistent across pages | Swipe through menus | Navigation structure consistent |
| **3.2.4 Consistent Identification (AA)** | UI elements consistent | Navigate buttons/labels | Identical elements have consistent labels/functions |
| **3.3.1 Error Identification (A)** | Input errors identified | Submit invalid forms | TalkBack announces error and field |
| **3.3.2 Labels or Instructions (A)** | Inputs have labels | Swipe through form fields | TalkBack reads descriptive labels |
| **3.3.3 Error Suggestion (AA)** | Suggestions provided for input errors | Submit invalid data | TalkBack announces corrective guidance |
| **3.3.4 Error Prevention (Legal, Financial) (AA)** | Actions reversible/confirmable | Attempt irreversible actions | Confirmation required; TalkBack announces it |

| **WCAG** | **Requirement** | **TalkBack Test Steps** | **Expected Outcome** |
| --- | --- | --- | --- |
| **4.1.1 Parsing (A)** | No code errors | Navigate UI | TalkBack reads all elements correctly; no misread labels |
| **4.1.2 Name, Role, Value (A)** | UI components programmatically determinable | Navigate UI elements | TalkBack announces element type, name, and value |
| **Dynamic Content Updates** | Alerts and changes announced | Trigger popups or notifications | TalkBack announces new content immediately |