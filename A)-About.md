# About
WASA (Web Accessibility Scraping Application) is a CSI 4900 honours project at the University of Ottawa, completed in the Winter 2024 term by Jared Wagner (student) under the kind supervision of Dr. Stéphane Sotèg Somé.

Web accessibility is a critical element of modern web design. Think for a moment about how the internet might have helped you today. You may have ordered lunch, messaged a friend, checked for a package, completed researched, or otherwise accessed many more online amenities which exist to make your life easier. Most people can probably think of at least one way the internet helps them on a day-to-day basis.

Some of these activities are conveniences, and some are essential to how we live. Think about just these essential applications, such as a banking website, a health monitoring app, or an app used to monitor your sleeping infant. Are these applications accessible? Could a person with a vision disability, cognitive disability, or some other disability use these applications? Or, would they require assistance from an abled person? 

Perhaps you yourself live with a disability. In that case, there is a good chance you are already thinking of an exact application and its frustrating "quirks" that make it difficult or almost impossible to use effectively.

Whereas most internet users do not need to worry about how they access the internet, users with disabilities represent a significant portion of the population who are dependent on accessible design to get around the web. Poorly designed websites might be frustrating to use at best. At worst, they might be completely unusable, meaning users with disabilities cannot use these applications at all.

The crux of the problem is this: although practitioners today usually have some familiarity with accessible design concepts, there are still an uncountable number of inaccessible web applications in common usage. The reasons for this are complicated. Many web applications predate today's commonly recognized accessibility standards, in which case they are unlikely to be updated to meet accessibility standards. Another component to consider is that this problem may also endemic to web development itself. Whenever there is pressure to "get to market" fastest, practitioners might feel obligated to push inaccessible applications out into the wild internet before these applications can be properly vetted for accessibility compliance regardless of their accessibility knowledge.

WASA is a tool to provide some baseline access to inaccessible applications. Users are provided with a simple interface to submit URLs to inaccessible websites. The target website is scraped by WASA for relevant text and image content and displayed back to the user in a WCAG (Web Content Accessibility Guidelines) Level AA compliant format. 

To be clear, this is not a replacement for accessible design. No application can magically transform every inaccessible article into an accessible one. However, this project does provide these users with a bandage for what could otherwise be a bleeding wound (or in less dramatic terms: the possibility of accessing a wider array or web content).

Language used herein follows guidance from the Government of Canada's *A Way with Words and Images* guide for the portrayal of people with disabilities [1].

# Background
As of the latest Canada Survey of Disability collected in 2022 by Statistics Canada [1], 27% of Canadians aged 15 or older report having some form of disability. The single largest cohort of people with disabilities identified by the report were seniors aged 65 or older, of which 40.4% reported living with at least one disability. The study considered 10 types of disability categories, of which four are identified as particular interest to this project because they are strongly related to the WCAG standard discussed in the following paragraphs: seeing (7.4% of Canadians), hearing (5.6%), dexterity (5.0%), and memory disabilities (4.9%).

Accessibility recommendations for the Canadian technology sector have morphed significantly in the past decade. In 2011, the Government of Canada published the Standard of Web Accessibility [3] for use by web developers. This document was briefly superseded by the Harmonize European Standard (EN 301 549) [4], which was to be used by developers in tandem with guidance provided in the Government of Canada document: Guideline on Making Information Technology Usable by All [4].

Today, Canadian developers follow the WCAG standard per governmental guidance in [3] and [4]. These guidelines are maintained by the WWW (World Wide Web) Consortium, providing a list of accessibility criteria for Level A (bare level), Level AA (standard), Level AAA (high level) accessibility compliance. For an application to e.g. be "Level AA" compliant, this means it fulfills all Level AA accessibility criteria _and_ all Level A accessibility criteria.

WCAG Level AAA accessibility criteria is largely aspirational, mostly consisting of non-testable criteria which would be unreasonable to demand from all developers. However, these are still _useful_ criteria. The main problem with requiring carte-blanche is that these Level AAA criteria are primarily useful to a small subset of users with disabilities. Also, these criteria are hard to prove compliance with, i.e. it is difficult to write testable requirements from these success criteria. 

However, it is easy to imagine circumstances where some of these criteria would still be worth exploring for a given use case. WCAG encourages developers to be mindful of AAA criteria where it is applicable to their specific project. For example, some AAA criteria pertain to providing textual content at a reasonable reading level. Text-based applications intended for users with cognitive disabilities should ideally be designed with these AAA success criteria in-mind, even if it is not specifically required by the standard to prove compliance. The standard also provides specific solutions to prove compliance by listing techniques which can be used to meet each success criteria; this is especially useful for developers confused by the criteria.

