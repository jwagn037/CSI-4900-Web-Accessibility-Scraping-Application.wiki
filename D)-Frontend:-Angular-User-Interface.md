# Description
The WUI (WASA User Interface) is an SPA (Single Page Application) capable of receiving a target URL from the user, querying the Flask web scraping API for a JSON representation of that webpage, and building an accessible version of the webpage from the provided JSON displayed on the user's browser.

The purpose of this page is to provide technical details on the WUI. See [E) Frontend: Accessibility Compliance](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/E\)-Frontend:-Accessibility-Compliance) for a detailed explanation on the WUI's accessibility features.

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/a6124331-e9ba-4e56-9f12-0ec76780442b)

# Frontend frameworks

## Angular

Angular was selected as the frontend framework for this project.

Angular was selected to support this project because it is a well-defined, well-supported framework, with an active development team continually improving it (i.e. it is unlikely to become "abandonware.") Second to that, I had some experience working with Angular already. Angular's component-driven design also helps to maintain separation of concerns between the frontend and backend API.

## Tailwind CSS

Tailwind CSS is a "utility-first CSS framework" which provides a litany of predefined classes for defining element styling [1]. Whereas a CSS library such as bootstrap provides a component library which can be styled using vanilla CSS, Tailwind was selected because it is highly customizable without heavily modifying .css files. Customizability is a concern for this project in order to maximize accessibility for the greatest number of users.

# Project architecture

The totality of the Angular framework is out of scope of this documentation. However, to effectively understand how WASA is implemented on the frontend, some base-level understanding of the Angular framework is necessary.

_Components_ and _services_ are the molecules binding each and every Angular application together. Angular takes a highly modular approach to project organization, which promotes consistency across the project. Recall that this consistency was an advantage we considered when selecting Angular. However, consistency comes at a cost: if one does not understand the purpose and structure of components and services, then making changes to an existing Angular project is difficult.

## Components
Components are custom, reusable elements defined by the programmer. In an Angular project, these elements are each made up of four files:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/a5aacda4-dccf-4330-98ca-cdf6cac2e640)

Two of these files are essential for the reader's understanding of _this_ project. The first is a .html file, containing markup to represent the component in a user's browser. Angular components can be re-used in the HTML markup of another component wherever the programmer places some shorthand referring to the component. For example, in the Landing component we specify to use the UrlSubmissionForm component in the following line of HTML markup:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/0751646b-9fa6-4b60-a08d-c1b587620002)

Wherever we use this shorthand, the markup contained in the referenced component's HTML file will be generated in-place of the shorthand. This is like telling Angular: "put X component here!"

When the Landing component rendered, the shorthand showed above will be replaced the the 21 lines of HTML associated with the UrlSubmissionForm component:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/f2cb9f2a-5eb1-4271-948a-15640940ce46)

Do not bother trying to read the text contained in the image above. The specific HTML of this component is not what matters here. The main point is that components allow the programmer to re-use their work, in addition to providing the programmer with a convenient way to group related elements together when these element groups are meant to form a cohesive, re-usable element on the page. For example, we might construct a component for a navbar, calculator, or input form, since these elements are likely to be re-used across the application. This is just one example of how Angular enforces consistency across the application.

The second important Component file to understand is the TypeScript file, which defines behaviour for each component. Components are nouns, meaning "things that take and respond to stimulus from the user." The component's TypeScript file defines how each component should act in the presence of this stimulus. Bearing on the "noun" analogy, this TypeScript files defines the "verbs" of the components, its actions and behaviour upon receiving input or data.

The final two files associated with a component specify custom css styling for each component. These are important for understanding how to use Angular to design your own project, but not to understand WASA. We specifically avoided defining custom component css since this inherently leads to inconsistent styling between components, which can lead to violation of various accessibility criteria explored in the next section (See: [E) Frontend: Accessibility Compliance](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/E\)-Frontend:-Accessibility-Compliance)).

The Angular SPA consists of four components:
* App: a root component which is first loaded upon visiting the WUI. One commonly used strategy (also adopted by this project) is to use this component for routing between components and nothing else.
* Landing: a simple landing page consisting of the components UrlSubmission and DynamicArticle.
* UrlSubmissionForm: used for getting target URLs from the user and querying the Flask API for the resultant JSON described in [Backend: Flask Scraping API](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/wiki/Flask-Scraping-API).
* DynamicArticle: for dynamically generating accessible articles from JSON retrieved by UrlSubmissionForm.

The App component is not visible to the user. The following diagram illustrates where each component appears on the page:

![313502973-a6124331-e9ba-4e56-9f12-0ec76780442b](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/839b0f82-e246-4cba-b60a-23340a0d33d1)

## Services

The second Angular entity to understand are services. Services are more abstract than components in the sense that they do not define "things on the page" as opposed to providing functions an application depends on to operate properly. Components access services to do work. To make a real-world analogy: if you were an Angular component, then your mechanic is an Angular service whom you call upon to take your broken car and provide you with a fixed car.

Often, we would like to keep as much component logic as possible located in the component TypeScript file defining its behaviour. Sometimes this is the right approach because it can improve application maintainability for simple applications. It is easy to check where a single component's logic is located, because in Angular, it is always located in the component's TypeScript file.

However, there are many cases where this can be counterproductive.

An Angular service can perform a wide array of tasks. Some of these could be validating input, performing complex calculations, or accessing data from a server. These are common tasks! If we placed this logic inside each component, then we are doing more work than we have to. Worse, some components may handle these tasks differently when we do not want them to. What if we correct an error in one component's calculation logic without knowing that another component uses the same code? By placing all of this logic on a single callable service, we ensure that each component always uses unified logic for the same task.

Using a real example, imagine if an application contained multiple form components with complex validation methods. Repeating this validation code on each component is unmaintainable. Changes to one form's validation logic would need to be manually applied to every other component using the same logic (and locating these components on a large project is hard.) Not only are we repeating work, but it is easy to make a mistake and fail to update a component's bad logic.

If each form component called the same service instead, then the work involved to fix a small bug is easy. The programmer simply updates the single service responsible for this logic and every component will use this updated logic.

The WUI uses two service classes exist to facilitate different operations by UrlSubmissionForm and DynamicArticle:
* HandleUrlService: handles click events on the submission form by checking that the URL is valid. Alerts for invalid submissions are solely generated here to avoid duplication.
* ConfigService: handles communication between the frontend and the Flask API. This includes making GET requests in the appropriate format and returning the returns JSON to components that need it, i.e. UrlSubmissionForm and DynamicArticle. This is a shared singleton service based on an observer pattern. Queries issued by UrlSubmissionForm update the service's internal state to store the JSON returned by the most recent Flask API request. DynamicArticle subscribes to the service to receive this stored JSON whenever it is updated. DynamicArticle uses this JSON to generate an article for the user to read.

[1] https://tailwindcss.com/