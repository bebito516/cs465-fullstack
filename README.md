# cs465-fullstack
CS-465 Full Stack Development with MEAN


# Architecture
Compare and contrast the types of frontend development you used in your full stack project, including Express HTML, JavaScript, and the single-page application (SPA).

Throughout the full stack project, the frontend was developed utilizing Express HTML, JavaScript, and single-page application (SPA). The express HTML provided a server side rendering using handlebars which allowed better performance and SEO. JavaScript brings logic to the application by making button clicks functional. SPA works alongside JavaScript to create a dynamic render for changing content without the need of a full page reload. Together they can build a functional RESTful API for displaying data. 

Why did the backend use a NoSQL MongoDB database?

MongoDB is a great choice because of its flexible schema. MongoDB stores data using JSON files, which is good for adaptability during development stage. It is designed to scale across multiple servers, handling massive data movement. 


# Functionality
How is JSON different from Javascript and how does JSON tie together the frontend and backend development pieces?

JSON handled the application’s stored data and JavaScript handled the logic across the stack. JSON is a data format and can exchange data between frontend and backend the application. They both work together by enabling this communication between each side by sending JSON string through an API call. JavaScript then picks up the JSON string and converts it back to JavaScript for rendering. 

Provide instances in the full stack process when you refactored code to improve functionality and efficiencies, and name the benefits that come from reusable user interface (UI) components.

There was instances when Angular components where created for reusability reducing duplicate code. Some of the components were trip listing, trip card, navigation bar, and components to add/edit/delete trips. Switching over to handlebars during frontend development also made it efficient with templates.  


# Testing
Methods for request and retrieval necessitate various types of API testing of endpoints, in addition to the difficulties of testing with added layers of security. Explain your understanding of methods, endpoints, and security in a full stack application.

In the development stage it was important to test out each method for requesting and retrieving data from the server. I was able to get an understanding of how to use GET, POST, PUT, and DELETE methods. The use of Postman program helps visually see the endpoint reactions to each process. Security in the stack application was crucial to test the different layers involved. When testing authentication, it was important for an updated token as it only was authorized for an hour.


# Reflection
How has this course helped you in reaching your professional goals? What skills have you learned, developed, or mastered in this course to help you become a more marketable candidate in your career field?

It was beneficial to get hands-on in building a full stack application from start to finish as I got to understand how much goes into a program and not just a html page. The development helped me gain experience with MEAN stack practices to work on frontend, and backend side of the application. In the end, it was important to comprehend how each component work together making the UI feel smooth, and secure. 
