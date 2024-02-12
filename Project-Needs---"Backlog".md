This page serves as a living (actively updated) document for desired WASA features. These sections are _loosely _listed by order of importance to the project.

# Core technical features
WASA is a technical project requiring advanced software engineering techniques, including web scraping and web design. Literally every other aspect of the project depends on providing a service that works as it should.

Features in this section are for those concerning the core function of WASA. These features should be specific, they should concern technology used for the project

* WASA must be capable of scraping relevant images from a target URL, displaying these pictures back to the user.

# Core accessibility features
WASA strives to meet WCAG compliance. There is no perfect requirement for this, and yet it is at the core of the project. The A11y ("Accessibility") Project provides a useful checklist for WCAG success criterion [1]. By the end of the project, the goal is to meet as many of these as possible, with a retrospective analysis of what criteria WASA meets, exceeds, or falls short of.

Features listed here here are for well-defined accessibility features (WCAG compliance and accessibility widgets). These are considered core features because they are less likely to hinder accessibility than novel accessibility features.

* Provide users with an accessibility widget to change color scheme and font size.

# Accessibility "nice to haves"
The WASA "proof of concept" that retrieves relevant text improves on some inaccessible websites that have poor color contrast, small text sizing, or some other design decision hindering accessible users. We have also enumerated how there exist many "tried and true" features for accessibility.

Features listed in this section are for ideas that are harder to implement, in the sense that they are less testable and more prone to failure as a result. These can be thought of as exploratory accessibility features which would need refinement over the course of WASA's life.

* For images scraped by WASA, identifies alt-text and evaluate whether the alt-text is "good" according to accessibility best-practice. For images that should have alt-text, replace the alt-text with something better if the alt text is bad.
> A COTS product for writing alt-text might be most appropriate. The [Google Cloud Vision API](https://cloud.google.com/vision?hl=en) is one option. Another competitor is [Azure AI Vision](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-describing-images). There are some specific tools for this task, but they look like wrapper apps for the "big dogs" in AI.

* Provide a built-in screen reader.

# Other "nice to haves"
Features in this section are those that impact the feel of the application, but are not vital for its technical effectiveness (e.g. functional performance metrics) or accessibility.

* Provide users with some feedback when they submit a URL.

* Provide users with some way of saving their accessibility preferences.

* Provide users with some way of returning to a previously visited target URL.

* For content that is relevant but impossible for WASA to scrape, notify the user that this has occurred. For example, videos are outside of the scope of WASA.

# Testing, privacy, and other concerns

This section is for specific concerns that are outside of the technical/accessibility scope of the project.

* Incorporate an allow list/block list to the Flask API to prevent requests to bad webpages (and to optionally always allow requests to some known safe webpages).

* Incorporate some error JSON templates into the Flask backend for error responses. These are default responses for malformed requests, requests to blocked domains, etc.

* How should WASA be tested for accessibility?

* How should WASA code be tested using unit tests?

* How should the Flask API be tested?

* What information does WASA cache about users? How are users informed about this so that they know what happens with their data?

* Is there a best practice for insulating users from data collected by WASA? For example, it may be necessary to cache webpages users visit. What user data SHOULD WASA save, and what SHOULD it NOT save?

* Many features so far are focused on just vision impairment. Are there features that could help other users? There must be existing literature on this.

# References

[1] https://www.a11yproject.com/checklist/ (Accessed 12 February 2024)
