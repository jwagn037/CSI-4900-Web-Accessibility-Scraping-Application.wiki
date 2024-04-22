# Description
WASA consists of two modules. The first module is a frontend module using Angular to provide clients with access to the application (see [D) Frontend: Angular User Interface](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/D)-Frontend:-Angular-User-Interface)). The second module, described here, is a Flask based web scraping API responsible for scraping target URLs and handling the associated data.

From a design perspective, we needed an API capable of scraping relevant images and text from a target URL and returning this data to the client. This module is also responsible for caching requests, invalidating data, and generating alt-text for images which do not already have alt-text.

# Why Flask?
Before development, we considered using Django to develop the WAPI (WASA API). The criteria we used to choose Flask is as follows.

First, there are several freely available, well-supported web scraping and natural language processing libraries which are easiest to support on Python. Therefore, we would like to use a Python-based web framework for the WAPI. Django or Flask would be appropriate for this task.

Second, whichever framework we choose should be flexible. Flask is better for this task. Whereas Django is a "batteries included" framework, Flask is easier to configure with whichever tools we want to use.

Third, time is an important constraint on this project. With only 4 months to design, build, and test WASA, Flask's simpler learning curve was an attractive selling point.

# Using the WAPI

Refer to [B) Project configuration](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/B)-Project-configuration) for instructions on configuring the Flask scraping API.

The WAPI is designed to return JSON with relevant textual and image data scraped from the target webpage. To use the API, the caller submits a GET request of the following form:

`http://localhost:5000/url?url=[url]&get_images=[get_images]&generate_alt_text=[generate_alt_text]`

Where:
* [url] is the target URL to scrape. Obviously, this field is required.
* [get_images] is an optional boolean flag specifying whether to return images. By default, this is set to True, specifying that the API shall return textual data and image data to the calling entity. False indicates that the API shall omit image data from the return JSON.
* [generate_alt_text] is an optional boolean flag specifying whether to only return images with their original alt-text, or to also return images with generated alt-text. By default, this is set to False, meaning the API only returns images with original alt-text unless otherwise specified by the caller. True indicates that the API should also return images with generated alt-text.

# Challenges in HTML text extraction
The most technically challenging part of this project is to extract relevant information from articles on the internet. Although we are only scraping a single URL at a time, the HTML makeup of each URL is likely to be unique from the last. Some relevant factors are:

* Whether a website is static of dynamic. Static websites are usually easier to scrape since their resources are returned to the requester as a bundle of HTML, CSS, and JS files, whereas dynamic websites are harder to scrape because their content can change during runtime. [1]

* Whether a website employs "lazy loading." Lazy loading is a technique where critical elements of a webpage are loaded immediately so that the webpage can appear to load faster, before then some trigger (usually user input like scrolling) causes the rest of the webpage to load. Naively scraping these websites could result in WASA missing relevant information, for example if parts of the article itself are lazily loaded. One common workaround to this problem is to pre-load the website in a scraper running a headless (no browser) web session of the website [2]

* How a website was developed. Web frameworks such as Angular, React, and Vue may have a different HTML framework compared to a website developed "by hand."

* Whether a website has malformed HTML.

* What is the best way to handle different website structures, i.e. what is there on a website to differentiate article text, headers, pictures, and other relevant content from extraneous details (advertisements, other article anchors, etc.)?

Trafilatura is a smart Python library designed to perform relevant HTML extraction without us worrying about how a target webpage is structured.

# Technologies used

One way we can simplify HTML content extraction is by using pre-built content extraction libraries.

Several Python libraries exist for scaping web-based content. Some of these that we considered were Selenium, Scrapy, and Beautiful Soup. Beautiful Soup was chosen as the basis for the API for its "no-frills" offerings, allowing us to rapidly prototype a mockup of the project.

One disadvantage to using Beautiful Soup for scraping data is that it captures too much noise (e.g. irrelevant header text) to be used on its own. To overcome this, we incorporated Trafilatura into our main extraction pipeline, a Python text extraction library designed to extract relevant text and images from a webpage.

# Return data
The Flask module is designed to return data in the following JSON format:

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
        "text": "JJMJggdg...MZsCV8GEljX" (base 64 image as a string)
        "alt-text": "Elmo, 44, handcuffed in the custody of two police officers wearing blue U.S. State Trooper uniforms.",
        "alt-text-type": "Original",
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

## Why cache?

Caching previous requests is a matter of efficiency and politeness. In the following sequence diagram, we can see what a single API call looks like if we do not cache requests.

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/0d98c06a-cce3-4b23-b84b-9bf8a2e6db43)

Some of these steps are notably expensive in terms of CPU usage (Trafilatura parsing) or are indeterminately expensive (we have no control over how long a target webpage or the Azure Vision API will take to respond to each request.) 

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/7082dc51-fcaf-4bd8-8e6f-1d432d5ede87)

