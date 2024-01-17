# Challenges in HTML text extraction
The most technically challenging part of this project is to extract relevant information from articles on the internet. Although we are only scraping a single URL at a time, the HTML makeup of each URL is likely to be unique from the last. Some website design choices which are relevant to this project are:

* Whether a website is static of dynamic. Static websites are usually easier to scrape since their resources are returned to the requester as a bundle of HTML, CSS, and JS files, whereas dynamic websites are harder to scrape because their content can change during runtime. [1]

* Whether a website employs "lazy loading." Lazy loading is a technique where critical elements of a webpage are loaded immediately so that the webpage can appear to load faster, before then some trigger (usually user input like scrolling) causes the rest of the webpage to load. Naively scraping these websites could result in WASA missing relevant information, for example if parts of the article itself are lazily loaded. One common workaround to this problem is to pre-load the website in a scraper running a headless (no browser) web session of the website [2]

* Whether a website was developed "by hand" (where a human decided how to structure the HTML) or with a frontend framework. Depending on how the website is developed, the HTML structure for elements on the page are different.

* What is the best way to handle different website structures, i.e. what is there on a website to differentiate article text, headers, pictures, and other relevant content from extraneous details (advertisements, other article anchors, etc.)?

# Ideas for overcoming these challenges
* Some tools might be better-suited to different types of content or to different frameworks. One approach could be to identify different use cases as above (i.e. organize this challenge into sub-challenges: "scrape a static website," "scrape a dynamic website," "website deployed with React," etc.) and develop code that (1) identifies which case we are in (2) runs scraper code tailors to that use case. Two clear downsides to this approach is that it would be impossible to cover every use case (what if there are use-cases we did not consider?) in addition to increased workload from needing to tailor code to each use case.

* Use a combination of libraries to capture and scrape content. Selenium is one library we initially disregarded because capturing content with this tool needs to be tailored to each webpage, however, it might be useful to load a page in Selenium before scraping that content with another tool (the tool we chose to start with was Beautiful Soup.)

[1] https://www.promptcloud.com/blog/data-extraction-from-dynamic-websites-challenges-and-solutions/

[2] https://blog.diffbot.com/hardest-pages-to-web-scrape-with-workarounds/#lazy