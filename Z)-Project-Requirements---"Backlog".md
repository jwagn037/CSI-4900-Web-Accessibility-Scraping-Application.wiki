# Overview
This page serves as a living (actively updated) document for desired WASA features. This can also be thought of as a backlog.

We separate requirements into several categories:
* WAPI requirements: requirements that primarily affect the backend Flask "WASA API."
* WUI requirements: requirements that primary affect the frontend Angular "WASA UI (User Interface)."
* Accessibility requirements: accessibility requirements that do not neatly correspond to a specific WCAG 2.2 section, or that concern all WCAG compliance.
* WCAG level A requirements: requirements constructed from
* WCAG level AA requirements
* WCAG level AAA Requirements
* Stretch requirements: project "wants" that are currently outside of scope, but would be nice to have.

## How are requirements determined?
Requirements are the result of analysis in the previous sections:
* WAPI requirements -> Determined in [C) Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/C)-Backend:-Flask-Scraping-API)
* WUI requirements -> Determined in [D) Frontend: Angular User Interface](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/D)-Frontend:-Angular-User-Interface)
* WCAG level _ requirements -> Determined in [E) Frontend: WCAG Compliance and Accessibility](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/E)-Frontend:-WCAG-Compliance-and-Accessibility)
* Stretch requirements -> These are just fun ideas.

# WAPI requirements

| # | Complete? | Importance | Requirement                                                                                                             |
|---|-----------|------------|-------------------------------------------------------------------------------------------------------------------------|
| 1 | ✅         | High       | The WAPI (WASA API) shall use Flask on the backend to process requests from the frontend.                               |
| 2 | ❌         | High       | The WAPI is capable of scraping relevant textual content from a target URL.                                             |
| 3 | ✅         | High       | The WAPI displays scraped textual content to the user.                                                                  |
| 4 | ✅         | High       | The WAPI is capable of scraping relevant image content from a target URL.                                               |
| 5 | ✅         | High       | When the WAPI  scrapes a target URL, it preserves the original alt-text of a scraped image, if alt-text is availabale.  |
| 6 | ✅         | High       | For images where alt-text is available from the target URL, the WAPI includes the alt-text on those images.             |
| 7 | ✅         | High       | The WAPI preserves the order scraped content was originally serialized in on the target webpage.                        |
| 8 | ✅         | High       | The WAPI caches previous responses to reduce the number of requests made to a target URL's host.                        |
| 9 | ✅         | Low        | The WAPI is capable of automatically invalidating previously cached responses based on the age of the cached response.  |

# WUI requirements

| #  | Complete? | Importance | Requirement                                                                                                                                                                                                                     |
|----|-----------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 10 | ✅         | High       | The WUI (WASA User Interface) shall use Angular on the frontend to provide users with access to the application.                                                                                                                |
| 11 | ❌         | High       | WUI generated articles are accessible by screen reader.                                                                                                                                                                         |
| 12 | ✅         | Med        | The WUI provides users with a variety of themes.                                                                                                                                                                                |
| 13 | ✅         | Med        | If the user's system settings specify a lightness/darkness setting and the user has not overridden this setting by manually selecting another theme, the WUI automatically selects the corresponding lightness/darkness theme.  |
| 14 | ✅         | Med        | If the user has specified a theme in the past, then the WUI uses this theme automatically on future visits.                                                                                                                     |
| 15 | ❌         | Low        | The WUI provides users with feedback upon submitting a URL. This feedback works for users using a desktop, mobile, or screen reader device.                                                                                     |
| 16 | ✅         | High       | The WUI displays scraped text to the user.                                                                                                                                                                                      |
| 17 | ✅         | High       | The WUI displays scraped image to the user.                                                                                                                                                                                     |
| 18 | ❌         | High       | The WUI displays scraped image to the user alongside the original alt-text.                                                                                                                                                     |
| 19 | ❌         | Low        | The WUI provides users with a mechanism to return to previously requested URLs. This mechanism is usable on desktop, mobile, or screen reader.                                                                                  |
| 20 | ❌         | Low        | The WUI notifies the user if it was unsuccesful at scraping notable element on the webpage. For example, the WAPI does not scrape videos, but these are likely to contain notable content.                                      |
| 21 | ❌         | High       | The WUI can be viewed on devices with screens from 320px wide minimum to 2000px wide maximum without unintended side effects.                                                                                                   |
| 22 | ✅         | Med        | The WUI uses an accessible typeface designed for users with low vision.                                                                                                                                                         |

# Accessibility requirements

| #  | Complete? | Importance | Requirement                      |
|----|-----------|------------|----------------------------------|
| 23 | ❌         | High       | WASA is WCAG Leval A compliant.  |
| 24 | ❌         | High       | WASA is WCAG Leval AA compliant. |

# WCAG level A requirements

