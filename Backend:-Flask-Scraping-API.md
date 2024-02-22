# Goal
WASA consists of two modules. The first module is a frontend module using Angular to provide clients with access to the application. The second module, described here, is a Flask-based web scraping API responsible for scraping target URLs and handling the associated data. 

In particular, we need an API capable of scraping relevant images and text from a target URL and returning this data to the client. This module is also responsible for interfacing with any relevant databases and invalidating old data.

# Challenges in HTML text extraction
The most technically challenging part of this project is to extract relevant information from articles on the internet. Although we are only scraping a single URL at a time, the HTML makeup of each URL is likely to be unique from the last. Some relevant factors are:

* Whether a website is static of dynamic. Static websites are usually easier to scrape since their resources are returned to the requester as a bundle of HTML, CSS, and JS files, whereas dynamic websites are harder to scrape because their content can change during runtime. [1]

* Whether a website employs "lazy loading." Lazy loading is a technique where critical elements of a webpage are loaded immediately so that the webpage can appear to load faster, before then some trigger (usually user input like scrolling) causes the rest of the webpage to load. Naively scraping these websites could result in WASA missing relevant information, for example if parts of the article itself are lazily loaded. One common workaround to this problem is to pre-load the website in a scraper running a headless (no browser) web session of the website [2]

* How a website was developed. Web frameworks such as Angular, React, and Vue may have a different HTML framework compared to a website developed "by hand."

* Whether a website has malformed HTML.

* What is the best way to handle different website structures, i.e. what is there on a website to differentiate article text, headers, pictures, and other relevant content from extraneous details (advertisements, other article anchors, etc.)?

# Technologies used

Several Python libraries exist for scaping web-based content. Some of these that we considered were Selenium, Scrapy, and Beautiful Soup. Beautiful Soup was chosen as the basis for the API for its "no-frills" offerings, allowing us to rapidly prototype a mockup of the project.

One disadvantage to using Beautiful Soup for scraping data is that it includes a lot of noise in the data it scrapes (e.g. irrelevant header text.) Therefore, we incorporated Trafilatura, a Python text extraction library designed to extract relevant text from a webpage.

# RESTful API
The Flask module shall be a RESTful API capable of scraping webpages from a given target URL, returning data in JSON to be consumed by the frontend module. There are several ways the data could be structured, but our basic use case involves just headers, sub-headers, and text. The JSON format used now is of the form:

```
{
  "article": {
    "title": "Title",
    "author": "Jane Doe",
    "date": "17 January 2024",
    "content": [
      {
        "type": "h1",
        "text": "Elmo captured alive!"
      },
      {
        "type": "img",
        "alt-text": "Elmo, 44, handcuffed in the custody of two police officers wearing blue U.S. State Trooper uniforms."
        "meta-info": "Original alt-text" / "Generated alt-text"
        "path": "https://original-img-path.com/subpath/123456"
      },
      {
        "type": "h2",
        "text": "Puppet hunt ended"
      },
      {
        "type": "p",
        "text": "After a 4 day search sprawling several states, the miscreant 'Elmo' accused of stolen identity was..."
      },
      {
        "type": "h2",
        "text": "Support available"
      },
      {
        "type": "p",
        "text": "The SAG (Screen Actors Guild) want to remind affected parties are reminded that there are supports available for..."
      }
    ]
  }
}
```

# Database design

## Database selection

Scraping webpages politely necessitates some method for caching previous requests. In an early mockup of the project, our cache solution was a simple "pseudocache" folder where the API would read/write retrieved HTML pages to. Webpages are saved using the SHA-256 encryption of their URL, meaning that each filename is unique and legal. Using this solution, we could make a single request to a webpage for its HTML and then use this HTML for each subsequent request for the same URL.

This approach is simple, fast, and inelegant. It provides no structure for associating HTML webpages with its images, and it provides no mechanism for invalidating old data. We also waste time and storage space. Why are we re-processing requests from HTML after we have done this work in the first request? Why are we saving the whole HTML file when we only return a subset of this data to the client?

We needed a better solution. These are the requirements we decided the cache needed to satisfy:
1. The cache must we capable of storing previously constructed JSON responses, such that all related content elements are clearly associated with the request.
2. The cache must be capable of storing both images and textual data.
3. The cache must store some bare-level usage data, in particular, which websites users are requesting and when these websites were requested.
4. The cache must provide some means for invalidating old responses (however, it does not need to do this automatically. Incorporating this is considered a stretch goal.)

Two options we compared were PostgreSQL ("Postgres") and Redis. Postgres is a relational database management system selected for its close compliance with SQL standards, whereas Redis is an in-memory data store that was selected for its speed and extensive caching capabilities. With our requirements in mind, we can make some salient comparisons:

| Requirement |                                                                                             PostgreSQL                                                                                            |                                                              Redis                                                              |
|:-----------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------:|
|      1      |                                            Postgres is capable of this, but we would need to develop a relational architecture to store JSON properly.                                            |                Implementing this is easier with Redis, because Redis has native support for storing JSON strings.               |
|      2      |                                              Textual data is easy to store. Images could be stored as Base64 strings, as paths, or in a Blob object.                                              |                                    The same considerations exist for Redis as with Postgres.                                    |
|      3      | SQL is designed for long-term storage. With the appropriate database structure for collecting usage statistics, we can collect whatever data we want over whatever period of time we have stored. | Redis is not intended for long-term storage, so it could only provide short-term statistics about whatever is currently cached. |
|      4      |                                                             This can be achieved simply by attaching a timestamp to each JSON object.                                                             |        Redis has extensive cache invalidation support. The only data we would want to store in Redis would be fresh data.       |

Given these requirements, Postgres is the clear winner since it supports long-term storage and simple cache invalidation by checking a timestamp. Without testing the performance of Postgres vs. Redis for this application, it is also unknown whether the extra hardware requirements for running a Redis instance is justifiable. Properly designed relational databases are already fast. Finally, if performance remains a concern, Redis can be incorporated late in the project in conjunction with the Postgres database.

## Postgres relational design

The Postgres database uses the following relational model:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/10ae04ee-16a6-4d42-93ab-8a98f98320f1)

Here, we have a unique "root" table for each JSON response, webpage_json. We use a surrogate key indexed by webpage_association to map the unique webpage_id key of webpage_json to its URL. There are 2 reasons for this. First, this allows us to maintain records associated with a particular URL even if the JSON entry is deleted. Secondly, integer-type primary keys can be faster to search for than a wider address space.

For each webpage_json entry, we maintain an entry in the content table. This entry is associated to many elements. Each element has an index to maintain order. Since an element could represent either a text_element or an image_element, each element is mapped in a one-to-one relationship with a text_element or image_element. An advantage to this approach is that it could be extended to support other element types in the future that have their own complex data associations, for example, video elements.

After choosing some (sane) Postgres datatypes and new column names to comply with Postgres, we get:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/329394ed-c484-42b9-a705-2fb91bf7262a)

# Scraping strategy
When the API receives a GET request for a URL, it validates the request method with a simple if statement. Additionally, it validates the provided URL with the validators Python library.

Next, the API checks if the target webpage's HTML is already saved in a "pseudocache" folder. If it is, then the HTML is read from that folder to reduce the number of queries made to test webpages. If an html file does not exist, then it makes a request using the request Python library and saves the received HTML to the pseudocache. In the pseudocache, each HTML .txt file is named using a SHA-256 hash of the URL to ensure that each document name is legal and unique.

After the required HTML is received, the API parses data according to its type.

## Textual parsing

The Flask API has two modes for parsing the HTML:
1. BS4 (Beautiful Soup 4) parsing, where all text contained within \<h1\>, \<h2\>, \<h3\>, \<h4\>, \<h5\>, \<h6\> and \<p\> tags are captured from the HTML file. This is a naïve approach to scraping a target URL in the sense that it usually succeeds at capturing all of the relevant text, but it also captures a lot of irrelevant text ("noise.")
2. Trafilatura parsing, where text is captured using the Trafilatura library. This is an improvement over BS4 alone, because Trafilatura is designed to extract as much relevant text as possible while filtering out noise.

After parsing, the parsed text is passed to a function that converts the captured text into the appropriate JSON format.

#& Image parsing
Many requirements in the project requirements log ("backlog) pertain to image parsing. The JSON format above shows how passing an image in JSON could be achieved by passing along a link to the original parsed image.

Other options exist. We could save the image ourselves, perhaps providing another microservice or by caching the image e.g. in a Redis database. Alternatively, we might want to save images and embed them in the JSON using B64 image encoding. We are really trying to manage a few different competing problems: efficiency, technical debt, digital stewardship (we go out of our way to cache webpages. Shouldn't we also do this for images?), and "future proofing" so that we can develop the frontend separately from the backend as much as possible.

One final concern related to our last problem in the previous paragraph is how we provide alt-text to the caller of the API, since we would like to allow users to get generated alt-text when an image has no good alt-text already. The 'meta-info' tag in the JSON could be used to pass along extra information in case the caller needs to use it for those users.

# Testing tools
Insomnia is an API testing tool I have been using for making manual, ad-hoc queries to the Flask API. Another tool to be considered in the future is Postman, which provides similar features. The correct testing tool for this job should be simple to use but also capable of making multiple automatic queries, so that I can test many API calls across multiple organizations' articles.

One web scraping tool that might be relevant for a wider area test would be Scrapy (to scrape a large sample of articles from the internet), but since verification of each API response still requires inspection by a human, it might be simpler to collate this sample manually.

[1] https://www.promptcloud.com/blog/data-extraction-from-dynamic-websites-challenges-and-solutions/

[2] https://blog.diffbot.com/hardest-pages-to-web-scrape-with-workarounds/#lazy