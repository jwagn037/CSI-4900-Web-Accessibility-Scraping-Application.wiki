# Accessibility
Accessibility is not just a buzzword: it is the soul of this project. The purpose of this page is to provide context on the accessibility design decisions that shaped WASA's development. Some accessibility guidelines we kept in mind for this project were to:

1. Adhere to accessibility guidelines as prescribed by law. In Ontario, developers should be Level AA WCAG (Web Content Accessibility Guidelines) compliant. WCAG 2.2 is the current "stable" version of the WCAG standard [1].
2. Listen to advice and recommendations made by the disability community, in particular, advice from organizations focused on accessible web design. Two organizations which provided valuable information for this project were the A11y Project [2] and WebAIM [3].
3. Use the latest best practices in accessible design as described by professional organizations. The Mozilla Development Network [4] provided many useful technical articles for applying accessibility techniques.
4. Define clear, actionable, testable accessibility design requirements based on the previous considerations.

In the following sections, we provide information about how WASA conforms to the above criteria. Many of these sections are directly related to design requirements published on the requirements section of this wiki, _Z) Project Requirements "Backlog"_.

# Colour
One of the most important accessibility decisions is the use of colour. 

Not only should our colour palette be attractive, it be should be unobtrusive and usable for readers with visual disabilities. Users with visual disabilities are a diverse group with individual needs depending on their type of visual impairment. For example: the needs of a user with glaucoma are different than those with protanopia (people who cannot perceive red light.)

In the section _WCAG 2.2 Compliance_ we also see that colour requirement concerns at Level A and Level AA can be broadly summarized as:
1. You need enough contrast between background colour and foreground text.
2. You need enough contrast between adjacent colour sections, for example, between an information card and a website's background.
3. You should avoid using colour on its own to communicate important information (for example: by using only colour to tell the user that a checkbox is selected.)

Understanding of good design practices makes colour requirement compliance a lot easier. One common guideline used by web developers is to use a restricted colour palette of four colours or fewer, but in the spirit of the guideline we also wanted to provide users with a range of colour palette options according to their needs. 

Therefore, WASA provides four themes to the user (Seaside/"Lightmode", Astral/"Darkmode", Pickle, and Blood Orange), each with just four background colours: a primary, secondary, accent, and highlight colour. The hex codes for each colour scheme are provided in the following table:

<p align="center"><img src="https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/3d153da7-e88f-4eda-80d3-dfe011d8ab8c"></p>

For Level AAA compliance, regular-size text needs to have a 7:1 ratio with the background and large-sized text needs to have a 4.5:1 ratio [5].

Here, webpage structure matters. By ensuring that regular-size text is presented against a secondary colour, and that large-size text is presented with a primary, accent, or highlight colour, we need a 7:1 ratio or greater for secondary vs. text and a 4.5:1 for all other colours vs. text. The following table demonstrates that this is the case for each theme and colour:

<p align="center"><img src="https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/4aadc5a0-6b65-404a-b3c8-61b243298ead"></p>

Moving on to colour contrast between adjacent non-text elements, we are specifically concerned with contrast between the primary and secondary, secondary and accent, and lastly, secondary and highlight colours. Other colour combinations are not considered here because they are not used by WASA to display adjacent non-text elements.

WCAG's most restrictive success criterion for this [6] requires a colour contrast of 3:1. From the following table, we see that WASA is compliant with this by providing two themes (Seaside and Blood Orange) with a minimum 3:1 contrast between our important colour combinations:

<p align="center"><img src="https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/1a49b447-8f0c-4c0e-bcdf-d279c88c2f78"></p>

For this criterion, the highlight colour is prioritized to help users locate important information (such as links) more easily).