In Ontario, the AODA (Accessibility for Ontarians with Disabilities Act) specifically requires compliance with WCAG 2.0 (or later) AA success criteria for most medium-to-large organizations developing most types of applications [5]. Specific carveouts exist for internal applications, but specific interpretation of the law is outside of the scope of this project except to emphasize another reason why accessibility compliance is important.

Version 3.0 of the WCAG standard is expected to replace WCAG version 2.0 in the coming years, and its working text is available through the WWW Consortium. For this project, we adhere to WCAG 2.2 [6]. WCAG 2.2 was published as a sort of "stop gap" between major versions, meant to address gaps in 2.0 as the internet and its usage has morphed since the publication of WCAG 2.0 in 2008.

# Problem statement
Some web applications, in particular web-hosted articles, fail to meet WCAG accessibility criteria. Whereas abled users are generally capable of using non-compliant media, failure to meet accessibility compliance standards excludes users with disabilities from accessing, reading, or otherwise interacting with web-based content.

# Goal
WASA is a tool for converting inaccessible web-hosted articles into a format adhering to WCAG guidelines. Intended users for this tool are users with disabilities, who many have low-technical training. As prescribed in the Background section at the top of this page, the application is especially concerned with five main disability types: seeing, hearing, dexterity, and memory disabilities.

With a well-defined goal in mind, we might concretely define WASA as an application satisfying the definition:

> WASA is a system capable of retrieving a webpage from a user, scraping content from the submitted webpage, and serving it back to the user in a WCAG-compliant format. 

# Requirements

Three initial requirements guided this project:

1. WASA must have accessible user interface (UI) for submitting URLs associated with inaccessible webpages. 
2. WASA must be capable of scraping these webpages for important information, serving this content back to the user. 
3. WASA generated article must be customizable enough to empower the user while also being usable to users with low technical literacy.

These requirements helped us to think about what form WASA should take. For example, from these requirements, WASA could be an SPA (Single Page Application) with a URL submission field and a button. After pressing the button, the web application scrapes data from the target URL and displays an accessible version of the webpage containing pertinent information (title, headers, text, etc.):

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/47a0020f-043d-4cdc-b35e-f7777c743cc4)
_figma diagram_

# The technical problem
Suppose now that we have designed a basic system for collecting URLs from the user like the one described in the previous section. Then, the technical problem becomes centered on how to handle user-supplied URLs.

The core technical problem here is how to efficiently extract relevant content from a target webpage. Another secondary problem is how to serve this content back to the user in a readable format. In point form, we might describe this whole process as:

1. Get an HTTPS response from a submitted URL.
2. Parse HTML for relevant elements.
3. Build an accessible webpage for the user. 

Therefore, this project can be broken down into two primary modules. The first module is the frontend module, responsible for providing the user with a UI, collecting target URLs, and generating accessible articles from received JSON. The second module is a backend module capable of taking a target URL, scraping important contents, and serving the information back in a standard format. Some activities we are in

Stemming from that description of the problem, some technical challenges for this project are the following:

1. Build a web scraper module capable of taking a URL, scraping the target webpage, and returning relevant information in an understandable format.
2. Build a UI (the “frontend”) capable of collecting URLs from the user, sending this to the scraper module, parsing the response, and displaying an accessible version of each submitted webpage.
3. From points 1 and 2, build a supporting architecture (the “backend”) allowing the UI and web scraper module to pass information to each other.
4. Upon completion of our core requirements, reconsider the bottlenecks discussed earlier. To support multiple clients, we may need to incorporate a task queueing system (e.g. Celery or Huey); to reduce response time we may need to cache previous results (necessitating a database); etc.
5. Upon meeting our design goals, we will also need to package this project in a way that allows other developers to conveniently access the work we have done. This discussion is reserved for the end of the project.

# System architecture
## Overview
At the start of the project, Flask was selected as the full stack framework for this project and Beautiful Soup was selected to parse HTML documents scraped from the internet.

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/7c13d3e7-f91f-4af1-b32c-18dd0c73d2f5)

However, **this is not an accurate depiction of the project as it is today.** The following diagram illustrates how each of WASA's modules have heavily evolved from their initial inception:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/5551aa02-1982-4b31-8b14-8265d72d4a56)

These diagrams were produced using _draw.io_ (attribution is located at the end of this page).

## Discussion
The first real step in this project is choosing which frameworks and libraries to use. Technologies for the core application are concerned with:

1. Libraries for scraping and parsing HTML.
2. The "backend" of the web application (what we use to process user requests).
3. The "frontend" of the web application (what the user sees). 

