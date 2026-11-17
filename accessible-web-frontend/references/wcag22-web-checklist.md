# WCAG 2.2 — Criterios para maquetar front-end web accesible

> Fuente: WCAG 2.2 (W3C), https://www.w3.org/TR/WCAG22/. Texto extraído de la especificación (inglés normativo). 🆕 = nuevo en WCAG 2.2. ⭐ = prioridad en front-end. WCAG 2.2 removió 4.1.1 Parsing; no se lista.

## 1. Criterios clave para front-end (texto del criterio)

### ⭐ 1.1.1 Non-text Content (Level A)

All non-text content that is presented to the user has a text alternative that serves the equivalent purpose, except for the situations listed below. Controls, Input If non-text content is a control or accepts user input, then it has a name that describes its purpose. (Refer to Success Criterion 4.1.2 for additional requirements for controls and content that accepts user input.) Time-Based Media If non-text content is time-based media, then text alternatives at least provide descriptive identification of the non-text content. (Refer to Guideline 1.2 for additional requirements for media.) Test If non-text content is a test or exercise that would be invalid if presented in text, then text alternatives at least provide descriptive identification of the non-text content. Sensory If non-text content is primarily intended to create a specific sensory experience, then text alternatives at least provide descriptive identification of the non-text

### ⭐ 1.3.1 Info and Relationships (Level A)

Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text. Success Criterion 1.3.2 Meaningful Sequence When the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined. Success Criterion 1.3.3 Sensory Characteristics Instructions provided for understanding and operating content do not rely solely on

### ⭐ 1.3.2 Meaningful Sequence (Level A)

When the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined. Success Criterion 1.3.3 Sensory Characteristics Instructions provided for understanding and operating content do not rely solely on sensory characteristics of components such as shape, color, size, visual location, orientation, or sound. Note For requirements related to color, refer to Guideline 1.4. Success Criterion 1.3.4 Orientation

### ⭐ 1.4.1 Use of Color (Level A)

Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element. Note This success criterion addresses color perception specifically. Other forms of perception are covered in Guideline 1.3 including programmatic access to color and other visual presentation coding. Success Criterion 1.4.2 Audio Control If any audio on a web page plays automatically for more than 3 seconds, either a mechanism is available to pause or stop the audio, or a mechanism is available to control audio volume independently from the overall system volume level. Note

### ⭐ 1.4.3 Contrast (Minimum) (Level AA)

The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for the following: Large Text Large-scale text and images of large-scale text have a contrast ratio of at least 3:1; Incidental Text or images of text that are part of an inactive user interface component, that are pure decoration, that are not visible to anyone, or that are part of a picture that contains significant other visual content, have no contrast requirement. Logotypes Text that is part of a logo or brand name has no contrast requirement. Success Criterion 1.4.4 Resize Text

### ⭐ 1.4.4 Resize Text (Level AA)

Except for captions and images of text, text can be resized without assistive technology up to 200 percent without loss of content or functionality. Success Criterion 1.4.5 Images of Text If the technologies being used can achieve the visual presentation, text is used to convey information rather than images of text except for the following: Customizable The image of text can be visually customized to the user's requirements; Essential A particular presentation of text is essential to the information being conveyed. Note

### ⭐ 1.4.10 Reflow (Level AA)

Content can be presented without loss of information or functionality, and without requiring scrolling in two dimensions for: Vertical scrolling content at a width equivalent to 320 CSS pixels; Horizontal scrolling content at a height equivalent to 256 CSS pixels. Except for parts of the content which require two-dimensional layout for usage or meaning. Note 1 320 CSS pixels is equivalent to a starting viewport width of 1280 CSS pixels wide at 400% zoom. For web content which is designed to scroll horizontally (e.g., with vertical text), 256 CSS pixels is equivalent to a starting viewport height of 1024 CSS pixels at 400% zoom. Note 2 Examples of content which requires two-dimensional layout are images required for understanding (such as maps and diagrams), video, games, presentations, data tables (not individual cells), and interfaces where it is necessary to keep toolbars in view while manipulating content. It is acceptable to provide two-dimensional scrolling for such parts of the content. Success Criterion 1.4.11 Non-text Contrast

### ⭐ 1.4.11 Non-text Contrast (Level AA)

The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s): User Interface Components Visual information required to identify user interface components and states, except for inactive components or where the appearance of the component is determined by the user agent and not modified by the author; Graphical Objects Parts of graphics required to understand the content, except when a particular presentation of graphics is essential to the information being conveyed. Success Criterion 1.4.12 Text Spacing In content implemented using markup languages that support the following text style properties, no loss of content or functionality occurs by setting all of the following and by changing no other style property: Line height (line spacing) to at least 1.5 times the font size;

