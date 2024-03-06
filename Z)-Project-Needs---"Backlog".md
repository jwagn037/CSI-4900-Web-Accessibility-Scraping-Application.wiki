This page serves as a living (actively updated) document for desired WASA features. For features that are hard to describe as requirements, we also use user stories to describe what the user sees.

# Requirements

## Technical requirements
WASA is a technical project requiring advanced software engineering techniques. Some of these include web scraping and website design. Every other aspect of this project relies on providing a service that works properly.

Features in this section are for those concerning the core function of WASA. These features need to be specific, concerning the technology used for the project.

* ✅ WASA must be capable of scraping relevant textual content from a target URL.

* ✅ WASA must display scraped textual content to the user.

* ✅ WASA must cache previously parsed requests in a format that can be returned upon future requests for the same URL.

* ❌ The WASA cache must invalidate old cached responses based on the age of the old cache.

* ✅ WASA must be capable of scraping relevant images from a target URL.

* ✅ WASA must display scraped images to the user.

* ❌ WASA must include relevant alt-text for displayed images.

## Core accessibility requirements
For the purpose of this section, the A11y ("Accessibility") Project provides a useful checklist for WCAG success criterion [1].

Features listed here here are for well-defined accessibility requirements. These are considered core features because they are well defined in the WCAG and are less likely to accidentally hinder accessibility than novel accessibility features can be.

* ❌ WASA is WCAG AA compliant.

* ❌ WASA is WCAG AAA compliant for all _possible _criteria. For example, video content is outside of project scope, so WCAG AAA video captioning criteria is irrelevant. However, WCAG colour contrast criteria are pertinent through the project, so these parts must be WCAG AAA compliant.

* ❌ WASA produces articles that can be read by a screen reader.

* ✅ WASA provides users with a way to change the theme of the application.

* ❌ WASA provides users with a way to see which theme is selected.

* ❌ WASA provides users with a way to change font size.

* ❌ WASA can be used using a keyboard only.

* ❌ WASA provides alt-text for scraped images.

* ❌ All WASA themes pass a colour blindness report.

* ❌ All WASA themes colour contrast is WCAG AAA compliant for text.

* ❌ All WASA themes colour contrast exceed WCAG AAA compliance for contrast between shapes, in particular, between containers and their parents' background colour.

* ✅  WASA provides users with instructions conveyed through text.

* ❌ WASA provides users with instructions accessible by screen readers.

## Accessibility "nice to haves"
WASA aspires to meet WCAG AA/AAA compliance by providing users with extra accessibility features, in particular, for sight, dexterity, and memory disabilities.

Features listed in this section are for ideas that are harder to implement, in the sense that they are less testable and more prone to failure as a result. These can be thought of as exploratory accessibility features which would need refinement over the course of WASA's life.

* ❌ When a user requests "enhanced alt-text," WASA shall evaluate the alt-text from scraped images and replace it with computer-generated alt-text if computer-generated alt-text has a higher score.
> A commercial product for writing alt-text might be most appropriate. The [Google Cloud Vision API](https://cloud.google.com/vision?hl=en) is one option. Another competitor is [Azure AI Vision](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-describing-images). There are some specific tools for this task, but they look like wrapper apps for the "big dogs" in AI.

* ❌ WASA provides users with a built-in screen reader.

* ❌ Accessibility features that are not described in WCAG do not interfere with common accessibility tools the user might already be using. For example: a built-in screen reader function must not interfere with the proper functionality of a user's screen reader used to access WASA.

## Other "nice to haves"
Features in this section are those that impact the feel of the application, but are not vital for its technical effectiveness (e.g. functional performance metrics) or accessibility.

* ❌ WASA provides users with visual feedback when they submit a URL.

* ❌ WASA provides users with visual disabilities with accessible feedback when they submit a URL.

* ✅ Provide users with some way of saving their accessibility preferences. This is implemented as a theme switcher.

* ✅  Automatically use light mode or dark mode depending on the user's system settings.

* ✅  If a user has selected a theme in the past, automatically use this theme in the future when the user visits WASA.

* ❌ Provide users with some way of returning to a previously visited target URL.

* ❌ For "notable" elements that WASA cannot scrape, detect that this has occurred and notify the user. For example, videos are outside of the scope of WASA. An element is "notable" if it is likely to provide considerable information in the original article but cannot be displayed in the generated article.

## User Interface requirements

* ❌ WASA formatting responds to small viewport devices such as mobile phones.

* ✅  WASA formatting responds to medium viewport devices such as mobile phones.

* ✅ WASA formatting responds to large viewport devices such as mobile phones.

# Low-priority items

This section is for specific concerns that are arguably outside of the scope of the project, but would also be nice if I have the time.

## Admin Panel
* ❌ WASA provides an admin panel.

* ❌ The WASA admin panel (WASAAP) provides a GUI for shallow delete and deep delete operations on specific stored webpages.

* ❌ WASAAP provides a GUI for modifying the allow list.

* ❌ WASAAP provides a GUI for modifying the blocklist list.

* ❌ WASAAP provides a GUI for modifying the adserver list.

## Miscellaneous tasks

* ❌ Incorporate a block list to the Flask API to disallow requests to webpage on the block list.

* ❌ Incorporate an allow list to the Flask API to allow requests to webpages on the allow list.
> WASA includes a module for loading an adserver list, blocklist, and allowlist from memory. Incorporating these into the rest of the application is trivial, but low concern.

* ❌ Incorporate usage statistics on which websites users are querying, including date accessed and some visualization of the data. This could be generated as a report from the API, or it could exist in some port of administrator panel.

* ❌ Incorporate some error JSON templates into the Flask backend for error responses. These are default responses for malformed requests, requests to blocked domains, etc.

* ❓ How should WASA be tested for accessibility?

* ❓ How should WASA code be tested using unit tests?

* ❓ How should the Flask API be tested?
> Current testing has been "ad hoc" using Insomnia.

* ❓ What information should WASA cache about users? How are users informed about this so that they know what happens with their data?
> ❗ This has regulatory implications e.g. with GDPR compliance for European users.
> ✅ The WASA cache does not collect data on users. It does collect basic usage statistics: in particular, which websites were requested and when these websites were requested.

* ❓ Is there a best practice for insulating users from data collected by WASA? For example, it may be necessary to cache webpages users visit. What user data SHOULD WASA save, and what SHOULD it NOT save?
> ❗ See "requirement" above.

❓ Many features so far are focused on just vision impairment. Are there features that could help other users?
> There must be existing literature on this.

# References

[1] https://www.a11yproject.com/checklist/ (Accessed 12 February 2024)
