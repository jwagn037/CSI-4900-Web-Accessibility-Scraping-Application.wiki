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
        "type": "header",
        "text": "Elmo captured alive!"
      },
      {
        "type": "subheader",
        "text": "Puppet hunt ended"
      },
      {
        "type": "text",
        "text": "After a 4 day search sprawling several states, the miscreant 'Elmo' accused of stolen identity was..."
      },
      {
        "type": "subheader",
        "text": "Support available"
      },
      {
        "type": "text",
        "text": "The SAG (Screen Actors Guild) want to remind affected parties are reminded that there are supports available for..."
      }
    ]
  }
}
```

This could be extended to include image-type content by passing the data with a link to the original image, saving the image and defining our own internal path, or by encoding the image into text. More research is needed into doing this efficiently, but a popular option for the last option is Base 64 image encoding.

## Exploration (technologies)
### Regex parsing
### Selenium
### Beautiful Soup 4