Also imagine what a high volume of requests look like for a popular target webpage. If 1000 users request the same webpage, then our service will make 1000 requests to this webpage. We could be used to DDOS them!

If we simply add a step to save our response JSON before returning it to the user, we can fulfill the request more efficiently the next time by querying a database for our previous request:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/799aaa58-20cb-42da-a2ff-6d7585256b05)

Here, we only perform cheap operations to complete each subsequence request made by a user. An incidental benefit is that since we own this database, we have some control over its performance, which requests to give priority to, and cache validation. This could also be built out to service webpages which are no long available on the web, provided we cache the website for long enough and decide to give users access to this information.

In short: there is no reason to bash your head against the wall 10 times if you only need to do it once.

## Database Design

One aspect of this design we have glossed over so far is the decision of when to cache a response. If we had access to powerful CPUs and only wanted to reduce our load on the target webpage, we could cache the HTML instead, couldn't we? When we cache our response data is a tradeoff between flexibility (what if we come up with a better parsing strategy sometime in the future? Without caching the original HTML, we can't do that,) and performance (on the other hand: by only caching what we intend to return to the user, we do not use as much memory. We also avoid expensive operations, which was our goal here.)

In an early mockup of the project, our cache solution emphasized flexibility using a simple "pseudocache" folder where the API would read/write retrieved HTML pages to using Python's os module. Webpage files were named using the SHA-256 encryption of their URL so that each filename would be unique and legal. Using this solution, we could make a single request to a webpage for its HTML, and then use this HTML for each subsequent request for the same URL. The core advantage of this approach is that because we saved the received HTML, we could compare the performance of different parsing libraries on the HTML without overloading a target webpage with requests.

This approach is simple, fast, and inelegant. Parser development and testing is easier, but it provides no structure for associating HTML webpages with its images. There is also no mechanism for invalidating old data or tracking usage statistics. We waste computation time and storage space by caching HTML and re-processing it! Why are we re-processing requests from HTML after we have done this work in the first request? Why are we saving the whole HTML file when we only return a small portion of this data to the client?

We needed a better cleaner. These are the requirements we decided a replacement for the pseudocache needed to satisfy:
1. The cache must we capable of storing previously constructed JSON responses, such that all related content elements are clearly associated with the request.
2. The cache must be capable of storing both images and textual data.
3. The cache must store some bare-level usage data, in particular, which websites users are requesting and when these websites were requested.
4. The cache must provide some means for invalidating old responses (however, it does not need to do this automatically. Incorporating this is considered a stretch goal.)

Two options we compared were PostgreSQL ("Postgres") and Redis. Postgres is a relational database management system selected for consideration because of its close compliance with SQL standards, whereas Redis is an in-memory data store that was selected for its speed and extensive caching capabilities. With our requirements in mind, we can make some salient comparisons:

| Requirement |                                                                                             PostgreSQL                                                                                            |                                                              Redis                                                              |
|:-----------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------:|
|      1      |                                            Postgres is capable of this, but we would need to develop a relational architecture to store JSON properly.                                            |                Implementing this is easier with Redis, because Redis has native support for storing JSON strings.               |
|      2      |                                              Textual data is easy to store. Images could be stored as Base64 strings, as paths, or in a Blob object.                                              |                                    The same considerations exist for Redis as with Postgres.                                    |
|      3      | SQL is designed for long-term storage. With the appropriate database structure for collecting usage statistics, we can collect whatever data we want over whatever period of time we have stored. | Redis is not intended for long-term storage, so it could only provide short-term statistics about whatever is currently cached. |
|      4      |                                                             This can be achieved simply by attaching a timestamp to each JSON object.                                                             |        Redis has extensive cache invalidation support. The only data we would want to store in Redis would be fresh data.       |

Given these requirements, Postgres is the clear winner since it supports both long-term storage and simple cache invalidation by checking a timestamp. Without testing the performance of Postgres vs. Redis for this application, it is also unknown whether the extra hardware requirements for running a Redis instance is justifiable. Properly designed relational databases are already fast. Finally, if performance remains a concern, Redis can be incorporated late in the project in conjunction with the Postgres database.

## Postgres relational database design

The Postgres database uses the following relational model:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/9746660c-834f-473f-82d2-736efa9c3d9d)

Here, we have a unique "root" table for each JSON response, webpage_json. We use another table webpage_src to map each webpage_json.webpage_id to its source URL. There are 2 reasons for this. First, this allows us to maintain entries in request_record for a particular URL even if the original JSON response is deleted. Secondly, integer-type primary keys can be faster to search for than if we used the URL for the primary key of webpage_json.

