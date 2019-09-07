Wiki:
Implementation of the Lab 3 consists of Login page creation, URL routes for getting the caloric information about the item and voice output for the searched information.

The Login page appears on running the project. 

Prior to that npm install command is run to install necessary packages. 

Sign Up component :

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/Signup%20page.jpeg)


The signup page will ask for the details about the name, email ID, username and password. 
We defined the signup as a component with html and css view for the signup page. We included a logic to match the password as we defined the retype section to validate the password entered, We also defined a submit function to submit the username and password to the local storage.

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/signup-component.htm.jpeg)

Sign in component :

The sign-in page accepts the username and password for authenticating the registered users. Since we stored the username and password on the local storage, we defined a checkLogin() function to check the username and password exist in local storage and validate the login.
We also defined an exception, If the login ID and password don't exist in the local storage. 

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/signin-component.htm.jpeg)

Home page:

Once the login credentials are validated, the browser prompts that the login was success as 
below UI.

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/home%20page.jpeg)

Once the login is success, the router module will redirect the page to the home page. 
The home page UI has a Nutritional Details heading and accepts the input of the item name from the Enter Item name placeholder. Once the get nutrition details button is clicked, it will get the caloric information in K Calories and serving size of the item in grams. You will also hear the voice output of the values.

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/home-component.ts.jpeg)

In order to get the caloric values, we defined a function in the home component that will do a API call with the item name to the nutritionix platform. In order to get the voice output of the result, we used responsivevoice API. We supplied the API with the output information and it will convert the text output to the voice output. 

The below UI displays the output of the request. We also included the signout feature if the user whats to signout from the App

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/results.jpeg)

We defined all of the above home page UI as the home component. You can see the hom.component.ts file has the backend logic to do the api call to the nitrionix platform. We have created a API Key ID and a App id from the nitrionix website.

Once you press the signout button , the UI will redirect back to sign in page

![](https://github.com/hvbilla/ASE-ICP2/blob/master/Documentation/login.jpeg)