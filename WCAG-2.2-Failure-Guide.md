| **Primary SC** | **Commonly Also Fails (to Check)** | **Why/Test Logic** |
| --- | --- | --- |
| 1.1.1 Non‑text Content | 4.1.2 Name, Role, Value1.3.1 Info & Relationships | Missing alternative text often means missing programmatic names & structural info |
| 1.2.1 Audio‑only & Video‑only | 1.2.2 Captions (Prerecorded) | Lack of alternative media indicates missing captions |
| 1.2.2 Captions (Prerecorded) | 1.2.1 Audio‑only & Video‑only | Caption absence usually fails media alternative too |
| 1.3.1 Info & Relationships | 4.1.2 Name, Role, Value2.4.6 Headings & Labels1.3.2 Meaningful Sequence | Structural failures often affect headings and programmatic identification |
| 1.3.2 Meaningful Sequence | 2.4.3 Focus Order | Reading order often mirrors focus/tab order |
| 1.3.3 Sensory Characteristics | 4.1.2 Name, Role, Value | Sensory‑only cues often lack accessible names |
| 1.3.4 Orientation | 2.1.1 Keyboard | Orientation restrictions can block keyboard operability |
| 1.3.5 Identify Input Purpose | 3.3.2 Labels or Instructions4.1.2 Name, Role, Value | If purpose isn't programmatically defined, labels and names fail |
| 1.4.1 Use of Color | 1.4.3 Contrast (Minimum) | Color‑only info often correlates with contrast issues |
| 1.4.3 Contrast (Minimum) | 1.4.11 Non‑text Contrast | Text contrast failures often accompany UI contrast failures |
| 1.4.4 Resize Text | 1.4.10 Reflow | Resize issues often break content reflow |
| 1.4.5 Images of Text | 1.1.1 Non‑text Content | Text in images fails alt content requirements |
| 1.4.10 Reflow | 1.4.4 Resize Text | Reflow issues go hand‑in‑hand with text resizing |
| 1.4.11 Non‑text Contrast | 1.4.3 Contrast (Minimum) | UI contrast and text contrast failures typically overlap |
| 1.4.12 Text Spacing | 1.4.4 Resize Text | Adjustable text spacing often ties to text resizing support |
| 1.4.13 Content on Hover/Focus | 2.1.1 Keyboard2.4.7 Focus Visible | Hover/focus visibility often affects keyboard and focus cues |
| 2.1.1 Keyboard | 4.1.2 Name, Role, Value2.4.7 Focus Visible | Keyboard barriers often reveal naming and focus issues |
| 2.1.2 No Keyboard Trap | 2.1.1 Keyboard | If focus traps, keyboard navigation fails |
| 2.2.1 Timing Adjustable | 3.2.1 On Focus | Timing constraints can disrupt predictable focus behavior |
| 2.2.2 Pause, Stop, Hide | 1.2.2 Captions1.4.13 Content on Hover/Focus | Moving content issues often reveal media and hover/focus barriers |
| 2.2.4 Character Key Shortcuts | 2.1.1 Keyboard | Keyboard shortcut conflicts often indicate broader keyboard access issues |
| 2.4.1 Bypass Blocks | 2.4.6 Headings & Labels | Skip navigation is related to page structure and headings |
| 2.4.2 Page Titled | 4.1.2 Name, Role, Value | Page title issues often relate to missing accessible names |
| 2.4.3 Focus Order | 1.3.2 Meaningful Sequence2.1.1 Keyboard | Focus order often mirrors reading order and keyboard access |
| 2.4.4 Link Purpose (In Context) | 4.1.2 Name, Role, Value | Generic link text often fails programmatic naming |
| 2.4.5 Multiple Ways | 2.4.6 Headings & Labels | Navigation mechanisms often relate to structural headings |
| 2.4.6 Headings & Labels | 1.3.1 Info & Relationships | Headings help convey structure |
| 2.4.7 Focus Visible | 2.1.1 Keyboard | Keyboard users need visible focus |
| **2.4.11 Focus Not Obscured (Minimum)** | 2.4.7 Focus Visible | If focus is hidden, visible focus cues are compromised ([wcag2.com](https://wcag2.com/wcag-2-2/?utm_source=chatgpt.com)) |
| 2.5.1 Pointer Gestures | 2.1.1 Keyboard | Complex gestures often imply keyboard access issues |
| 2.5.2 Pointer Cancellation | 2.1.1 Keyboard | Cancellation issues reflect broader keyboard problems |
| 2.5.3 Label in Name | 4.1.2 Name, Role, Value | Accessible name mismatches often fail ARIA/name requirements |
| 2.5.4 Motion Actuation | 2.1.1 Keyboard | Motion‑only controls typically do not support keyboard |
| **2.5.7 Dragging Movements** | 2.1.1 Keyboard2.5.8 Target Size | Drag‑only interactions often break keyboard/touch access ([w3.org](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/?utm_source=chatgpt.com)) |
| **2.5.8 Target Size (Minimum)** | 2.1.1 Keyboard | Small targets often are inaccessible via keyboard/touch ([w3.org](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/?utm_source=chatgpt.com)) |
| 3.1.1 Language of Page | 4.1.2 Name, Role, Value | Correct language tags help assistive tech identify content |
| 3.1.2 Language of Parts | 4.1.2 Name, Role, Value | Part language errors confuse screen readers |
| 3.2.1 On Focus | 2.1.1 Keyboard | Unexpected focus changes break keyboard navigation |
| 3.2.2 On Input | 1.3.1 Info & Relationships | Unexpected changes hurt structural predictability |
| 3.2.3 Consistent Navigation | 3.2.4 Consistent Identification | Navigation inconsistency often ties to identification issues |
| 3.2.4 Consistent Identification | 3.2.3 Consistent Navigation | UI labels being inconsistent confuses navigation |
| **3.2.6 Consistent Help** | 3.2.3 Consistent Navigation | Inconsistent help placement reflects navigation inconsistency ([W3C](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/?utm_source=chatgpt.com)) |
| 3.3.1 Error Identification | 3.3.2 Labels or Instructions | Errors without labels often hide corrective instructions |
| 3.3.2 Labels or Instructions | 4.1.2 Name, Role, Value | Missing labels break accessible naming |
| 3.3.3 Error Suggestion | 3.3.1 Error Identification | You can't suggest fixes without identifying the error |
| 3.3.4 Error Prevention | 3.3.1 Error Identification | Prevention builds on error identification |
| **3.3.7 Redundant Entry** | 3.3.2 Labels or Instructions | Repetition often shows label/input issues ([W3C](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/?utm_source=chatgpt.com)) |
| **3.3.8 Accessible Authentication (Minimum)** | 3.3.2 Labels or Instructions | Login/form barriers often tied to labels/instructions ([W3C](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/?utm_source=chatgpt.com)) |
| 4.1.2 Name, Role, Value | 2.1.1 Keyboard1.1.1 Non‑text Content1.3.1 Info & Relationships | Missing programmatic names often intersects multiple structural failures |
| 4.1.3 Status Messages | 1.3.1 Info & Relationships | Dynamic updates need structural support in assistive tech |