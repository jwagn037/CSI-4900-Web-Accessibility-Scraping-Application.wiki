# About
WASA (Web Accessibility Scraping Application) is an ongoing CSI 4900 project for the development of an application intended to parse inaccessible content for users with disabilities, serving up the scraped content in an accessible way for each user's individual needs.

# Foreword
Language used herein follows guidance from the Government of Canada's *A Way with Words and Images* suggestions guide for the portrayal of people with disabilities [1].

# Background
As of the latest Canada Survey of Disability collected in 2022 by Statistics Canada [1], 27% of Canadians aged 15 or older reported having some form of disability, according to the most recent Canada Survey on Disability reported by Statistics Canada. The single largest cohort of people with disabilities identified by the report were seniors aged 65 or older, of which 40.4% reported living with at least one disability. The study considered 10 types of disabilities, of which four are identified as a particular interest to this project: seeing (7.4% of Canadians), hearing (5.6%), dexterity (5.0%), and memory disabilities (4.9%).

Multiple technology accessibility guidelines exist around the world. In 2011, the Government of Canada published their Standard of Web Accessibility [3], superseded by the Harmonize European Standard (EN 301 549) [4], in addition to the Guideline on Making Information Technology Usable by All [4]. Another pertinent disability guideline is the most recent version of Web Content Accessibility Guidelines (WCAG), which organizations are encouraged to follow for web-based project per guidance contained in [3] and [4]. The most recent version of WCAG, WCAG 2.2 [5], is used as a web disability guidance standard for this project.

# Problem statement
Many modern web applications, in particular websites hosting articles, do not follow WCAG guidelines for accessible design. The WASA system aims to address this unmet issue by providing a tool for people with disabilities to convert inaccessible web pages hosting articles into an accessible format.

One early vision for a simple "final product" is a single page web application with a URL bar and a button to submit the URL. After pressing the button, the web application scrapes data from the target URL and displays an accessible version of the webpage containing pertinent information (title, headers, text, etc.)

This problem has three key parts. First, the application must have accessible user interface (UI) for submitting URLs associated with inaccessible webpages. Second, the application must be capable of scraping these webpages for important information, serving this content back to the user. Third, the web page must be customizable enough to empower the user while also being easy enough to use that it is usable to users with low technical literacy.

# The technical problem
Paradoxically, the core technical problem of this project is, given a URL, to efficiently extract relevant text from the associated webpage. We say that this is the “core problem” because it is the functionality upon which the rest of the program depends, i.e. our ability to scrape a webpage and extract relevant information.
The secondary technical problem is to serve this text back to the user in a more readable format, given some user preferences.

In other words, the core module of this project is a web scraper that takes a URL, identifies important elements on the associated webpage, and returns them in a format recognizable by whatever framework we choose to build the UI (User Interface). The secondary “module” is the part of the project the user interacts with.
Another consideration at this stage is to think about possible bottlenecks for the WASA system. Some examples for this project is the time taken by WASA to:

1. Get an HTTP response from a submitted URL.
2. Parse HTML for relevant elements.
3. Build an accessible webpage for the user. 

Presented another way the technical challenges for this project are the following:

1. Build a web scraper module capable of taking a URL, scraping the target webpage, and returning relevant information in an understandable format.
2. Build a UI (the “frontend”) capable of collecting URLs from the user, sending this to the scraper module, parsing the response, and displaying an accessible version of each submitted webpage.
3. From points 1 and 2, build a supporting architecture (the “backend”) allowing the UI and web scraper module to pass information to each other.
4. Upon completion of our core requirements, reconsider the bottlenecks discussed earlier. To support multiple clients, we may need to incorporate a task queueing system (e.g. Celery or Huey); to reduce response time we may need to cache previous results (necessitating a database); etc.
5. Upon meeting our design goals, we will also need to package this project in a way that allows other developers to conveniently access the work we have done. This discussion is reserved for the end of the project.