| Complete? | Importance | Requirement                                                                                                                                                                                                                                          | WCAG Section                                         |
|-----------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| ❌         | High       | The WAPI shall not return images without alt-text.                                                                                                                                                                                                   | 1.1.1 Non-text Content                               |
| ❌         | High       | The WUI provides explanations for what each content option radio button does. These explanations are visible to users on desktop, mobile, and screen reader devices.                                                                                 | 1.4.1 Use of Color                                   |
| ✅         | High       | WUI anchor tags have descriptive text informing the user what will occur by clicking on them.                                                                                                                                                        | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| ✅         | High       | The WUI welcome card has an anchor tag to jump to the URL submission card. The anchor tag is marked according to its purpose: "Click or tap here to try it."                                                                                         | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| ✅         | High       | The WUI generated article has an anchor tag allowing the user to return to the URL submission card from the bottom of the application. The anchor tag is marked according to its purpose: "Click or tap here to return to the URL submission field." | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| ✅         | High       | The WUI provides an Options card with a "Theme" subsection. Textual information is provided in the same subsection  on how to use buttons to change the application's theme.                                                                         | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| ✅         | High       | The WUI provides an Options card with a "Content Options" subsection. Textual information is provided in the same subsection  on how to use buttons and radio buttons to change how the dynamic article is generated.                                | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| ✅         | High       | The WUI provides a URL submission card ("form"). Textual information is provided in the same card providing clear information on how to submit a URL and what will happen once a user submits a URL.                                                 | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| ✅         | High       | WUI theme buttons have a description informing the user what will occur by clicking on them.                                                                                                                                                         | 1.4.1 Use of Color                                   |
| ✅         | High       | The WUI submission form provides clear textual information on how to submit a URL and what will happen once a user submits a URL.                                                                                                                    | 1.4.1 Use of Color                                   |
| ❌         | High       | The WUI is keyboard navigable before and after a user submits a valid URL.                                                                                                                                                                           | 2.1.1 Keyboard                                       |
| ❌         | High       | The WUI is keyboard navigable before and after a user submit an invalid URL.                                                                                                                                                                         | 2.1.1 Keyboard                                       |
| ❌         | High       | The WUI contains no "keyboard traps" as defined by WCAG 2.2 section 2.1.2.                                                                                                                                                                           | 2.1.2 No Keyboard Trap; 2.1.1 Keyboard               |
| ✅         | High       | The WUI does not implement any time limits on the user.                                                                                                                                                                                              | 2.2 Enough Time                                      |
| ❌         | High       | The WUI limits users to three theme switches per second.                                                                                                                                                                                             | 2.3.1 Three Flashes or Below Threshold               |
| ✅         | High       | The WUI provides the user with an anchor tag at the top of the page to skip to the URL submission form.                                                                                                                                              | 2.4.1 Bypass Blocks                                  |
| ✅         | High       | The WUI main landing page contains a title element at the top of the page specifying the purpose of the page.                                                                                                                                        | 2.4.2 Page Titled                                    |
| ✅         | High       | Interactable elements on the WUI do not trigger events on the down-event, as defined in WCAG 2.2 section 2.5.2.                                                                                                                                      | 2.5.2 Pointer Cancellation                           |
| ✅         | High       | The WUI identifies the language of the page using the lang attribute of the main html element.                                                                                                                                                       | 3.1.1 Language of Page                               |
| ✅         | High       | The WUI shall not trigger a change in context except when the user requests it.                                                                                                                                                                      | 3.2.1 On Focus                                       |
| ✅         | High       | The WUI shall not submit the URL submission form except when the user requests it.                                                                                                                                                                   | 3.2.2 On Input                                       |
| ✅         | High       | For repeated help sections of explanatory text, the WUI provides these sections in the same order for all pages.                                                                                                                                     | 3.2.6 Consistent Help                                |
| ❌         | High       | The WUI shall generate errors that are readable by screen readers.                                                                                                                                                                                   | 3.3.1 Error Identification                           |
| ❌         | High       | The WUI shall use alerts to notify the user of incorrect input.                                                                                                                                                                                      | 3.3.1 Error Identification                           |
| ❌         | High       | The WUI shall have instruction labels for the URL input card. The instruction must be readable for users on desktop, mobile, or screen reader devices.                                                                                               | 3.3.2 Labels of Instructions                         |
| ❌         | High       | When the user has selected a content customization option, the WUI shall pre-load this option on the user's future visits.                                                                                                                           | Redundant Entry                                      |

# WCAG level AA requirements
* Section under construction ...

# WCAG level AAA requirements
* Section under construction ...

# Stretch requirements
* Section under construction ...

# Known issues
* wasa_db_handler.py incorrectly saves images to the image_element table by saving an image's alt-text to the
* app.py has numerous JSON functions. Needs refactoring.
* As a stopgap, some of the JSON functions in app.py read alt-text from the caption field. This is undesirable because when wasa_db_handler is fixed to save images appropriately, this will break alt-text support.