### ⭐ 1.4.12 Text Spacing (Level AA)

In content implemented using markup languages that support the following text style properties, no loss of content or functionality occurs by setting all of the following and by changing no other style property: Line height (line spacing) to at least 1.5 times the font size; Spacing following paragraphs to at least 2 times the font size; Letter spacing (tracking) to at least 0.12 times the font size; Word spacing to at least 0.16 times the font size. Exception: Human languages and scripts that do not make use of one or more of these text style properties in written text can conform using only the properties that exist for that combination of language and script. Note 1 Content is not required to use these text spacing values. The requirement is to ensure that when a user overrides the authored text spacing, content or functionality is not lost. Note 2 Writing systems for some languages use different text spacing settings, such as paragraph start indent. Authors are encouraged to follow locally available guidance for improving readability and legibility of text in their writing system. Success Criterion 1.4.13 Content on Hover or Focus

### ⭐ 2.1.1 Keyboard (Level A)

All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function requires input that depends on the path of the user's movement and not just the endpoints. Note 1 This exception relates to the underlying function, not the input technique. For example, if using handwriting to enter text, the input technique (handwriting) requires path-dependent input but the underlying function (text input) does not. Note 2 This does not forbid and should not discourage providing mouse input or other input methods in addition to keyboard operation. Success Criterion 2.1.2 No Keyboard Trap

### ⭐ 2.1.2 No Keyboard Trap (Level A)

If keyboard focus can be moved to a component of the page using a keyboard interface, then focus can be moved away from that component using only a keyboard interface, and, if it requires more than unmodified arrow or tab keys or other standard exit methods, the user is advised of the method for moving focus away. Note Since any content that does not meet this success criterion can interfere with a user's ability to use the whole page, all content on the web page (whether it is used to meet other success criteria or not) must meet this success criterion. See Conformance Requirement 5: Non-Interference. Success Criterion 2.1.3 Keyboard (No Exception)

### ⭐ 2.4.1 Bypass Blocks (Level A)

A mechanism is available to bypass blocks of content that are repeated on multiple web pages. Success Criterion 2.4.2 Page Titled Web pages have titles that describe topic or purpose. Success Criterion 2.4.3 Focus Order If a web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive

### ⭐ 2.4.2 Page Titled (Level A)

Web pages have titles that describe topic or purpose. Success Criterion 2.4.3 Focus Order If a web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive focus in an order that preserves meaning and operability. Success Criterion 2.4.4 Link Purpose (In Context)

### ⭐ 2.4.3 Focus Order (Level A)

If a web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive focus in an order that preserves meaning and operability. Success Criterion 2.4.4 Link Purpose (In Context) The purpose of each link can be determined from the link text alone or from the link text together with its programmatically determined link context, except where the purpose of the link would be ambiguous to users in general. Success Criterion 2.4.5 Multiple Ways

### ⭐ 2.4.6 Headings and Labels (Level AA)

Headings and labels describe topic or purpose. Success Criterion 2.4.7 Focus Visible Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible. Success Criterion 2.4.8 Location Information about the user's location within a set of web pages is available.

### ⭐ 2.4.7 Focus Visible (Level AA)

Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible. Success Criterion 2.4.8 Location Information about the user's location within a set of web pages is available. Success Criterion 2.4.9 Link Purpose (Link Only) A mechanism is available to allow the purpose of each link to be identified from link text alone,

### ⭐ 🆕 2.4.11 Focus Not Obscured (Minimum) (Level AA)

New When a user interface component receives keyboard focus, the component is not entirely hidden due to author-created content. Note 1 Where content in a configurable interface can be repositioned by the user, then only the initial positions of user-movable content are considered for testing and conformance of this success criterion. Note 2 Content opened by the user may obscure the component receiving focus. If the user can reveal the focused component without advancing the keyboard focus, the component with focus is not considered visually hidden due to author-created content. Success Criterion 2.4.12 Focus Not Obscured (Enhanced) New

### ⭐ 2.5.3 Label in Name (Level A)

For user interface components with labels that include text or images of text, the name contains the text that is presented visually. Note A best practice is to have the text of the label at the start of the name. Success Criterion 2.5.4 Motion Actuation Functionality that can be operated by device motion or user motion can also be operated by user interface components and responding to the motion can be disabled to prevent accidental actuation, except when: Supported Interface The motion is used to operate functionality through an accessibility supported interface; Essential

