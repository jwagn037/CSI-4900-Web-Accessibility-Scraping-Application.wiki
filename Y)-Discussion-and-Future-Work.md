# Discussion and Future Work

Some concepts explored over the course of this project included:
* Effectively interfacing between frontend/backend systems.
* Building an API capable of servicing complex requests and handling invalid requests.
* Building a module capable of handling API/Database queries.
* Accessibility compliance, especially WCAG 2.2 compliance.
* Using Angular, TailwindCSS, Flask, Trafilatura, Azure Vision API, and Postgres to build a cohesive web application.
* General web development tasks, such as version control and design.

WASA provides a strong "proof of concept" for practitioners designing similar accessibility systems related to scraping data from the internet, WCAG 2.2 compliance, and single page web application development.

One problem which stands out at the end of this project is that WASA's main scraper module is not robust enough to service every type of website. Although WASA performs well on single-column webpages, it leaves the user frustrated when WASA fails to parse complex webpages containing multi-column layouts. Indeed, the websites WASA is most successful at parsing are websites which are already WCAG compliant.

Part of this problem could be mitigated by redefining this project to encompass a smaller, more manageable scope. Instead of promising to parse _any_ website, WASA might be improved by reimagining it as an accessible newsfeed that only provides content from a small number of popular websites. Adopting a smaller scope could allow developers to fine-tune a scraper which captures webpage content with minimal noise, using whichever methods work best for those particular webpages.

As-is, WASA is reliant on the Trafilatura Python library to perform general content extraction. This is not to say that Trafilatura is poorly designed (it is a fantastic tool), but rather a comment that the task of scraping _any_ arbitrary website without including noise is Sisyphean. Even the best designed tools today seem incapable of extracting relevant content, without including noise, consistently, across any arbitrary website formatting.

The tools chosen for this project were appropriate for the work performed. Flask was an especially good choice for building a highly customizable API, considering that the API successfully interfaced with clients, a number of arbitrary Python libraries, a Postgres database, and finally an Azure Vision API endpoint. The "next step" in this project might be properly deploying these tools on the internet so that users could try the tool for themselves, but this is outside of the scope of the project.

Another disadvantage of this project is that no real users got a chance to try it and give use feedback. We considered using user personas and user stories in lieu of real user experiences (these are included in the appendix at [Z) APPENDIX: Accessibility Personas and User Stories](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/Z)-APPENDIX:-Accessibility-Personas-and-User-Stories)), but this idea was abandoned in lieu of real-world data to build these personas and user stories from. There is no replacement for this type of feedback. Worse, by fabricating stories we might incidentally re-confirm pre-existing biases on behalf of the developers of this project.

For developers seeking ideas, another interesting approach not taken here would be to use some WCAG Level AAA compliance criterion as the starting point for designing software. Some of these criterion are included in the standard as aspirational criterion (which would not be reasonable to expect most developers to fulfill) or which fulfill specific accessibility use cases. For example, _3.3.9 Accessible Authentication (Enhanced) (AAA)_ could form the bass of a project for providing accessible user authentication; _2.5.6 Concurrent Input Mechanisms_ could form the basis of a project that helps users customize how websites take inputs, or _3.1.5 Reading Level_ could form the basis of a project that helps users customize the reading level of different websites on the internet.