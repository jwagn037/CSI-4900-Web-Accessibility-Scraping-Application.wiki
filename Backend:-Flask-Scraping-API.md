# Goal
The final project will consist of two main modules. The first modules is a UI framework like Flask or Vue to handle user-side interaction. The second (described here) is the "main module" handling text extraction from target URLs.

## RESTful API
The Flask module shall be a RESTful API capable of scraping webpages from a given target URL, returning data in JSON to be consumed by the frontend module. There are several ways the data could be structured, but our basic use case involves just headers, sub-headers, and text, so a "first steps" JSON format is:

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

This could be extended to include image-type content by passing the data with a link to the original image, saving the image and defining our own internal path, or by encoding the image into text. More research is needed into doing this efficiently, but a popular option for the last option is Base 64 image encoding.

## Description of the API
When the API receives a GET request for a URL, it validates the request method with a simple if statement. Additionally, it validates the provided URL with the validators Python library.

Next, the API checks if the target webpage's HTML is already saved in a "pseudocache" folder. If it is, then the HTML is read from that folder to reduce the number of queries made to test webpages. If an html file does not exist, then it makes a request using the request Python library and saves the received HTML to the pseudocache. In the pseudocache, each HTML .txt file is named using a SHA-256 hash of the URL to ensure that each document name is legal and unique.

Whether the HTML is read from the pseudocache or by querying the target URL, the API takes the HTML and parses it. The vision is to have a "net" (catching all "good" text even if we include some "bad" text) and a "sieve" (to remove the "bad" text after we have made sure to catch all of the "good" text). At present, the "net" is relatively complete by naively using Beautiful Soup 4 to capture all text associated with header or paragraph tags.

Finally, this information is passed to a module that converts the captured text into a JSON format as described in the previous section

## Testing tools
Insomnia is an API testing tool I have been using for making manual, ad-hoc queries to the Flask API. Another tool to be considered in the future is Postman, which provides similar features. The correct testing tool for this job should be simple to use but also capable of making multiple automatic queries, so that I can test many API calls across multiple organizations' articles.

One web scraping tool that might be relevant for a wider area test would be Scrapy (to scrape a large sample of articles from the internet), but since verification of each API response still requires inspection by a human, it might be simpler to collate this sample manually.

## Next steps
Some ideas exist:
1. Do something to filter noise from the initial Beautiful Soup parser (which simply captures the content of the tags h1, ..., h6, p). This may require a statistical approach, in which case I would need to build a test set to build a model.
2. Use an existing library such as [Trafilatura](https://github.com/adbar/trafilatura), which might be used in conjunction with Selenium to scrape webpage content with minimal noise.