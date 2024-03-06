# Description
The frontend UI (User Interface) is an SPA (Single Page Application) capable of receiving a target URL from the user, querying the Flask web scraping API for a JSON representation of that webpage, and building an accessible version of the webpage from the provided JSON displayed on the user's browser.

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/97ae9990-3f36-48be-8664-a3339e2dae8f)

## Frontend frameworks

Angular was selected as the frontend framework for this project with plain Bootstrap styling. Atkinson Hyperlegible was provided by the Braille Institute as a typeface intended to support improved readability for users with low vision.

Angular was selected to support this project because it is a well-defined, well-supported framework, with an active development team continually improving it (i.e. it is unlikely to become "abandonware.") Second to that, I had some experience working with Angular and Bootstrap already.

Given that the rest of this project is set up to be highly modular (frontend vs. backend; Angular's component-driven architecture), there is an argument to be made that a "utility-first" CSS framework such as Tailwind CSS should be used since it is easier to scale. However, I reject the notion that scalability is a primary concern for this specific project. Accessibility software becomes _less_ useful to users with low technical ability when it is allowed to grow too far beyond solving a handful of well-defined use cases. Moreover, Tailwind CSS's main advantage of working on small teams is moot since there is only one developer working on this project.

Paired with some features in Angular, Bootstrap's pre-built components also allowed for rapidly building a component for dynamically generating accessible articles from some provided JSON. With minimal to no work on the frontend of the application, the backend can be refined as a lone module, as was intended from the onset of the project.

## Angular architecture
In summary, the Angular SPA consists of four components:
* App: the root component responsible for routing between components.
* Landing: a simple landing page consisting of the components UrlSubmission and DynamicArticle.
* UrlSubmissionForm: used for getting target URLs from the user and querying the Flask API for the resultant JSON described in [Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/Flask-Scraping-API).
* DynamicArticle: for dynamically generating accessible articles from JSON retrieved by UrlSubmissionForm.

In addition, two service classes exist to facilitate different operations by UrlSubmissionForm and DynamicArticle:
* HandleUrlService: handles click events on the submission form by checking that the URL is valid. Sometimes we repeat ourselves elsewhere for simple URL checks, but alerts are made solely through this service to avoid duplication.
* ConfigService: handles (1) communication between the Angular application and the Flask API by by making GET requests in the appropriate format to receive JSON, and (2) passing of data between UrlSubmissionForm and DynamicArticle. This is a shared singleton service; queries by UrlSubmissionForm update the service's internal state to store the JSON returned by the last Flask API request and DynamicArticle subscribes to the service to get the stored JSON. This JSON is used by DynamicArticle to build its HTML on the SPA.

# Accessibility
## WCAG 2.2

WCAG (Web Content Accessibility Guidelines) 2.2 is the current "stable" version of the WCAG standard [1]. These sections contain checklists demonstrating how WASA complies with these accessibility standards. Each section corresponds to a WCAG 2.2 section, organized in the order they appear in the guideline and grouped in order of A, AA, and AAA compliance.

### Icon legend
* ⚠️ The requirement is "met" in the sense that it is outside of the scope of WASA.
* ✅ The requirement is within scope and met by WASA.
* ❌ The requirement is within scope and is not met by WASA.

## WCAG 2.2: Level A Compliance

Compliance with all of the crtieria in this section is sufficient to achieve Level A WCAG compliance.

### ❌ 1.1.1 Non-text Content
> Non-text content that is presented to the user has a text alternative that serves the equivalent purpose, with some exceptions.

Images returned by WASA are not always compliant with this section. Some requirements stemming from this:
* ❌ WASA only returns images with alt-text.
* ❌ When the user requests all relevant images, WASA generates alt-text for relevant images that do not already have scraped alt-text.

### ⚠️ 1.2: Time-based media
This section pertains to audiovisual content. WASA does not support audiovisual media, and is thus compliant with the entire section.

### ❌ 1.3.1 Info and Relationships
More information is required.

### ❌ 1.3.2 Meaningful Sequence
More information is required.

### ❌ 1.3.3 Sensory Characteristics
More information is required.

### ❌ 1.4.1 Use of Color
Accessible webpages should not solely rely on shape, colour, or other graphical information to convey information. Neither should applications solely rely on graphical information to provide instructions to the user.

WASA has four components with user-interactable content: a Welcome card, an Options card a URL submission card, and finally, the dynamically generated article. We describe here how each of these components meets or fails this requirement:
* ✅ The Welcome card has an anchor tag to jump to the URL submission card. The anchor tag is marked according to its purpose: "Click or tap here to try it."
* ✅ The generated article has a stylistically identical anchor tag allowing the user to return to the URL submission card from the bottom of the application. The text conveys the purpose of the anchor tag: "Click or tap here to return to the URL submission field."
* ✅ The Options card provides textual information in the "Themes" subsection on how to use buttons to change the application's theme.
* ✅ The Options card provides textual information in the "Content Options" subsection on how to use radio buttons to change how the dynamic article is generated.
* ❌ The Options card does not provide adequate information on what each content option does.
* ✅ The URL submission card provides clear textual information on how to submit a URL and what will happen once a user submits a URL.

### ⚠️ 1.4.2 Audio Control
WASA does not support audio content.

### ❌ 2.1.1 Keyboard
* Requirement: WASA must be keyboard navigable before a user submits a URL.
* Requirement: WASA must be keyboard navigable after a user submits an invalid URL.
* Requirement: WASA must be keyboard navigable after a user submits a valid URL.

### ❌ 2.1.2 No Keyboard Trap
This is considered failed until WASA is tested for section 2.1.1. These issues clear themselves up at the same time.

* WASA must contain no "keyboard traps"

### ⚠️ 2.2 Enough Time 
The section pertains to timed content. WASA does not implement any kind of time limits on the user, excepting emergent interruptions (in the form of an alert) for invalid URLs. Thus, this section is considered out-of-scope.

### ❌ 2.3.1 Three Flashes of Below Threshold 
Accessible webpages should not contain flashing content that flashes more than three times in one second. WASA does not inherently contain flashing content, but could fail this criteria if the user switched between themes more than three times in one second.

WASA passing criteria:
* ❌ WASA blocks theme switches to once per second. 

### ✅ 2.4.1 Bypass Blocks 

WASA is a single page application. Using technique G1, WASA meets this criterion by providing the user with an anchor tag linked to the URL submission form.

### ✅ 2.4.2 Page Titled

WASA provides a title at the top of the Landing component, which is the main component of the single page application. This is sufficient to meet this criterion by technique G88.

### ❌ 2.4.3 Focus Order
More information is required.

### ✅ 2.4.4 [Level A] Link Purpose (In Context)

WASA has two links, both of which bring the user to the URL submission field. These links provide text that describe the purpose of the link. This is sufficient to meet this criterion by technique G91.

### ❌ 2.5.1 Pointer Gestures
More information is required.

### ✅ 2.5.2 [Level A] Pointer Cancellation

The purpose of this criterion is to provide users operating an application with a "single pointer" (such as clicking with a mouse or tapping a screen with a finger) the operating is reversible. In particular, functionality operated with a single pointer must meet one of the following criteria: (1) it is not executed on a down-event, (2) an abort or undo operation is provided, (3) the up-event reverses the outcome of the previous down-event, (4) completing the function of the down-event is essential.

WASA fulfills this requirement by not executing anything on a down-event until after an up-event occurs within the trigger area. This is standard functionality of the buttons and radio buttons provided in the Options card and the URL submission card.

### ❌ 2.5.3 Label in Name
More information is required.

### ❌ 2.5.4 Motion Actuation
More information is required.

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

### ❌ 3.3.1 Error Identification

This criterion specifies that input errors must be identified and described to the user in text. Currently, the application passes this criterion using an alert. However, this section is marked with a warning sign so that it can be revisited in the future since (1) our method for alerting errors is subject to change, (2) our error identification might be inaccessible for screen readers.

### ❌ 3.3.2 Labels of Instructions

This criterion specifies that user input fields need to provide the user with labels or instructions. WASA achieves the criterion by providing labels and instructions for each input in the Options card and URL submission card, but this section is marked with a warning sign so that it can be revisited after extending better support for screen readers.

### ❌ 3.3.7 Redundant Entry

This criterion specifies that accessible applications must provide previously entered input to the user, either by auto-population of the data or by making the data available for the user to select. An exception applies in our case to the URL submission field, since previously entered information for this field is not assumed to be valid.

The Options card contains several pertinent fields to meet this criterion. The application uses localStorage to remember which theme the user has selected in the past, but it does not remember content customization options. Therefore, this section has not been met until after those features are implemented and WASA can remember these selections between sessions.

### ❌ 4.1.2 Name, Role, Value

More information is required.

## WCAG 2.2: Level AA Compliance

In addition to Level A compliance, compliance with all of the criteria in this section is sufficient to achieve Level AA WCAG compliance.

### 1.3.4 [Level AA] Orientation

### 1.3.5 [Level AA] Identify Input Purpose

### 1.4.3 [Level AA] Contrast (Minimum)

### 1.4.4 [Level AA] Resize Text

### 1.4.5 [Level AA] Images of Text

### 1.4.10 [Level AA] Reflow

### 1.4.11 [Level AA] Non-text Contrast

### 1.4.12 [Level AA] Text Spacing

### 1.4.13 [Level AA] Content on Hover or Focus

### 2.4.5 [Level AA] Multiple Ways

### 2.4.6 [Level AA] Headings and Labels

### 2.4.7 [Level AA] Focus Visible

### 2.4.11 [Level AA] Focus Not Obscured (Minimum)

### 2.5.7 [Level AA] Dragging Movements

### 2.5.8 [Level AA] Target Size (Minimum)

### 3.1.2 [Level AA] Language of Parts

### 3.2.3 [Level AA] Consistent Navigation

### 3.2.4 [Level AA] Consistent Identification

### 3.3.3 [Level AA] Error Suggestion

### 3.3.4 [Level AA] Error Prevention (Legal, Financial, Data)

### 3.3.8 [Level AA] Accessible Authentication (Minimum)

### 4.1.3 [Level AA] Status Messages

## WCAG 2.2: Level AAA Compliance

In addition to Level A and Level B compliance, compliance with all of the criteria in this section is sufficient to achieve Level AA WCAG compliance.

### 1.3.6 [Level AAA] Identify Purpose

### 1.4.6 [Level AAA] Contrast (Enhanced)

### 1.4.7 [Level AAA] Low or No Background Audio

### 1.4.8 [Level AAA] Visual Presentation

### 1.4.9 [Level AAA] Images of Text (No Exception)

### 2.1.3 [Level AAA] Keyboard (No Exception)

### 2.2.3 [Level AAA] No Timing

### 2.2.4 [Level AAA] Interruptions

### 2.2.5 [Level AAA] Re-authenticating

### 2.2.6 [Level AAA] Timeouts

### 2.3.2 [Level AAA] Three Flashes

### 2.3.3 [Level AAA] Animation from Interactions

### 2.4.8 [Level AAA] Location

### 2.4.9 [Level AAA] Link Purpose (Link Only)

### 2.4.12 [Level AAA] Focus Not Obscured (Enhanced)

### 2.4.13 [Level AAA] Focus Appearance

### 2.5.5 [Level AAA] Section Headings

### 2.5.6 [Level AAA] Concurrent Input Mechanisms

### 3.1.3 [Level AAA] Unusual Words

### 3.1.4 [Level AAA] Pronunciation

### 3.1.5 [Level AAA] Reading Level

### 3.1.6 [Level AAA] Pronunciation

### 3.2.5 [Level AAA] Change on Request

### 3.3.5 [Level AAA] Help

### 3.3.6 [Level AAA] Error Prevention (All)

### 3.3.9 [Level AAA] Accessible Authentication (Enhanced)

## Accessibility beyond WCAG

### Font
Atkinson Hyperlegible is a typeface released by the Braille Institute, a non-profit providing free services for improving the lives of those experiencing vision loss. In the following graphic, the Braille institute demonstrates how a user with high vs. low vision would see the font on a webpage:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/ede237c3-fd7d-473a-bd4b-d78ee3ad289d)

