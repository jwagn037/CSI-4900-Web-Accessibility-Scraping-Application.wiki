# Description
The frontend UI (User Interface) is an SPA (Single Page Application) capable of receiving a target URL from the user, querying the Flask web scraping API for a JSON representation of that webpage, and building an accessible version of the webpage from the provided JSON displayed on the user's browser.

## Why Angular?

Angular was selected for two reasons. First, it is a well-defined, well-supported framework. Second, I had some experience with Angular already, and the time constraint imposed by this project (spanning just four months) are worth keeping in-mind.

## Architecture
In summary, the Angular SPA consists of four components:
* App: the root component responsible for routing between components.
* Landing: a simple landing page consisting of the components UrlSubmission and DynamicArticle.
* UrlSubmissionForm: used for getting target URLs from the user and querying the Flask API for the resultant JSON described in [Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/Flask-Scraping-API).
* DynamicArticle: for dynamically generating accessible articles from JSON retrieved by UrlSubmissionForm.

In addition, two service classes exist to facilitate different operations by UrlSubmissionForm and DynamicArticle:
* HandleUrlService: handles click events on the submission form by checking that the URL is valid. Sometimes we repeat ourselves elsewhere for simple URL checks, but alerts are made solely through this service to avoid duplication.
* ConfigService: handles (1) communication between the Angular application and the Flask API by by making GET requests in the appropriate format to receive JSON, and (2) passing of data between UrlSubmissionForm and DynamicArticle. This is a shared singleton service; queries by UrlSubmissionForm update the service's internal state to store the JSON returned by the last Flask API request and DynamicArticle subscribes to the service to get the stored JSON. This JSON is used by DynamicArticle to build its HTML on the SPA.

