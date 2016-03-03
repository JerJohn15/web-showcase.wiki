#Test Plan for stock-quotes-and-recco

##Introduction

This is a test plan for the Stock-Quotes-and-Recco project. As of now, it only covers testing conducted by the author, Jeremiah Johnson, but this could change in the near future. Both white and black box testing techniques are demonstrated here. The tests being performed currently are unit tests for the "Exchange Rates" component (within *ComponentsTest.js* in the *test* folder)  as well as data from the Open Exchange Rates API (in *serverTest.js*). I have categorized these tests as "component",  "server", and "automated" tests.

These tests were conducted using the [Mocha](https://www.npmjs.com/package/mocha), and [selenium webdriver](https://www.npmjs.com/package/selenium-webdriver) packages from the [Node JS](https://nodejs.org/en/) package manager.   

##Scope

###General

The tests which I have created can be broken down into the categories: component,
server, and automated tests. The component test, covers all of the tests which will be performed within the component, the server test performs tests while it has a connection to the server, and the automated tests generate tests that will cover component tests from the local host server.

The 'Exchange Rates' component, is the only component being tested (in the componentsTest file) as of the current writing of this test plan. The goal of it is to convert a user-inputted currency from US dollars to its evaluate foreign currency. It contains the following features:

- Two Input Fields (for entering in a US currency and displaying the converted output)
- A Select Option (for choosing a foreign currency)

The single server test being conducted is for validating the exchange rates data collected from the 'Open Exchange Rates' API. These include the base currency (USD) and each of the foreign currency values - European Euro (Euro), British Pound (BPD), and Japanese Yuan (Yuan) -.

The automated tests cover  unit tests that are performed when the local server has been connected. These include the ability to navigate to the Home page and each other page as displayed in the Navigation Bar header. The login and registration forms are not being tested at the moment.

###Tactics

The following is a list of how I planned on implementing each test:

**Note**: Where I insert the use of the word "Check", I am referring to the creation of an assertion.

**Open Exchange Rates Test**

a. Create a description for describing the test criteria.

1. Open a connection to the Open Exchange Rates API link

2. Retrieve all of the data from the API link.

3. Check if 'USD' value is contained within the JSON array.

4. Check if 'EUR', 'JPY', and 'GBP' are contained within the JSON array.



**Exchange Rates Tests**

a. Create a description for describing the existence of the Exchange Rates component.

1. Render the Exchange Rates component.

2. Check if the Exchange Rates component exists.



b. Create a description for describing the existence of a select menu and all choices within it (including the default null value).

1. Find the rendered DOM component with the **select** tag.

2. Find all rendered DOM components with the **option** tag.  

4. Check if **select** and each **option** tag exists.



c. Create a description for describing the name of the values found within the selection menu.

1. Find all rendered DOM components with the **option** tag.  

2. Search for each foreign rate name, set the value of each rate in a variable, and simulate a DOM action event for this value.

3. Check that the simulated value matches the value searched for.



d. Create a description for describing the existence of both input fields.

1. Search for all **Input** field tags.

2. Check that these found input tags exist.



e. Create a description for describing the recorded value of an inputted US currency.

1. Search for all **Input** field tags.

2. Retrieve the first input field and check for a specific value within the array.

3. Simulate the value inside of the **Input** field.

4. Check if the simulated value is equal to the specific value found within the array.



f. Create a description for describing that the converted currency is a number.

1. Search for all **Input** field tags.

2.  Retrieve the first input field and check for a specific value within the array.

3. Simulate the value inside of the **Input** field.

4. Check if the simulated value is not a string.

**Automated Tests**

1. Using a BEFORE hook, create an instance of the driver and set the settings for, the browser being test (FireFox), as well as the local server.

2. Using a AFTER hook, set the settings for closing the browser driver.

**Note:** Both these will be created before each individual tests.

3. Perform Unit Tests

A. Create a description for describing the Home Page Tests.


a. Create a description for describing that the Home Page should be navigated to.

1. Search for the title of the Home Page.

2. Check that page title exists.

b. Create a description for checking the Navigation Bar.

1. Search for the **<div>** with the className **NavBar**.

2. Check that the Navigation Bar header exists.

c. Create a description for navigating to the Stock List page.

1. Search for the **StockPage** className in React-Router's  **link** tag.

2. Check that the Stock Page has been navigated to.



B. Create a description for describing the Stock List Page Tests.


a. Create a description for describing that the Stock List Page should have a title.

1. Search for title with Stock List.

2. Check that the page title exists.


b. Create a description for an existing input field, button, and stocks.

1. Check that an input field, and buttons exist.


c. Create a description for navigating to the Study Tracker Page.

1. Search for the **StudyPage** className in React-Router's  **link** tag.

2. Check that Study Page exists.

C. Create a description for describing the Study Tracker Page Tests.

a. Create a description for checking an existing button.

1. Check that a button exists.

b. Create a description for navigating to the Currency Converter Page.

1. Search for the ExRatesPage className in React-Router's **link** tag.

2. Check that Currency Converter title exists.


D. Create a description for describing the Currency Converter Page Tests.

a. Create a description for describing the rendered menu and input fields.

1. Check that selection menu and input fields exists.

b. Create a description for navigating back to the Home Page.

1. Search for HomePage link.

2. Check that title page exists.


4. Close server connection.

##Testing Strategy

###Unit Testing

####Definition

To perform these tests requires some knowledge of the Node JS package manager, JavaScript, and assertions. Other knowledge required includes the ability to troubleshoot and configure software.

Other than having Node JS, one needs to install the following Node packages:

- Mocha

- JS Dom

- Expect

- react-addons-test-utils

- react

- React DOM

- Babel Core (this is Babel 6)

- Selenium Webdriver

**Note:** Mocha by default does not contain DOM support when testing components, so
this is why JS DOM  is needed (refer to the description after the [renderIntoDocument](https://facebook.github.io/react/docs/test-utils.html) method in Facebook's TestUtils class). Babel core is required in order for the mocha test command to run correctly (see the [Running Tests](https://github.com/JerJohn15/stock-quotes-and-recco) section in the project README file for more information).  


####Methodology

To run tests requires the use of the command:

```javascript
mocha --require test/setup.js --compilers js:babel-register
```

The 'setup.js' file contains the configuration of fake DOMs used in the simulation
of the 'Exchange Rates' component (see the **Note** in the previous section). When testing, the 'componentsTest' file is ran first, followed by the 'autoTests' file. The unit tests created follow the outline as described in the list from the **tactics** section. The test files are located within the '[test](https://github.com/JerJohn15/stock-quotes-and-recco/tree/master/test)' and [tests](https://github.com/JerJohn15/stock-quotes-and-recco/tree/master/tests) folders of the main project.

**Note:** Since  **Release v2.2**, I've added automated tests with Selenium. This caused some issues with the tests performed in **serverTest**. In order to run **serverTest** you will need to move it to the 'test' folder, move **autoTests** to the 'tests' folder, and run the test command in package.json. In a future update, I plan merging these tests inside autoTests.   

See the image below of the expected output for both component and automated tests:

![v2.2 Test](http://s11.postimg.org/6vhiszr8z/selenium_tests_v2_2.png)

For component test output results refer to
[this](http://s10.postimg.org/b5cfd4yyh/Untitled_picture.png) image.


#Features Not Being Tested
