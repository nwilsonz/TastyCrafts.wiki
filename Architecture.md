**This page describes the architectural design of my project**

**1. All the languages/frameworks/libraries/services/APIs I plan to use.**
- This will be a web application written primarily in TypeScript. I will utilize the Ionic Framework, the JavaScript library React, and Ionic's UI Components Library to develop the web app.
- Furthermore, I will make use of the React Testing Library and the Selenium Webdriver for testing my code.
- I will use Firebase Realtime Database as my database to store data and Firebase Authentication for user accounts.

**2. What package/build manager will I use?**
- I will use npm as my package/build Manager for this app. 

**3. How will your web app maintain state?**

- My website will maintain state through the Firebase Realtime Database and Firebase Authentication.
- However, there may be many instances where I need to maintain state in memory. For example, I may need to utilize the React useState hook to manage local state in some of my components. This will likely lead to also utilizing local storage in the browser.

**4. Are you using a db-backend?**
- Firebase Realtime Database will be my db-backend. It does not have schema, but rather it is structured as a JSON tree. I will post it here when it is ready.
