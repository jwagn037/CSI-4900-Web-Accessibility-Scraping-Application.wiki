# Overview
This page serves as a living (actively updated) document for desired WASA features. This can also be thought of as a backlog.

We separate requirements into the following categories:
* WUI requirements: requirements that primarily affect the WUI (WASA User Interface).
* WAPI requirements: requirements that primarily affect the backend WAPI (WASA API).
* Accessibility requirements: accessibility requirements that do not neatly correspond to a specific WCAG 2.2 success criterion.
* WCAG level A requirements: requirements constructed from a WCAG Level A criterion.
* WCAG level AA requirements: requirements constructed from a WCAG Level AA criterion.
* Stretch requirements: requirements which are outside of scope, but are worth mentioning anyway.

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
| 2 | ✅         | High       | The WAPI is capable of scraping relevant textual content from a target URL.                                             |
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
| 20 | ✅         | Low        | The WUI notifies the user if it was unsuccessful at scraping notable element on the webpage. For example, the WAPI does not scrape videos, but these are likely to contain notable content.                                      |
| 21 | ✅         | High       | The WUI can be viewed on devices with screens from 320px wide minimum to 2000px wide maximum without unintended side effects.                                                                                                   |
| 22 | ✅         | Med        | The WUI uses an accessible typeface designed for users with low vision.                                                                                                                                                         |

# Accessibility requirements

| #  | Complete? | Importance | Requirement                      |
|----|-----------|------------|----------------------------------|
| 23 | ✅         | High       | WASA is WCAG Leval A compliant.  |
| 24 | ✅         | High       | WASA is WCAG Leval AA compliant. |

# WCAG level A requirements

| #  | Complete? | Importance | Requirement                                                                                                                                                                                                                                          | WCAG Section                                         |
|----|-----------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| 24 | ✅         | High       | The WAPI shall not return images without alt-text.                                                                                                                                                                                                   | 1.1.1 Non-text Content                               |
| 25 | ✅         | High       | The WUI shall display alt-text alongside each image whenever alt-text is provided by the API.                                                                                                                                                        | 1.1.1 Non-text Content                               |
| 26 | ✅         | High       | The WUI provides explanations for what each content option radio button does. These explanations are visible to users on desktop, mobile, and screen reader devices.                                                                                 | 1.4.1 Use of Color                                   |
| 27 | ✅         | High       | WUI anchor tags have descriptive text informing the user what will occur by clicking on them.                                                                                                                                                        | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| 28 | ✅         | High       | The WUI welcome card has an anchor tag to jump to the URL submission card. The anchor tag is marked according to its purpose: "Click or tap here to try it."                                                                                         | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| 29 | ✅         | High       | The WUI generated article has an anchor tag allowing the user to return to the URL submission card from the bottom of the application. The anchor tag is marked according to its purpose: "Click or tap here to return to the URL submission field." | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| 30 | ✅         | High       | The WUI provides an Options card with a "Theme" subsection. Textual information is provided in the same subsection  on how to use buttons to change the application's theme.                                                                         | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| 31 | ✅         | High       | The WUI provides an Options card with a "Content Options" subsection. Textual information is provided in the same subsection  on how to use buttons and radio buttons to change how the dynamic article is generated.                                | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| 32 | ✅         | High       | The WUI provides a URL submission card ("form"). Textual information is provided in the same card providing clear information on how to submit a URL and what will happen once a user submits a URL.                                                 | 1.4.1 Use of Color; 2.4.4. Link Purpose (In Context) |
| 33 | ✅         | High       | WUI theme buttons have a description informing the user what will occur by clicking on them.                                                                                                                                                         | 1.4.1 Use of Color                                   |
| 34 | ✅         | High       | The WUI submission form provides clear textual information on how to submit a URL and what will happen once a user submits a URL.                                                                                                                    | 1.4.1 Use of Color                                   |
| 35 | ✅         | High       | The WUI uses tabindex to allow the user to navigate the page using a keyboard only, including explanatory text, the main input form, the generated article, and anchor tags.                                                                         | 2.1.1 Keyboard                                       |
| 36 | ✅         | High       | The WUI is keyboard navigable before and after a user submit an invalid URL.                                                                                                                                                                         | 2.1.1 Keyboard                                       |
| 37 | ✅         | High       | The WUI contains no "keyboard traps" as defined by WCAG 2.2 section 2.1.2.                                                                                                                                                                           | 2.1.2 No Keyboard Trap; 2.1.1 Keyboard               |
| 38 | ✅         | High       | The WUI does not implement any time limits on the user.                                                                                                                                                                                              | 2.2 Enough Time                                      |
| 39 | ✅         | High       | The WUI provides the user with an anchor tag at the top of the page to skip to the URL submission form.                                                                                                                                              | 2.4.1 Bypass Blocks                                  |
| 40 | ✅         | High       | The WUI main landing page contains a title element at the top of the page specifying the purpose of the page.                                                                                                                                        | 2.4.2 Page Titled                                    |
| 41 | ✅         | High       | Interactable elements on the WUI do not trigger events on the down-event, as defined in WCAG 2.2 section 2.5.2.                                                                                                                                      | 2.5.2 Pointer Cancellation                           |
| 42 | ✅         | High       | The WUI identifies the language of the page using the lang attribute of the main html element.                                                                                                                                                       | 3.1.1 Language of Page                               |
| 43 | ✅         | High       | The WUI shall not trigger a change in context except when the user requests it.                                                                                                                                                                      | 3.2.1 On Focus                                       |
| 44 | ✅         | High       | The WUI shall not submit the URL submission form except when the user requests it.                                                                                                                                                                   | 3.2.2 On Input                                       |
| 45 | ✅         | High       | For repeated help sections of explanatory text, the WUI provides these sections in the same order for all pages.                                                                                                                                     | 3.2.6 Consistent Help                                |
| 46 | ✅         | High       | The WUI shall generate errors that are readable by screen readers.                                                                                                                                                                                   | 3.3.1 Error Identification                           |
| 47 | ✅         | High       | The WUI shall use alerts to notify the user of incorrect input.                                                                                                                                                                                      | 3.3.1 Error Identification                           |
| 48 | ✅         | High       | The WUI shall have instruction labels for the URL input card. The instruction must be readable for users on desktop, mobile, or screen reader devices.                                                                                               | 3.3.2 Labels of Instructions                         |
| 49 | ✅         | High       | When the user has selected a content customization option, the WUI shall pre-load this option on the user's future visits.                                                                                                                           | Redundant Entry                                      |