Ideally, we should choose extensible frameworks and libraries capable of accommodating some advanced content delivery technologies. Early in the project we were also interested in supporting task queuing (e.g. using Celery or Huey), but these were ultimately outside of scope.

## Libraries for scraping and parsing HTML
The terms "web scraping" and "HTML parsing" are closely related (but often used interchangeably in literature). Whereas scraping describes "the process of extracting data from a specific web page," [8] HTML parsing is any process by which an HTML document is read and converted into another representation (*usually* as a part of the Document Object Model) [8]. In the context of this project, web scraping is how we extract HTML from a webpage, whereas HTML parsing is how we navigate and prune content after it has been extracted.

Python dominates the world of web scraping/parsing. Web scraping is easy to achieve using the built-in requests library (for making HTTPS requests to web pages), but web parsing is more complicated. Some libraries initially considered for this project were Beautiful Soup, Scrapy, and Selenium, three open source Python web scraping libraries.

**Beautiful Soup:** "a Python library for pulling data out of HTML and XML files," [9] from a single webpage at a time.

**Scrapy:** "a fast high-level web crawling and web scraping framework, used to crawl websites and extract structured data from their pages," [10] intended for medium to large scale web scraping projects.

**Selenium:** "is for automating web applications for testing purposes," [11] but is a popular "last choice" scraping library for webpages that are difficult to scrape without some form of automation.

Given that only a single web page is parsed per user request, and because the core problem in this project is extracting relevant text from HTML webpages, Beautiful Soup was chosen as a starting point for web parsing. Later, we incorporated Trafilatura into the main design of the WAPI (WASAP API) to specifically extract _relevant _text/image content from a target webpage (see [C) Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/C)-Backend:-Flask-Scraping-API)).

Scrapy was not considered for long, since it takes a long time to configure. This is a good tool for scraping an entire website, but is not suited to the precise, small-scale scraping we needed.

Selenium was explored experimentally, but was ultimately eliminated from consideration because it is too "heavy" of an application. Specifically, using Selenium required opening a headless web browser instance (at least) per webpage. Opening and closing a web browser is just too expensive an operation to seriously considering using Selenium as the basis for a scraper API; it may be more useful for automated testing, which is its original purpose anyway.

## Backend frameworks
Two backend frameworks were considered for this project, Flask and Django. In one exploration of the two frameworks [12], Django is described as an "all-inclusive" framework with more features available "out of the box" as compared to Flask, which is a flexible microframework requiring more customization to support advanced features. Python's official documentation [13] echoes this sentiment, listing Django as a full-stack framework and Flask as a non full-stack framework.

We selected Flask for this project because of its flexibility. See [C) Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/C)-Backend:-Flask-Scraping-API) for a more in-depth comparison.

## Frontend frameworks
Angular was selected as the frontend framework for this project. This decision was purely practical, on the basis that the sole developer of this project only had experience with Angular. However, the frontend and backend of this project have been insulated so that another developer could re-write the frontend if they so chose without touching the backend at all (that is to say WASA is highly adaptable and maintainable. The only direct interface between the frontend and backend is where the frontend makes a GET request to the backend module.)

# Citations
[1] https://www.canada.ca/en/employment-social-development/programs/disability/arc/words-images.html

[2] https://www150.statcan.gc.ca/n1/pub/11-627-m/11-627-m2023063-eng.htm

[3] https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=23601

[4] https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32620

[5] https://www.ontario.ca/page/how-make-websites-accessible

[6] https://www.w3.org/TR/WCAG22/

[7] https://www.techopedia.com/definition/5212/web-scraping

[8] https://scientyficworld.org/what-does-html-parsing-mean/

[9] https://www.crummy.com/software/BeautifulSoup/bs4/doc/

[10] https://docs.scrapy.org/en/latest/

[11] https://www.selenium.dev/

[12] https://blog.jetbrains.com/pycharm/2023/11/django-vs-flask-which-is-the-best-python-web-framework/

[12] https://wiki.python.org/moin/WebFrameworks

Trafilatura was used extensively by this project. Per the authors' request, we use their citation as follows:

Barbaresi, A. “[Trafilatura: A Web Scraping Library and Command-Line Tool for Text Discovery and Extraction](https://aclanthology.org/2021.acl-demo.15/)”, in Proceedings of ACL/IJCNLP 2021: System Demonstrations, 2021, p. 122-131. DOI: 10.18653/v1/2021.acl-demo.15

Graphics were produced using draw.io. **draw.io usage terms:** https://www.drawio.com/doc/faq/usage-terms