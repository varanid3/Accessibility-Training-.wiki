VoiceOver Gesture Guide for Accessibility Audits (iOS)
1. Turn On VoiceOver
Before starting the audit:
1.	Open Settings
2.	Tap Accessibility
3.	Tap VoiceOver
4.	Toggle VoiceOver ON
Optional shortcut:
•	Triple-press the Side Button to toggle VoiceOver quickly.
Once enabled, the phone will read aloud everything on the screen and navigation gestures change.
________________________________________
2. Basic Navigation Gestures (Used Constantly During Testing)
These are the core gestures testers use to audit screens.
Gesture	Action	How Testers Use It
Single tap	Reads selected element	Hear element label
Swipe right	Move to next element	Check reading order
Swipe left	Move to previous element	Confirm navigation sequence
Double tap	Activate selected element	Trigger buttons/links
Two-finger swipe up/down	Scroll page	Test long pages
Two-finger double tap	Start/stop action	Play/pause media
Testing Tip
Swipe right from the top of the screen to the bottom to verify:
•	logical order
•	correct labels
•	focusable elements
________________________________________
3. Explore by Touch (Screen Scanning)
Gesture:
•	Drag finger around the screen
How Testers Use It
1.	Move your finger across the screen.
2.	VoiceOver reads each element touched.
This helps identify:
•	hidden elements
•	overlapping controls
•	incorrectly grouped items.
________________________________________
4. VoiceOver Rotor (Critical for Audits)
Gesture:
•	Two-finger rotate gesture (like turning a dial)
This opens the Rotor menu.
Rotor allows navigation by:
•	headings
•	links
•	form controls
•	landmarks
Steps
1.	Rotate two fingers on screen.
2.	Select navigation mode.
3.	Swipe up/down to move between items.
Testing Uses
Testers verify:
•	heading structure
•	navigation grouping
•	element types.
________________________________________
5. Reading the Entire Screen
Gesture:
•	Two-finger swipe up
VoiceOver reads everything on the screen automatically.
Testing Use
This helps testers confirm:
•	logical reading order
•	missing labels
•	improper grouping.
________________________________________
6. Pause or Resume Speech
Gesture:
•	Two-finger tap
Testing Use
Useful when:
•	speech is too long
•	tester needs to repeat actions.
________________________________________
7. Accessing Actions on Elements
Gesture:
•	Swipe up or down after focusing an element
Some elements contain additional actions.
Example:
•	delete
•	edit
•	share
Testing Steps
1.	Focus element.
2.	Swipe up/down to view actions.
3.	Double tap to activate.
________________________________________
8. Navigating Containers or Groups
Gesture:
•	Swipe right repeatedly
VoiceOver moves between grouped elements.
Testing Use
Check that:
•	grouped items make sense
•	nested elements are readable.
________________________________________
9. Scrolling Content
Gesture:
•	Three-finger swipe up or down
Testing Use
Scroll long content areas to verify:
•	lazy-loaded content
•	focus position after scrolling.
________________________________________
10. Returning to Previous Screen
Gesture:
•	Two-finger “Z” gesture
Draw a Z shape on the screen.
Testing Use
Testers use this to:
•	exit modal dialogs
•	close menus.
________________________________________
11. Notification and Status Checks
Gesture:
•	Three-finger tap
VoiceOver reads:
•	status bar
•	battery
•	time.
This helps confirm if notifications interrupt screen reader focus.
________________________________________
12. Testing Forms with VoiceOver
Steps
1.	Swipe to input field.
2.	Double tap to activate.
3.	Type using keyboard.
4.	Swipe to next field.
Check For
VoiceOver should read:
•	label
•	input type
•	required state.
Example announcement:
“Email, text field, required.”
________________________________________
13. Testing Buttons and Links
Steps:
1.	Swipe right to button.
2.	Listen to label.
3.	Double tap to activate.
Verify:
•	action works
•	focus moves logically after activation.
________________________________________
14. Testing Dynamic Content
Examples:
•	dropdown menus
•	modals
•	alerts
Steps:
1.	Trigger component.
2.	Check if VoiceOver focus moves into it.
3.	Navigate within the component.
Verify:
•	correct announcements
•	no focus traps.
________________________________________