We associate many elements with each webpage_json entry. Each element has an index to maintain order. Since an element could represent either a text_element or an image_element, each element is mapped in a one-to-one relationship with a text_element or image_element. An advantage to this approach is that it could be extended to support other element types in the future that would need to store different data than text elements or images, for example, if we added support for video elements.

## Integration with the main API

To make queries to the database, we used psycogp2, a popular PostgreSQL adapter for making PostgreSQL queries using Python [3]. All of the database logic for the project is kept separate from the core scraping logic in app.py by placing the functions needed to read and write to the database in a separate wasa_db_handler.py module. Enforcing this is up to the programmer: since Python does not have true private methods, we follow the convention that functions intended as private begin with underscores.

The database handler module has two "public" methods used by app.py. One method is used to read from the database, and another to write to it. The following diagram describes how the entire system works together:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/6c787a41-edd3-4e0f-8ee1-05901f108138)

Designing the database handler like this allows for seamlessly switching from the pseudocache solution to using the relational database because only minimal changes in app.py are necessary for the API to use the new database.

The Postgres database is noticeably faster than the pseudocache solution, both for data we save the first time _and_ data we read from the cache. There are multiple possible reasons for this:
1. SHA256 hashing is an expensive operation. Whenever we accessed or saved data to the pseudocache, we needed to calculate the SHA256 hash for the requested URL.
2. Parsing HTML is an expensive operation. Saving the HTML associated with a webpage allows us to re-process data using the same URL, but it also means that we are parsing data multiple times when we do not need to. The Postgres database only stores parsed data.
3. Reading from the filesystem _can_ be slower than querying a database.

# What happens when the WAPI is queried?
![Handing a URL request(2)](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/421810a5-99e5-4e8d-a852-dc38a4a86c55)

When the API receives a GET request for a URL, it validates the request method with a simple if statement. Additionally, it validates the provided URL with the validators Python library. Invalid requests return some customized error JSON depending on what the client did wrong.

If the URL is valid, then the API checks to see if the URL has been previously cached. The wasa_db_handler.py module is responsible for handling calls with the Postgres database, which helps to keep the core parsing code as separate as possible from the logic that handles database queries.

If the URL has been cached, then wasa_db_handler.py rebuilds the previous response from the database. The core app.py module returns this JSON. WASA does not invalidate old caches, but functions exist in wasa_db_handler.py exist to add this functionality trivially to the "public" methods called by app.py.

If the URL has not been cached, then the main module requests HTML from the URL using the Python requests library. Upon receipt of some HTML, it begins the process of parsing the received textual and image data contained in that HTML.

## Textual parsing

The Flask API has two modes for parsing the HTML:
1. BS4 (Beautiful Soup 4) parsing, where all text contained within \<h1\>, \<h2\>, \<h3\>, \<h4\>, \<h5\>, \<h6\> and \<p\> tags are captured from the HTML file. This is a naïve approach to scraping a target URL in the sense that it usually succeeds at capturing all of the relevant text, but it also captures a lot of irrelevant text ("noise.")
2. Trafilatura parsing, where text is captured using the Trafilatura library. This is an improvement over BS4 alone, because Trafilatura is designed to extract as much relevant text as possible while filtering out noise.

After parsing, the parsed text is passed to a function that converts the captured text into the appropriate JSON format.

## Image parsing
Images are encoded in base64 before being saved to the database or served to the requester as JSON. Trafilatura conveniently offers an option for scraping relevant images at the same time we scrape text, but using this alone includes some noise (mainly pertaining to the webpage itself: author headshots, website logos, etc.) 

To remove this noise, we apply some heuristics suggested by the literature review of [4] taking into account the size, number of pixels, and aspect ratio of each image. In the API, this is a simple linter function that amends the JSON provided by the database before returning the data to the user. One way to improve the performance of the heuristic module would be to train a heuristics model (e.g. a simple decision tree learning model), but there was not enough time to do this since it would require us to collect and sort data to train the model.

Alt-text is saved to the database alongside the original image. The database also includes a field indicating what type of alt-text is saved, which could be either "Generated" or "Original". WASA provides support for generated alt-text by passing relevant images (determined using Trafilatura and our heuristics) to an Azure Vision API instance. The Vision API returns a caption for each image, which can be used as alternative text for relvant images lacking this text.

# Testing tools
Insomnia is an API testing tool used to make queries to the Flask API. However, the same requests can be made in a web browser address bar.

[1] https://www.promptcloud.com/blog/data-extraction-from-dynamic-websites-challenges-and-solutions/

[2] https://blog.diffbot.com/hardest-pages-to-web-scrape-with-workarounds/#lazy

[3] https://pypi.org/project/psycopg2/

[4] http://www.jetwi.us/uploadfile/2014/1210/20141210032207869.pdf