# Description
The WUI (WASA User Interface) is an SPA (Single Page Application) capable of receiving a target URL from the user, querying the Flask web scraping API for a JSON representation of that webpage, and building an accessible version of the webpage from the provided JSON displayed on the user's browser.

The purpose of this page is to provide technical details on the WUI. See [E) Frontend: Accessibility Compliance](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/E)-Frontend:-Accessibility-Compliance#-144-resize-text) for a detailed explanation on the WUI's accessibility features.

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/a6124331-e9ba-4e56-9f12-0ec76780442b)

# Frontend frameworks

## Angular

Angular was selected as the frontend framework for this project.

Angular was selected to support this project because it is a well-defined, well-supported framework, with an active development team continually improving it (i.e. it is unlikely to become "abandonware.") Second to that, I had some experience working with Angular already. Angular's component-driven design also helps to maintain separation of concerns between the frontend and backend API.

## Tailwind CSS

Tailwind CSS is a "utility-first CSS framework" which provides a litany of predefined classes for defining element styling [1]. Whereas a CSS library such as bootstrap provides a component library which can be styled using vanilla CSS, Tailwind was selected because it is highly customizable without heavily modifying .css files. Customizability is a concern for this project in order to maximize accessibility for the greatest number of users.

# Project architecture
The Angular SPA consists of four components:
* App: the root component responsible for routing between components.
* Landing: a simple landing page consisting of the components UrlSubmission and DynamicArticle.
* UrlSubmissionForm: used for getting target URLs from the user and querying the Flask API for the resultant JSON described in [Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/Flask-Scraping-API).
* DynamicArticle: for dynamically generating accessible articles from JSON retrieved by UrlSubmissionForm.

In addition, two service classes exist to facilitate different operations by UrlSubmissionForm and DynamicArticle:
* HandleUrlService: handles click events on the submission form by checking that the URL is valid. Sometimes we repeat ourselves elsewhere for simple URL checks, but alerts are made solely through this service to avoid duplication.
* ConfigService: handles (1) communication between the Angular application and the Flask API by by making GET requests in the appropriate format to receive JSON, and (2) passing of data between UrlSubmissionForm and DynamicArticle. This is a shared singleton service; queries by UrlSubmissionForm update the service's internal state to store the JSON returned by the last Flask API request and DynamicArticle subscribes to the service to get the stored JSON. This JSON is used by DynamicArticle to build its HTML on the SPA.

# Sources
[1] https://tailwindcss.com/