# Project roadmap
Some questions plague all the world of software development. Is better to develop the core web scraping module on which the rest of this project depends, or to assemble all modules early? The former option allows us to choose the best tool for the job at each stage of development but does not allow for iterative development of the entire project (only for each module). The latter enables an iterative design approach early at the risk of incurring development debt if we discover we chose the wrong tools for the problem.

Agonizing over either option negates the benefits of both.

Given the goals and challenges discussed so far, we propose the following roadmap for project development. These are loose stages representing milestones in this project’s development, subject to change as new challenges are encountered.

## Stage 1
Research and choose relevant frameworks and libraries which shall be used for this project. Using the chosen tools, deploy a barebones “iteration 0” of the project, such that iterative development is possible. Primary design challenges deal with the web scraper module, but the UI is also too important to leave until the last second. An accessibility tool is only truly accessible if users can use it without a computer science degree.
Since connecting all the components will require some module for the web scraper, a dummy version of the scraper is sufficient at this point in development capable of returning some pre-loaded information for whatever request it receives (i.e. the module does no actual processing).
The stage is completed when it can be experimentally confirmed that all modules send and receive messages appropriately. The UI does not need to be capable of building dynamic content yet but should print the information so that it is clear everything is operational. 

**Status: Complete 16 January 2024.**

WASA uses Flask for front and backend. Two frontend applications are under consideration for WASA: React and View. For now, the application is capable of URL validation with the validators library. The URL is queried for its HTML and this is saved in a pseudocache as a .txt file with the SHA-256 representation as the name of the file (this ensures each file has a legal, unique name). After some HTML is fetched, it is simply returned so it renders in the browser.

Future queries for the same URL are read from the pseudocache to reduce load on target URLs during testing.

Stage 2 is updated to specify that a frontend framework must be incorporated before moving to stage 3. We are "kicking the can down the road" so-to-speak to explore the technically hardest part of this project earlier, i.e. extracting relevant text from HTML documents.

## Stage 2
Refine the web scraper module to work with textual elements. Simple articles are composed of text (headlines and paragraphs), images, and video, but this provides a starting point for development incorporating most of an article’s content.

This stage is completed when the UI framework is finalized can print textual information from some arbitrary sample of articles. The sample of articles should include both static and dynamic webpages.

## Stage 3
Refine the UI to do some accessible formatting. At a bare minimum, headlines and paragraphs should be printed in large text on a user-friendly background. This is also when we can begin to consider useful features to empower the user, such as customizable accessibility options for the generated article.

## Stage 4
Incorporate user accessibility options considered in the previous stage. Consider how these options impact our ability to incorporate article elements we previously overlooked (images, videos, etc.) The application should be accessible to those with varying levels of visual impairment, so another concern is to design accessible articles to accommodate screen readers for users with severe vision impairment.
This stage is where development can get messy, because it may necessitate concurrent updates to the UI and the web scraper module. Furthermore, there is no clear “end condition” for this stage.

## Stage 5
Given time constraints, this might be the last chance to think about “core stretch goals” for the project. If time permits, we may want to incorporate images and videos from the articles (we ignored these in stages 2-4). Advanced accessibility features (e.g. a “read to me” feature, augmented alternative text for images, etc.) should also be considered at this stage.

## Stage 6
Some form of testing should be performed to ensure that the core functionality of the project is polished and resilient. For example, what happens if:
1. a user submits a non-URL or a URL to an unsupported website?
2. a malicious user submits invalid
Once again, this is at a stage in development where there is no clear “end condition” for this stage.

## Stage 7
Consider the bottlenecks we identified before beginning the project. This is when to consider our “extra stretch goals” for the project (i.e. stretch goals that do not impact core functionality for one user, but become a concern with multiple users). If time permits, consider development for a cache system (necessitates database management), task qeueuing (e.g. Celery or Huey), or something else that suits the project’s needs. Is there any opportunity to optimize what we already have?

## Stage 8
Finally, consider how to package the project so that it is accessible to other developers. Instructions should be clear and easy for a competent developer to download and use the WASA system. The exact implementation of this will depend on time constraints and the technologies used to design WASA (subject to change throughout development).

