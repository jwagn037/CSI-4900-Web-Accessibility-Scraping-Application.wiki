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

## Stage 2
Refine the web scraper module to work with textual elements. Simple articles are composed of text (headlines and paragraphs), images, and video, but this provides a starting point for development incorporating most of an article’s content.
This stage is completed when the UI can print textual information from some arbitrary sample of articles. The sample of articles should include both static and dynamic webpages.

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
Per the stages discussed above, the first step in this project is choosing which frameworks and libraries to use for the project. Technologies for the core application are concerned with:
1. The "frontend" of the web application.
2. The "backend" of the web application.
3. Scraping and HTML parsing libraries.

Later stages in development dealing with serving multiple users, caching previous results, etc. also need to be considered, but are mostly beyond the scope of our current exploration. Some technologies which may be useful in these areas later are Celery or Huey (task queuing tools), Redis (an in-memory data store commonly used for caching), or some other database in addition to our backend framework.

# Citations
[1] https://www.canada.ca/en/employment-social-development/programs/disability/arc/words-images.html (Accessed 12 January 2024)

[2] https://www150.statcan.gc.ca/n1/pub/11-627-m/11-627-m2023063-eng.htm (Accessed 12 January 2024)

[3] https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=23601 (Accessed 12 January 2024)

[4] https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32620 (Accessed 12 January 2024)

[5] https://www.w3.org/TR/WCAG22/ (Accessed 11 January 2024)
