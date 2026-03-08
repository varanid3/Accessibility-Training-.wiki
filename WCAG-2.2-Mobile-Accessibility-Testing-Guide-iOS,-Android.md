| **WCAG SC** | **Level** | **Criterion** | **What to Test** | **VoiceOver (iOS) Test Steps** | **TalkBack (Android) Test Steps** | **Expected Result** |
| --- | --- | --- | --- | --- | --- | --- |
| 1.1.1 | A   | Non-text Content | Images, icons, graphics | Swipe right until image announced | Swipe right until image receives focus | Image has meaningful alt text; decorative images ignored |
| 1.2.1 | A   | Audio-only or Video-only | Media without visual/audio equivalent | Locate audio/video content and listen for transcript | Same | Transcript or text alternative exists |
| 1.2.2 | A   | Captions (Prerecorded) | Video captions | Play video and enable captions | Play video and enable captions | Captions include dialogue and important sounds |
| 1.2.3 | A   | Audio Description or Media Alternative | Video content | Check for descriptive transcript | Same | Text alternative describing visuals |
| 1.2.4 | AA  | Captions (Live) | Live video | Start live video | Same | Live captions present |
| 1.2.5 | AA  | Audio Description (Prerecorded) | Visual info in video | Play video and listen for description track | Same | Important visuals described |
| 1.3.1 | A   | Info & Relationships | Heading structure, lists, tables | Rotor → Headings → swipe down | Navigation mode → Headings → swipe down | Headings announced with correct levels |
| 1.3.2 | A   | Meaningful Sequence | Reading order | Swipe through page sequentially | Swipe through page sequentially | Content read in logical order |
| 1.3.3 | A   | Sensory Characteristics | Instructions referencing color/position | Listen to instructions | Same | Instructions do not rely only on color/position/shape |
| 1.3.4 | AA  | Orientation | Portrait vs landscape | Rotate device | Rotate device | Content usable in both orientations |
| 1.3.5 | AA  | Identify Input Purpose | Form autofill fields | Navigate to field and listen to label | Navigate to field | Field purpose identified programmatically |
| 1.4.1 | A   | Use of Color | Color used as info | Review forms/status indicators | Same | Color not the only indicator |
| 1.4.2 | A   | Audio Control | Autoplay audio | Wait >3 sec | Same | Pause or stop control exists |
| 1.4.3 | AA  | Contrast (Minimum) | Text contrast | Inspect visually or with tool | Same | 4.5:1 contrast for normal text, 3:1 for large text |
| 1.4.4 | AA  | Resize Text | Scalable text | Increase font size in settings | Increase font size in settings | Layout remains readable and functional |
| 1.4.5 | AA  | Images of Text | Text in images | Navigate through graphics | Same | Real text used instead of images |
| 1.4.10 | AA  | Reflow | Zoom behavior | Zoom page ~400% | Zoom page ~400% | No horizontal scrolling required |
| 1.4.11 | AA  | Non-text Contrast | UI components | Review buttons/icons/input borders | Same | Minimum 3:1 contrast |
| 1.4.12 | AA  | Text Spacing | Spacing adjustments | Increase spacing | Same | Content still readable |
| 1.4.13 | AA  | Content on Hover/Focus | Tooltips/popups | Focus element triggering tooltip | Focus element | Tooltip dismissible and persistent |
| 2.1.1 | A   | Keyboard Accessible | Navigation using gestures | Navigate page using VoiceOver gestures | Navigate using TalkBack gestures | All functionality accessible |
| 2.1.2 | A   | No Keyboard Trap | Modal dialogs | Open modal and attempt to exit | Same | User can exit modal |
| 2.1.4 | A   | Character Key Shortcuts | Shortcut keys | Check for keyboard shortcuts | Same | Shortcuts can be disabled or remapped |
| 2.2.1 | A   | Timing Adjustable | Session timeouts | Wait for session expiration warning | Same | User can extend session |
| 2.2.2 | A   | Pause Stop Hide | Auto-moving content | Navigate to carousels | Same | Controls to pause/stop exist |
| 2.3.1 | A   | Three Flashes | Flashing content | Observe animations | Same | No flashing >3 times/sec |
| 2.4.1 | A   | Bypass Blocks | Skip navigation | Swipe first elements on page | Same | "Skip to main content" link present |
| 2.4.2 | A   | Page Titled | Page titles | Open page | Same | Page title announced |
| 2.4.3 | A   | Focus Order | Navigation order | Swipe sequentially | Swipe sequentially | Logical focus order |
| 2.4.4 | A   | Link Purpose | Link descriptions | Rotor → Links | Links navigation mode | Links clearly describe destination |
| 2.4.5 | AA  | Multiple Ways | Page discovery | Check navigation/search options | Same | Multiple ways to reach page |
| 2.4.6 | AA  | Headings & Labels | Section titles | Navigate by headings | Navigate by headings | Headings describe sections |
| 2.4.7 | AA  | Focus Visible | Visual focus indicator | Observe screen during navigation | Same | Visible focus highlight |
| 2.4.11 | AA  | Focus Not Obscured | Sticky headers/overlays | Focus elements near sticky UI | Same | Focused element visible |
| 2.5.1 | A   | Pointer Gestures | Multi-finger gestures | Identify complex gestures | Same | Alternative simple controls exist |
| 2.5.2 | A   | Pointer Cancellation | Touch actions | Tap controls and observe behavior | Same | Actions triggered on release |
| 2.5.3 | A   | Label in Name | Accessible labels | Navigate to button | Navigate to button | Accessible name includes visible label |
| 2.5.4 | A   | Motion Actuation | Motion features | Shake device if supported | Same | Alternative controls exist |
| 2.5.7 | AA  | Dragging Movements | Drag interactions | Test sliders/sortable lists | Same | Alternative method exists |
| 2.5.8 | AA  | Target Size Minimum | Tap targets | Attempt to activate small controls | Same | Minimum 24×24px targets |
| 3.1.1 | A   | Language of Page | Language pronunciation | Listen to page content | Same | Correct language announced |
| 3.1.2 | AA  | Language of Parts | Language switching | Navigate multilingual text | Same | Screen reader switches language |
| 3.2.1 | A   | On Focus | Unexpected changes | Focus interactive elements | Same | No automatic context changes |
| 3.2.2 | A   | On Input | Form behavior | Enter form data | Same | No unexpected page change |
| 3.2.3 | AA  | Consistent Navigation | Navigation structure | Compare pages | Same | Navigation consistent |
| 3.2.4 | AA  | Consistent Identification | Component labeling | Compare similar components | Same | Same labels for same functions |
| 3.2.6 | A   | Consistent Help | Help location | Check help options across pages | Same | Help consistently located |
| 3.3.1 | A   | Error Identification | Form validation | Submit form with errors | Same | Error messages announced |
| 3.3.2 | A   | Labels or Instructions | Form labeling | Navigate to inputs | Same | Inputs have accessible labels |
| 3.3.3 | AA  | Error Suggestion | Validation feedback | Trigger validation error | Same | Suggestions provided |
| 3.3.4 | AA  | Error Prevention | Financial/legal forms | Submit sensitive forms | Same | Confirmation or review provided |
| 3.3.7 | A   | Accessible Authentication | Login, OTP, signup flows | Test login/authentication | Same | Authentication does not require memory/puzzles |
| 3.3.8 | A   | Redundant Entry | Avoid re-entering data | Enter info on multi-step forms | Same | Users not asked to re-enter same info unnecessarily |
| 4.1.2 | A   | Name Role Value | Component semantics | Navigate interactive controls | Same | Screen reader announces role/state |
| 4.1.3 | AA  | Status Messages | Dynamic updates | Trigger alerts/cart updates | Same | Screen reader announces updates |