### ⭐ 🆕 2.5.7 Dragging Movements (Level AA)

New All functionality that uses a dragging movement for operation can be achieved by a single pointer without dragging, unless dragging is essential or the functionality is determined by the user agent and not modified by the author. Note This requirement applies to web content that interprets pointer actions (i.e., this does not apply to actions that are required to operate the user agent or assistive technology). Success Criterion 2.5.8 Target Size (Minimum) New The size of the target for pointer inputs is at least 24 by 24 CSS pixels, except when: Spacing

### ⭐ 🆕 2.5.8 Target Size (Minimum) (Level AA)

New The size of the target for pointer inputs is at least 24 by 24 CSS pixels, except when: Spacing Undersized targets (those less than 24 by 24 CSS pixels) are positioned so that if a 24 CSS pixel diameter circle is centered on the bounding box of each, the circles do not intersect another target or the circle for another undersized target; Equivalent The function can be achieved through a different control on the same page that meets this criterion; Inline The target is in a sentence or its size is otherwise constrained by the line-height of non-target text; User Agent Control The size of the target is determined by the user agent and is not modified by the author; Essential

### ⭐ 3.3.1 Error Identification (Level A)

If an input error is automatically detected, the item that is in error is identified and the error is described to the user in text. Success Criterion 3.3.2 Labels or Instructions Labels or instructions are provided when content requires user input. Success Criterion 3.3.3 Error Suggestion

### ⭐ 3.3.2 Labels or Instructions (Level A)

Labels or instructions are provided when content requires user input. Success Criterion 3.3.3 Error Suggestion If an input error is automatically detected and suggestions for correction are known, then the suggestions are provided to the user, unless it would jeopardize the security or purpose of the content. Success Criterion 3.3.4 Error Prevention (Legal, Financial, Data)

### ⭐ 🆕 3.3.7 Redundant Entry (Level A)

New Information previously entered by or provided to the user that is required to be entered again in the same process is either: auto-populated, or available for the user to select. Except when: re-entering the information is essential, the information is required to ensure the security of the content, or previously entered information is no longer valid. Success Criterion 3.3.8 Accessible Authentication (Minimum)

### ⭐ 🆕 3.3.8 Accessible Authentication (Minimum) (Level AA)

New A cognitive function test (such as remembering a password or solving a puzzle) is not required for any step in an authentication process unless that step provides at least one of the following: Alternative Another authentication method that does not rely on a cognitive function test. Mechanism A mechanism is available to assist the user in completing the cognitive function test. Object Recognition The cognitive function test is to recognize objects. Personal Content The cognitive function test is to identify non-text content the user provided to the website. Note 1

### ⭐ 4.1.2 Name, Role, Value (Level A)

For all user interface components (including but not limited to: form elements, links and components generated by scripts), the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies. Note This success criterion is primarily for web authors who develop or script their own user interface components. For example, standard HTML controls already meet this success criterion when used according to specification. Success Criterion 4.1.3 Status Messages In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus.

## 2. Listado completo (86 criterios)

### 1.1 Text Alternatives — Perceivable

- ⭐ 1.1.1 Non-text Content (Level A)
### 1.2 Time-based Media — Perceivable

- 1.2.1 Audio-only and Video-only (Prerecorded) (Level A)
- 1.2.2 Captions (Prerecorded) (Level A)
- 1.2.3 Audio Description or Media Alternative (Prerecorded) (Level A)
- 1.2.4 Captions (Live) (Level AA)
- 1.2.5 Audio Description (Prerecorded) (Level AA)
- 1.2.6 Sign Language (Prerecorded) (Level AAA)
- 1.2.7 Extended Audio Description (Prerecorded) (Level AAA)
- 1.2.8 Media Alternative (Prerecorded) (Level AAA)
- 1.2.9 Audio-only (Live) (Level AAA)
### 1.3 Adaptable — Perceivable

- ⭐ 1.3.1 Info and Relationships (Level A)
- ⭐ 1.3.2 Meaningful Sequence (Level A)
- 1.3.3 Sensory Characteristics (Level A)
- 1.3.4 Orientation (Level AA)
- 1.3.5 Identify Input Purpose (Level AA)
- 1.3.6 Identify Purpose (Level AAA)
### 1.4 Distinguishable — Perceivable