(image from [1])

This typeface was selected because it was designed for users with low vision, incorporating recognizable footprints, differentiated letterforms, unambiguous characters, in addition to other techniques [2].

### Colour contrast for users with visual disabilities
Each WASA theme is comprised of specialized CSS classes for styling primary, secondary, accent, and highlight. These are each associated with a main background colour and whichever text colour is most appropriate (white or black) to maximize colour contrast:
> ❌ We need a table here showing off all of the colours used in WASA. TODO, because these are not finalized.

To meet WCAG AAA compliance, all text must have a contrast of 5:1 or greater with its background colour for large text, and 7:1 or greater for all other text. We exceed these ratios for every text + background colour combination in all of our themes:
> ❌ We need a table here to show all of the colour contrast scores for text + background colour and how we obtained them.

One area where we exceed the WCAG AAA standard is by ensuring that there is also high colour contrast for shapes on the page. For example, textboxes, buttons, and text containers also have a contrast exceeding 5:1 so users with some visual impairment have an easier time seeing these shapes:
> ❌ We need a table showing the contrast score of these elements.

### Colour considerations for users with colour blindness
> ❌ todo -- this has special considerations and might necessitate its own theming options [3]

# Citations

[1] https://www.w3.org/TR/WCAG22/

[2] https://brailleinstitute.org/freefont (Accessed 29 January 2024)

[3] https://www.accessibilitychecker.org/blog/color-blind-accessibility/ (Accessed 19 February 2024)