# WCAG level AA requirements

| #  | Complete? | Importance | Requirement                                                                                                                  | WCAG Section                 |
|----|-----------|------------|------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| 50 | ✅         | High       | WASA properly displays content for devices with screens between 360px and 1920px wide.                                       | 1.3.4 Orientation            |
| 51 | ✅         | High       | The WUI provides a mechanism for screen readers to programmatically determine the purpose of the URL field.                  | 1.3.5 Identify Input Purpose |
| 52 | ✅         | High       | Regular-sized text has a contrast of 4.5:1 with its background.                                                              | 1.4.3 Contrast (Minimum)     |
| 53 | ✅         | High       | Large-sized text has a contrast of 3:1 with its background.                                                                  | 1.4.3 Contrast (Minimum)     |
| 54 | ✅         | High       | The WUI allows users to resize text without assistive technology up to 200 percent without loss of content or functionality. | 1.4.4 Resize Text            |
| 55 | ✅         | High       | WUI headers are clearly named.                                                                                               | 2.4.6 Headings and Labels    |
| 56 | ✅         | High       | WUI labels are clearly named.                                                                                                | 2.4.6 Headings and Labels    |
| 57 | ✅         | High       | The WUI can handle URLs missing "https://" at the beginning of the provided URL                                              | 3.3.3 Error Suggestions      |
| 58 | ✅         | High       | The WUI tells the user when they have provided an empty URL.                                                                 | 3.3.3 Error Suggestions      |
| 59 | ✅         | High       | The WUI tells the user when they have provided an unreachable URL.                                                           | 3.3.3 Error Suggestions      |


# Stretch requirements
| #  | Complete? | Importance | Requirement                                                                                                                         |
|----|-----------|------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 52 | ❌         | Low        | The WAPI consults a list of blocked domains (the "blocklist") before making a query to the target URL.                              |
| 53 | ❌         | Low        | The WAPI provides an admin panel ("WASAAP") for viewing request records.                                                            |
| 54 | ❌         | Low        | WASAAP provides a GUI for shallow delete options on specific webpages stored in the cache.                                          |
| 55 | ❌         | Low        | WASAAP provides a GUI for deep delete options on specific webpages stored in the cache.                                             |
| 56 | ❌         | Low        | WASAAP provides a GUI for deleting all items stored in the cache.                                                                   |
| 57 | ❌         | Low        | WASAAP provides a GUI for modifying the domains the WAPI is never allowed to scrape, i.e. the "blocklist."                          |
| 58 | ❌         | Low        | WASAAP provides graphs displaying the number of requests made over time, including available data on what type of request was made. |
| 59 | ✅         | Low        | The WAPI provides standard error messages to the requester in the form of a JSON response.                                          |