- ⭐ 1.4.1 Use of Color (Level A)
- 1.4.2 Audio Control (Level A)
- ⭐ 1.4.3 Contrast (Minimum) (Level AA)
- ⭐ 1.4.4 Resize Text (Level AA)
- 1.4.5 Images of Text (Level AA)
- 1.4.6 Contrast (Enhanced) (Level AAA)
- 1.4.7 Low or No Background Audio (Level AAA)
- 1.4.8 Visual Presentation (Level AAA)
- 1.4.9 Images of Text (No Exception) (Level AAA)
- ⭐ 1.4.10 Reflow (Level AA)
- ⭐ 1.4.11 Non-text Contrast (Level AA)
- ⭐ 1.4.12 Text Spacing (Level AA)
- 1.4.13 Content on Hover or Focus (Level AA)
### 2.1 Keyboard Accessible — Operable

- ⭐ 2.1.1 Keyboard (Level A)
- ⭐ 2.1.2 No Keyboard Trap (Level A)
- 2.1.3 Keyboard (No Exception) (Level AAA)
- 2.1.4 Character Key Shortcuts (Level A)
### 2.2 Enough Time — Operable

- 2.2.1 Timing Adjustable (Level A)
- 2.2.2 Pause, Stop, Hide (Level A)
- 2.2.3 No Timing (Level AAA)
- 2.2.4 Interruptions (Level AAA)
- 2.2.5 Re-authenticating (Level AAA)
- 2.2.6 Timeouts (Level AAA)
### 2.3 Seizures and Physical Reactions — Operable

- 2.3.1 Three Flashes or Below Threshold (Level A)
- 2.3.2 Three Flashes (Level AAA)
- 2.3.3 Animation from Interactions (Level AAA)
### 2.4 Navigable — Operable

- ⭐ 2.4.1 Bypass Blocks (Level A)
- ⭐ 2.4.2 Page Titled (Level A)
- ⭐ 2.4.3 Focus Order (Level A)
- 2.4.4 Link Purpose (In Context) (Level A)
- 2.4.5 Multiple Ways (Level AA)
- ⭐ 2.4.6 Headings and Labels (Level AA)
- ⭐ 2.4.7 Focus Visible (Level AA)
- 2.4.8 Location (Level AAA)
- 2.4.9 Link Purpose (Link Only) (Level AAA)
- 2.4.10 Section Headings (Level AAA)
- ⭐ 2.4.11 Focus Not Obscured (Minimum) (Level AA) 🆕
- 2.4.12 Focus Not Obscured (Enhanced) (Level AAA) 🆕
- 2.4.13 Focus Appearance (Level AAA) 🆕
### 2.5 Input Modalities — Operable

- 2.5.1 Pointer Gestures (Level A)
- 2.5.2 Pointer Cancellation (Level A)
- ⭐ 2.5.3 Label in Name (Level A)
- 2.5.4 Motion Actuation (Level A)
- 2.5.5 Target Size (Enhanced) (Level AAA)
- 2.5.6 Concurrent Input Mechanisms (Level AAA)
- ⭐ 2.5.7 Dragging Movements (Level AA) 🆕
- ⭐ 2.5.8 Target Size (Minimum) (Level AA) 🆕
### 3.1 Readable — Understandable

- 3.1.1 Language of Page (Level A)
- 3.1.2 Language of Parts (Level AA)
- 3.1.3 Unusual Words (Level AAA)
- 3.1.4 Abbreviations (Level AAA)
- 3.1.5 Reading Level (Level AAA)
- 3.1.6 Pronunciation (Level AAA)
### 3.2 Predictable — Understandable

- 3.2.1 On Focus (Level A)
- 3.2.2 On Input (Level A)
- 3.2.3 Consistent Navigation (Level AA)
- 3.2.4 Consistent Identification (Level AA)
- 3.2.5 Change on Request (Level AAA)
- 3.2.6 Consistent Help (Level A) 🆕
### 3.3 Input Assistance — Understandable

- ⭐ 3.3.1 Error Identification (Level A)
- ⭐ 3.3.2 Labels or Instructions (Level A)
- 3.3.3 Error Suggestion (Level AA)
- 3.3.4 Error Prevention (Legal, Financial, Data) (Level AA)
- 3.3.5 Help (Level AAA)
- 3.3.6 Error Prevention (All) (Level AAA)
- ⭐ 3.3.7 Redundant Entry (Level A) 🆕
- ⭐ 3.3.8 Accessible Authentication (Minimum) (Level AA) 🆕
- 3.3.9 Accessible Authentication (Enhanced) (Level AAA) 🆕
### 4.1 Compatible — Robust

- ⭐ 4.1.2 Name, Role, Value (Level A)
- 4.1.3 Status Messages (Level AA)

Niveles: A < AA < AAA. Meta de referencia habitual: A + AA.