Our reasoning for allowing the Astral and Pickle themes to fail this success criterion is threefold:
1. The purpose of the Astral theme is to act as a "dark" theme for the website. For users who need a dark mode theme, contrast between adjacent non-text elements is often less important than ensuring that the theme prevents eye strain. Testing this theme directly is also unfair. By simply placing white borders around elements, the Astral theme arguably has the greatest contrast between non-text sections (i.e. its textual contrast).
2. The purpose of the Pickle theme is to provide an alternative for users who prefer earthy colours. Like the dark theme, we also fall back on using borders to provide acceptable contrast levels (i.e. it's textual contrast).
3. The Pickle theme is a candidate for replacement by a colourblindness friendly theme.

One area WCAG provides no direct criteria for is criteria for improving content access for colourblind users, because (1) the previous criteria discussed in this section often incidentally benefits colourblind users, and (2) colourblindness describes a wide range of conditions which can be counterintuitive to design for. For two colourblind users, the same colour palette can be perceived entirely differently.

Designing for colourblind users is a current area of concern. Instead of pre-optimizing all of our themes, the Pickle theme is a current candidate for replacement by a colourblindness friendly theme such as those described in [7], _or,_ the application's theme options could be modified to allow users to choose their own theme colours. The main reason for not doing this in the first place is that manually selecting website colours is a frustrating task!

# Font
Notably, WCAG specifies no specific font or font size. The purpose for this may be because there is no consensus on what constitutes an accessible font amongst accessibility experts [8].

Atkinson Hyperlegible is a typeface released by the Braille Institute, a non-profit providing free services for improving the lives of those experiencing vision loss. In the following graphic, the Braille institute demonstrates how a user with high vs. low vision would see the font on a webpage:

<p align="center"><img src="https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/ede237c3-fd7d-473a-bd4b-d78ee3ad289d8"></p>

(image from [9])

This typeface was selected because it was designed for users with low vision, incorporating recognizable footprints, differentiated letterforms, unambiguous characters, in addition to other techniques [9].

# WCAG 2.2 Compliance
WCAG 2.2 provides a list of detailed criteria for Level A, AA, and AAA compliance with the WCAG standard, where Level A compliance is the "easiest" and level AAA compliance is the "hardest" accessibility level. This is the densest section in the wiki. The list below lists WCAG accessibility criteria in order of compliance level. For each criterion, we provide an explanation for why the criteria is either outside of scope, met, and not met by WASA.

## Icon legend
* ⛔ The criterion is out of scope.
* ✅ The criterion is within scope and met by WASA.
* ⚠️ The criterion is within scope and purposefully unmet.
* ❌ The criterion is within scope and is not met by WASA.

## WCAG 2.2: Level A Compliance

Compliance with all of the crtieria in this section is sufficient to achieve Level A WCAG compliance.

### ❌ 1.1.1 Non-text Content
> Non-text content that is presented to the user has a text alternative that serves the equivalent purpose, with some exceptions.

* Requirements added to main requirements list..

### ⛔ 1.2: Time-based media
WASA does not support audiovisual media, so section 1.2 does not apply.

### ✅  1.3.1 Info and Relationships
Webpage structure can visually imply information and relationships between content elements on the page. We need to programmatically define this information so that it is available to non-sighted users who use screen reader devices.

There are numerous strategies to meet this requirement, but for our application these techniques boil town to this: use semantic HTML to convey meaning, use labels for inputs in a form, and consistently use colour and text to provide context to the user.

### ✅  1.3.2 Meaningful Sequence
The intention of this section is to provide screen reader users with a linearized version of non-linear webpages. For example, a webpage with two articles side-by-side is non-linear, and the order the user encounters these matters.

WASA fulfills this requirement by always producing a linear webpage with a single article. In more technical terms, we use [technique C27](https://www.w3.org/WAI/WCAG22/Techniques/css/C27) wherein the DOM order matches the visual order of the content on the webpage.

One thing we do need to watch out for is how tabindex is used because it can impact of assistive technology interprets content ordering. To fulfill _2.1.1 Keyboard_ we set tabindex for elements on the webpage to make them navigable using a keyboard.

### ✅ 1.3.3 Sensory Characteristics
Instructions to use an accessible webpage must not rely solely on shape, color, size, visual location, or orientation of components, or on sound. [Technique G96](https://www.w3.org/WAI/WCAG22/Techniques/general/G96) is employed to address this criterion. Specifically, we label form controls and provide textual instructions to the user.

### ✅ 1.4.1 Use of Color
Accessible webpages should not solely rely on shape, colour, or other graphical information to convey information. Neither should applications solely rely on graphical information to provide instructions to the user.

WASA uses colour to differentiate different types of text, but we still meet the criterion by ensuring screen readers can identify these sections using semantic HTML (for example, by using h1, h2, etc. tags for headers, or anchor tags for links).

* Requirements added to main requirements list.

### ⛔  1.4.2 Audio Control
WASA does not support audio content.

### ✅  2.1.1 Keyboard
This section pertains to keyboard navigation. It seems that for a simple site like WASA (where data is all presented in a single column from top-to-bottom) the easiest way to implement tabbing is to set tabindex=0 for each tabbable element and to let the browser decide which order to use when tabbing between content. It is unclear whether this is the "Angular way" to do things, but it is what we use for now.

### ✅ 2.1.2 No Keyboard Trap
Accessible webpages shall not have an element that tabs get stuck on, so-called "keyboard traps." That is the whole requirement. WASA does not have any of these.

### ⛔ 2.2 Enough Time 
The section pertains to timed content. WASA does not implement any kind of time limits on the user, excepting emergent interruptions (in the form of an alert) for invalid URLs.

### ⚠️ 2.3.1 Three Flashes or Below Threshold 
Accessible webpages should not contain flashing content that flashes more than three times in one second.

WASA does not contain features with purposefully flashing content, but by a literal reading of the criterion we could fail it if the user switched between themes more than three times in one second. We explored locking the theme to three changes per second so that the user could not to do this but decided against it. Indeed, by using a simple lock function this is a trivial task:

<p align="center"><img src="https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/384ebfab-ba4f-44e2-b036-0f8e1d3f402d"></p>

However, in-practice this is very frustrating to the user! There are legitimate reasons a user would want to rapidly switch between themes (e.g. quickly deciding which theme the user wants to use), including photosensitive users. Instead of imposing our will on these users and creating a worse experience for them, we leave it up to them to switch between themes at whatever pace is reasonable for their needs.

### ✅ 2.4.1 Bypass Blocks 
WASA is a single page application. Using technique G1, WASA meets this criterion by providing the user with an anchor tag linked to the URL submission form.

### ✅ 2.4.2 Page Titled
WASA provides a title at the top of the Landing component, which is the main component of the single page application. This is sufficient to meet this criterion by technique G88.

### ✅ 2.4.3 Focus Order
Focusable elements are identified using tabindex.

### ✅ 2.4.4 Link Purpose (In Context)
WASA has two links, both of which bring the user to the URL submission field. These links provide text that describe the purpose of the link. This is sufficient to meet this criterion by technique G91.

### ⛔ 2.5.1 Pointer Gestures
WASA does not use path-based pointer gestures.

### ✅ 2.5.2 Pointer Cancellation
The purpose of this criterion is to provide users operating an application with a "single pointer" (such as clicking with a mouse or tapping a screen with a finger) the operating is reversible. In particular, functionality operated with a single pointer must meet one of the following criteria: (1) it is not executed on a down-event, (2) an abort or undo operation is provided, (3) the up-event reverses the outcome of the previous down-event, (4) completing the function of the down-event is essential.

WASA fulfills this requirement by not executing anything on a down-event until after an up-event occurs within the trigger area. This is standard functionality of the buttons and radio buttons provided in the Options card and the URL submission card.

### ✅ 2.5.3 Label in Name
Text used to visually label a component should be the same as text used to label a component programmatically. 

We are not aware of any sections which need modification to fulfill this requirement.

### ⛔ 2.5.4 Motion Actuation
WASA does not implement any features accessed by motion activation.

### ✅ 3.1.1 Language of Page
WASA identifies its language with the lang attribute of an html element, meeting this criterion per technique H57.

### ✅ 3.2.1 On Focus
The intention of this criterion is for navigation to be predictable: components that can change context should not when they are simply focused on by the user (for example, if a keyboard user tabs between links in a navigation bar, this should not automatically trigger a navigation event.)

WASA meets this criteria by not initiating a change of context without user confirmation.

### ✅ 3.2.2 On Input
The intent of this criterion is similar to 3.2.1: when a user changes a setting, it should not automatically apply. WASA passes this criterion by the exception that settings can automatically apply if the user is notified first: for example, users are advised that by changing the theme with one of the theme buttons, the colour scheme of the webpage will immediately change. This exception is described in technique G13.

Another approach adhering to the standard is technique G80, wherein the user could be provided with submission buttons on the Options card before applying changes. We opt not to do this so that the application can be easier to use for low-mobility users -- one button press is easier than two -- and so the application is easier to use for users with low technical skills (who may not understand they need to "submit" a settings change.)

### ✅ 3.2.6 Consistent Help
The intention of this criterion is for help mechanisms to appear in the same order regardless of the webpage the help mechanism is located on.

As an SPA, WASA is passes this criterion by default. The criterion specifically refers to the order in which data is serialized. Although a user could initiate a change in layout by triggering a CSS breakpoint or resizing the page, care has been taken that each section in WASA is essentially a self-contained card element appearing in the same order regardless of device.

### ✅  3.3.1 Error Identification
Input errors should be identified and described to the user in a text format suitable for mobile, desktop, and screen reader users. WASA fulfills this requirements by raising an alert dialog for invalid input errors.

### ✅ 3.3.2 Labels of Instructions
This criterion specifies that user input fields need to provide the user with labels or instructions. WASA achieves the criterion by providing labels and instructions for each input in the Options card and URL submission card.

### ❌ 3.3.7 Redundant Entry
This criterion specifies that accessible applications must provide previously entered input to the user, either by auto-population of the data or by making the data available for the user to select. An exception applies in to the URL submission field, since previously entered information for this field is not assumed to be valid.

The Options card contains several pertinent fields to meet this criterion. The application uses localStorage to remember which theme the user has selected in the past, but it does not remember content customization options. Therefore, this section has not been met until after those features are implemented and WASA can remember these selections between sessions.

* Requirements added to main requirements list.

### ✅ 4.1.2 Name, Role, Value
Semantic HTML should be used properly. Basically: don't use the wrong element for things.

## WCAG 2.2: Level AA Compliance
In addition to Level A compliance, compliance with all of the criteria in this section is sufficient to achieve Level AA WCAG compliance.

### ❌ 1.3.4 Orientation
WASA is responsive to different screen orientations for screens with 440px width or greater. However, it is desirable to accommodate screens as small as 320px wide, so this criteria should be revisited after WASA can do that.

* Requirement: WASA formatting is contained within the display window with consistent formatting for screens at least as wide as 320px.

### ❌ 1.3.5 Identify Input Purpose
More information required. This criterion should be revisited with screen readers in-mind.

### ✅ 1.4.3 Contrast (Minimum)
Regular-sized text must have a contrast of 4.5:1 for regular sized text and 3:1 for large text. This requirement applies to all WASA themes, so discussion is saved for the _Colour contrast for users with visual disabilities_ section on this page.

### 1.4.4 Resize Text
More information required.

### ⚠️ 1.4.5 Images of Text
We tie this criterion in with 1.1.1 for non-text content. WASA does not natively include any images of text, so the only source for images of text are from URLs submitted by users. Should these images include text, then WASA should either attach appropriate alt-text to the image, or omit the image if it is irrelevant to the webpage.

### ✅ 1.4.10 Reflow
This criterion is intended to reduce the amount of scrolling a user has to do in two-dimensions. WASA meets the requirement by providing all content in a vertical center column that adjusts to fit all content in one dimension (i.e. the user does not need to scroll left or right on the screen.)

### ✅ 1.4.11 Non-text Contrast
The criterion specifies that visual presentations must have a contrast of at least 3:1 against adjacent colours. This requirement especially relates to our Welcome, Options, and URL submission cards. It also impacts all four themes offered by WASA.

Like with criterion 1.4.3, we reserve discussion about these contrast requirements for the _Colour contrast for users with visual disabilities_ section further down on this page.

### ❌ 1.4.12 Text Spacing
More testing is required.

### ✅  1.4.13 Content on Hover or Focus
For content that becomes available by hovering, the content should be dismissible (the user can dismiss the additional content), hoverable (hovering over the additional content does not dismiss it), and persistent (the additional content remains until focus is removed).

This is pertinent to a CSS styling rule used by WASA to allow the user to underline hovered text in the dynamically generated article. This styling is is applied until the user moves their cursor off of the hovered text. This feature is not dismissible, but WASA still meets this criterion by an exception to the dismissible requirement that only content that obscures or replaces other content needs to be dismissible.

### ⛔ 2.4.5 Multiple Ways
Because WASA is an SPA, this is criterion is outside of scope. The purpose of this criterion is to provide multiple ways of locating a webpage within a set of webpages. Some common ways to meet this requirement are by providing a table of contents (technique 64), a site map (G63), or providing a search function (G161).

### ❌ 2.4.6 Headings and Labels
The intention of this criterion is that header and label elements on a webpage should be clearly named. An incidental advantage of using Angular is that to meet this requirement, it is sufficient to check that headers and labels are appropriately used within each component's HTML:
* ✅ App component: the app component is a redundant routing component that does not use any labels or headers.
* ✅ URL submission form component: the URL submission form has an h1 element marked "Submit your URL here" and a labeled input field for the user-supplied URL. The label reads: "Enter the URL of your inaccessible webpage here and we will fix the format for you!"
* ✅ Dynamic article component: the dynamic article component generates many different header tags depending on the scraped web content. The content of these headers depends on the article submitted by the user. An improvement made on this component is the addition of an h1 tag to name the entire section.
* ❌ Landing component: the landing component consists of three main cards with user-navigable content. Each card has a header defining a clear purpose of the card. The Options card is worth consideration because it contains multiple inputs and associated labels. These labels clearly define what each input does, but the radio buttons for content customization options require further explanation.

From these, the following requirements need fulfillment:
* ❌ Requirement: The options card must provide explanation for each content customization option. Each explanation must be accessible for screen readers and sighted users.
* ⛔ Requirement: WASA provides the user with an option to re-write headers in a declarative style.

### ✅ 2.4.7 Focus Visible
When an element receives keyboard focus, there should be an indictor. We generally let the browser handle this, but have added a button:focus css rule to add a bright yellow outline when buttons receive focus since the effect can be too subtle without it:
<p align="center"><img src="https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/1d1eaa48-51c0-497b-8b47-f103bcf8e04e"></p>

### ✅ 2.4.11 Focus Not Obscured (Minimum)
Elements with keyboard focus are not obscured by other content.

### ⛔ 2.5.7 Dragging Movements
WASA does not implement any function using dragging movements.

### ✅ 2.5.8 Target Size (Minimum)
Pointer input targets are at least 24px by 24px. This is true of all buttons and forms on the page.

### ✅ 3.1.2 Language of Parts
The language of the page is identified using the lang attribute of the html tag.

### ⛔ 3.2.3 Consistent Navigation
WASA is an SPA, so it is not possible for navigation links to change order on different parts of the site.

### ⛔ 3.2.4 Consistent Identification
WASA is an SPA, so it is not possible for elements to have inconsistent identification.

### ❌ 3.3.3 Error Suggestion
If an input error is detected, WASA should provide suggestions for fixing the input. WASA does this to some extent by telling the user why a provided URL is invalid, but we could improve on this by giving more specific feedback ("missing https," "too short," "blocked domain," etc.)

### ⛔ 3.3.4 Error Prevention (Legal, Financial, Data)
WASA does not handle legal, financial, or test data.

### ⛔ 3.3.8 Accessible Authentication (Minimum)
WASA does not require authentication to use it.

### ✅ 4.1.3 Status Messages
Status messages should be readable by screen readers. We use alerts for this because most screen readers know how to handle these events.

## WCAG 2.2: Level AAA Compliance

In addition to Level A and Level B compliance, compliance with all of the criteria in this section is sufficient to achieve Level AA WCAG compliance.

### 1.3.6 [Level AAA] Identify Purpose

Some AAA compliance criterion of future interest are detailed here, but as a general rule, AAA compliance is considered outside of scope for this project. This was a careful decision. Although some Level AAA criterion are worth noting anyway since they relate to core features of this project, many of these criteria relate to features WASA does not support (e.g. _1.4.7 Low or No Background Audio_, _2.2.5 Re-authenticating_). Some other requirements are not testable (e.g. _3.1.5 Reading Level_) or can be obtrusive outside of specific conditions (e.g. _3.1.3 Unusual Words_, _3.1.4 Pronunciation_).

With that being said: criteria which is directly related to WASA's core features are still listed here so that they can be considered for future iterations of the project. Explanations are provided for criterion WASA fulfills.

### 1.4.6 ✅  Contrast (Enhanced)
Regular-sized text must have a contrast of 7:1 for regular sized text and 4.5:1 for large text. See the colour section at the top of this page for details on how we meet this criteria for each theme. The short version: using smart, consistent font sizes for different text + background colours makes compliance much easier across all themes.

### Out of scope, related criteria (high intention to revisit)
* 1.4.8 Visual Presentation
* 1.4.9 Images of Text (No Exception)
* 2.1.3 Keyboard (No Exception)
* 2.2.3 No Timing
* 2.2.4 Interruptions
* 2.5.5 Section Headings
* 2.5.6 Concurrent Input Mechanisms
* 3.3.5 Help
* 3.1.3 Unusual Words
* 3.1.4 Abbreviations
* 3.1.5 Reading Level
* 3.1.6 Pronunciation

### Out of scope, unrelated criteria (low intention to revisit)
* 1.4.7 Low or No Background Audio
* 2.2.5 Re-authenticating
* 2.3.2 Three Flashes
* 2.3.3 Animation from Interactions
* 2.4.8 Location
* 2.4.9 Link Purpose (Link Only)
* 2.4.12 Focus Not Obscured (Enhanced)
* 2.4.13 Focus Appearance
* 3.2.5 Change on Request
* 3.3.6 Error Prevention (All)
* 3.3.9 Accessible Authentication (Enhanced)

# Citations

[1] https://www.w3.org/TR/WCAG22/

[2] https://www.a11yproject.com/checklist/

[3] https://webaim.org/

[4] https://developer.mozilla.org/en-US/docs/Web/Accessibility

[5] https://www.w3.org/WAI/WCAG21/Understanding/contrast-enhanced.html

[6] https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html

[7] https://davidmathlogic.com/colorblind/#%23D81B60-%231E88E5-%23FFC107-%23004D40

[8] https://webaim.org/techniques/fonts/

[9] https://brailleinstitute.org/freefont