# System architecture
## Overview
At the start of the project, Flask was selected as the full stack framework for this project and Beautiful Soup was selected to parse HTML documents scraped from the internet.

## Discussion
Per the stages discussed above, the first step in this project is choosing which frameworks and libraries to use. Technologies for the core application are concerned with:

1. Libraries for scraping and parsing HTML.
2. The "backend" of the web application (what we use to process user requests).
3. The "frontend" of the web application (what the user sees). 

Ideally, we should choose extensible frameworks and libraries capable of accommodating some advanced content delivery technologies. In our case, the specific we may be interested in adding support to the application for task queuing (e.g. using Celery or Huey) and response caching.

## Libraries for scraping and parsing HTML
The terms "web scraping" and "HTML parsing" are closely related (but often used interchangeably in literature). Whereas scraping describes "the process of extracting data from a specific web page," [6] HTML parsing is any process by which an HTML document is read and converted into another representation (*usually* as a part of the Document Object Model) [7]. In the context of this project, web scraping is how we extract HTML from a webpage, whereas HTML parsing is how we navigate the HTML document after it has been scraped.

Python dominates the world of web scraping. Some libraries considered for this project were Beautiful Soup, Scrapy, and Selenium, three open source Python web scraping libraries.

**Beautiful Soup:** "a Python library for pulling data out of HTML and XML files," [8] from a single webpage at a time.

**Scrapy:** "a fast high-level web crawling and web scraping framework, used to crawl websites and extract structured data from their pages," [9] intended for medium to large scale web scraping projects.

**Selenium:** "is for automating web applications for testing purposes," [10] but is a popular "last choice" scraping library for webpages that are difficult to scrape without some form of automation.

Given that only a single web page is to be parsed per user request, and because the core problem in this project is extracting relevant text from HTML webpages, Beautiful Soup was chosen as a starting point for this project. Selenium is also noted here because it may be useful for building automatic testing tools for this project later (but it requires too much customization to use on arbitrary webpages).

## Backend frameworks
Two backend frameworks were considered for this project, Flask and Django. In one exploration of the two frameworks [11], Django is described as an "all-inclusive" framework with more features available "out of the box" as compared to Flask, which is a flexible microframework requiring more customization to support advanced features. Python's official documentation [12] echoes this sentiment, listing Django as a full-stack framework and Flask as a non full-stack framework.

We selected Flask for this project because of its flexibility

## Frontend frameworks
TBD.

# Citations
[1] https://www.canada.ca/en/employment-social-development/programs/disability/arc/words-images.html (Accessed 12 January 2024)

[2] https://www150.statcan.gc.ca/n1/pub/11-627-m/11-627-m2023063-eng.htm (Accessed 12 January 2024)

[3] https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=23601 (Accessed 12 January 2024)

[4] https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32620 (Accessed 12 January 2024)

[5] https://www.w3.org/TR/WCAG22/ (Accessed 11 January 2024)

[6] https://www.techopedia.com/definition/5212/web-scraping (Accessed 14 January 2024)

[7] https://scientyficworld.org/what-does-html-parsing-mean/ (Accessed 14 January 2024)

[8] https://www.crummy.com/software/BeautifulSoup/bs4/doc/ (Accessed 14 January 2024)

[9] https://docs.scrapy.org/en/latest/ (Accessed 14 January 2024)

[10] https://www.selenium.dev/ (Accessed 14 January 2024)

[11] https://blog.jetbrains.com/pycharm/2023/11/django-vs-flask-which-is-the-best-python-web-framework/ (Accessed 14 January 2024)

[12] https://wiki.python.org/moin/WebFrameworks (Accessed 14 January 2024)

Graphics were made with Canva per their Free Media License Agreement and draw.io per their usage terms:

**Canva Free Media License Agreement:** https://www.canva.com/policies/free-media-license-agreement-2022-01-03/

**draw.io usage terms:** https://www.drawio.com/doc/faq/usage-terms