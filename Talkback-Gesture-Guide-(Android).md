**Android TalkBack Gesture Cheat Sheet for QA Testers**

**1\. Basic Navigation Gestures**

| **Gesture** | **Action** | **QA Testing Purpose** |
| --- | --- | --- |
| Swipe Right | Move to next element | Verify focus order |
| Swipe Left | Move to previous element | Confirm backward navigation |
| Double Tap | Activate selected item | Test buttons, links, controls |
| Double Tap and Hold | Long press | Test long-press functionality |
| Two-Finger Swipe Up | Scroll up | Navigate long pages |
| Two-Finger Swipe Down | Scroll down | Verify scroll accessibility |

**QA Tip**

Use **single swipe navigation** to confirm that **every interactive element receives focus**.

WCAG criteria commonly tested:

- 2.1.1 Keyboard
- 2.4.3 Focus Order
- 4.1.2 Name Role Value

**2\. Reading Controls (Granularity)**

TalkBack allows navigation by element type.

**Change Reading Level**

Swipe **up or down with one finger**.

Possible navigation modes include:

| **Navigation Mode** | **Use During QA** |
| --- | --- |
| Characters | Check spelling and pronunciation |
| Words | Inspect text content |
| Lines | Review reading flow |
| Headings | Validate page structure |
| Links | Verify link accessibility |
| Controls | Review form inputs |

**Move Using Selected Granularity**

| **Gesture** | **Action** |
| --- | --- |
| Swipe Right | Move to next item of selected type |
| Swipe Left | Move to previous item |

**QA Use Cases**

Test for:

- Proper headings
- Logical navigation
- Accessible links

WCAG:

- 1.3.1 Info and Relationships
- 2.4.6 Headings and Labels

**3\. Explore by Touch**

| **Gesture** | **Action** |
| --- | --- |
| Drag finger around screen | TalkBack reads element under finger |
|     |     |

**QA Testing Purpose**

Use this to verify:

- Hidden elements
- Tap targets
- Overlapping controls

Common issues discovered:

- Invisible clickable elements
- Unlabeled icons
- Incorrect focus zones

WCAG criteria:

- 4.1.2 Name Role Value
- 2.5.5 Target Size (AAA but useful)

**4\. Global TalkBack Menu**

**Gesture**

Swipe **Down then Right**

This opens the **TalkBack Global Context Menu**.

Common options include:

| **Option** | **QA Use** |
| --- | --- |
| Read from top | Check reading order |
| Read from next item | Verify continuous reading |
| Verbosity settings | Test different announcement levels |

**5\. Local Context Menu**

**Gesture**

Swipe **Up then Right**

This opens element-specific actions.

Examples:

- Links
- Form controls
- Text editing

**QA Usage**

Verify:

- Additional actions available
- Correct role recognition

WCAG:

- 4.1.2 Name Role Value

**6\. Focus Management Gestures**

| **Gesture** | **Action** |
| --- | --- |
| Tap once | Move focus |
| Double tap | Activate focused item |

**QA Testing**

Verify:

- Focus moves correctly
- No focus traps exist

WCAG:

- 2.4.3 Focus Order
- 2.1.2 No Keyboard Trap

**7\. Text Editing Gestures**

| **Gesture** | **Action** |
| --- | --- |
| Double tap on text field | Enter editing mode |
| Swipe left/right | Move cursor |
| Swipe up/down | Change navigation granularity |

**QA Test Steps**

- Navigate to input field
- Double tap
- Type text
- Check spoken feedback

Verify:

- Labels announced
- Error messages read

WCAG:

- 3.3.2 Labels or Instructions
- 3.3.1 Error Identification

**8\. Scrolling Gestures**

| **Gesture** | **Action** |
| --- | --- |
| Two-finger swipe up | Scroll down |
| Two-finger swipe down | Scroll up |
| Two-finger swipe left | Next page |
| Two-finger swipe right | Previous page |

**QA Testing**

Verify that:

- New content becomes accessible
- Focus continues logically

WCAG:

- 2.4.3 Focus Order

**9\. Pause / Resume Speech**

| **Gesture** | **Action** |
| --- | --- |
| Tap with two fingers | Pause or resume speech |

**QA Use**

Useful when inspecting:

- Long announcements
- Form errors
- Status messages

WCAG:

- 4.1.3 Status Messages

**10\. Continuous Reading**

| **Gesture** | **Action** |
| --- | --- |
| Swipe down then right | Start reading from top |

**QA Use**

Check:

- Logical reading order
- Missing content

WCAG:

- 1.3.2 Meaningful Sequence

**11\. Quick Navigation Shortcuts**

Some versions of TalkBack allow navigation by element type.

Examples:

| **Element** | **QA Purpose** |
| --- | --- |
| Headings | Verify document structure |
| Links | Check link labeling |
| Form controls | Validate forms |