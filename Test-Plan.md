#Test Plan for stock-quotes-and-recco

##Introduction

This is a test plan for the Stock-Quotes-and-Recco project. As of now, it only covers testing conducted by the author, Jeremiah Johnson, but this could change in the near future. The tests being performed currently are unit tests for the "Exchange Rates" component (within *ComponentsTest.js* in the *test* folder)  as well as data from the Open Exchange Rates API (in *serverTest.js*). I have categorized these tests as "component",  "server", and "automated" tests.

These tests were conducted using the [Mocha](https://www.npmjs.com/package/mocha), and [selenium webdriver](https://www.npmjs.com/package/selenium-webdriver) packages from the [Node JS](https://nodejs.org/en/) package manager.   

##Scope

###General

The tests which I have created can be broken down into the categories: component,
server, and automated tests. The component test, covers all of the tests which will be performed within the component, the server test performs tests while it has a connection to the server, and the automated tests generate tests that will cover component tests from the local host server.

The 'Exchange Rates' component, is the only component being tested (in the componentsTest file) as of the current writing of this test plan. The goal of it is to convert a user-inputted currency, from US dollars, to its equivalent foreign currency. It contains the following features:

- Two Input Fields (for entering in a US currency and displaying the converted output)
- A Select Option (for choosing a foreign currency)

The single server test being conducted is for validating the exchange rates data collected from the 'Open Exchange Rates' API. These include the base currency (USD) and each of the foreign currency values - European Euro (Euro), British Pound (BPD), and Japanese Yuan (Yuan) -.

The automated tests cover  unit tests that are performed when the local server has been connected. These include the ability to navigate to the Home page and every other page as displayed in the Navigation Bar header. The login and registration forms have been left out of this testing process.

###Tactics

Each test currently follows this criteria:

**For Unit Tests for the server**

1) Open a connection to the server

2) Retrieve the data from the server

3) Verify the contents of the retrieved data

**For Unit Tests with Mocha + JSDOM**

1) Render a component

2) Find existing data

3) Verify the contents of this existing data


**For Unit Tests with Selenium Web Driver**

1) Navigate to a page

2) Check for existing fields on page

3) Perform action sequences

##Testing Strategy

###Unit Testing

####Definition

To perform these tests requires knowledge of using the Node JS package manager, and how assertions work.

Other than having Node JS, one needs to install the following Node packages:

- Mocha

- JS Dom

- Expect

- react-addons-test-utils

- react

- React DOM

- Babel Core

- Selenium Webdriver

**Note:** Mocha by default does not contain DOM support when testing components, so
this is why JS DOM  is needed (refer to the description after the [renderIntoDocument](https://facebook.github.io/react/docs/test-utils.html) method in Facebook's TestUtils class). Babel core is required in order for the mocha test command to run correctly (see the [Running Tests](https://github.com/JerJohn15/stock-quotes-and-recco) section in the project README file for more information).  


####Methodology

###Test Cases

The following tables details each test case, from the files in the **Tests** and **Test** folders, and its expected result:

**Server Tests  (from serverTest)**

Test Case(s) | Steps | Expected Results | Status (Pass/Fail)
--------------|-------|------------------|-------
**Test Case** | **1.0 Retrieve Exchange Rates from API** |
1) | Navigate to the Open Exchange Rates API link |
2) | Check that USD dollar value is found. | The base value of 1 dollar. | **Pass**
3) | Check that Euro dollar value is found. | The European exchange rate value. | **Pass**
4) | Check that Japanese Yuan dollar value is found. | The Japanese Yuan exchange rate  value. | **Pass**
5) | Check that British Pound dollar value is found. | The British Pound exchange rate value. | **Pass**

**Exchange Rates Tests(from ComponentsTest)**

Test Case(s) | Steps | Expected Results | Status (Pass/Fail)
--------------|-------|------------------|-------
**Test Case** | **2.0 Exchange Rates Component Tests** |
1) | Check for a rendered Exchange Rates component | An existing  'Exchange Rates' component. | **Pass**
2) | Check for a selection menu | An existing selection menu. | **Pass**
3) | Check that the selection menu has four options | The length of the selection menu's choices is four. (empty, EUR, JPY, BPD) | **Pass**
4) | Check that the values of the drop-down menu are: EUR, GBP, and JPY. | Each foreign currency value should be found. | **Pass**
5) | Search for two input fields | Both input fields should be detected | **Pass**
6) | Check that a US Currency value has been entered in the first input field | The sample number should be detected as being entered within the input field. | **Pass**
7) | Check that a converted currency value is a number | The sample converted currency value, in the second input field, should be a number value. | **Pass**


**Automated Tests (from autoTests)**

Test Case(s) | Steps | Expected Results | Status (Pass/Fail)
--------------|-------|------------------|-------
**Test Case** | **3.0 Connecting to the Home Page** |
1) | Search for the Home Page Title. | The home page should exist by detecting it's page title "Stock Quotes and Recco Toy App" | **Pass**
2) | Search for the Navigation Bar header | The navigation bar header should exist by locating its div classname, NavBar. | **Pass**
3) | Navigate to StocksPage by clicking on link, StockPage, and checking for Stocks classname. | The mouse should click on the StocksPage link, in the navigation bar, and redirect to the StocksPage. This is verified by finding its div className, 'Stocks'. | **Pass**
**Test Case** | **4.0 Stock List Page** |
1) | Check for StockList Page title | The page title for the StockList page should be detected. | **Pass**
2) | Search for an input field by its tag ID. | A input field should be detected on the page. | **Pass**
3) | Search for a button by its tag ID. | A button should be detected on the page. | **Pass**
4) | Search for all stock options by its tag ID. | All stocks should be detected on the page. | **Pass**
5) | Navigate to the Study Page by clicking on its link and checking for its page title. | The mouse should click on the Study Page link in the navigation bar and find the Study Page  title by its className, "Study Tracker". | **Pass**
**Test Case** | **5.0 Study Page** |
1) | Find a button by searching its tag ID. | The button on the page should be found. | **Pass**
2) | Navigate to the Exchange Rates Page by clicking on its link and checking for it's title. | The mouse should find the link for the Currency Converter page, and click it. After the page has been navigated to, its page title should be found. | **Pass**
**Test Case** | **6.0 Exchange Rates Page** |
1) | Search for a selection menu by its tag id | The selection menu should be found | **Pass**
2) | Search for an input field for US currency by its tag id | The first input field should be found. | **Pass**
3) | Search for an input field for foreign currency by its tag id | The second input should be found. | **Pass**
4) | Navigate back to the Home Page by clicking on its link and checking for its title | The mouse should find and click the link to go to the homepage. After redirecting to the homepage, the 'Stock Quotes and Recco Toy App' page title should be detected. | **Pass**


###Demo

To run tests requires the use of the command:

```javascript
mocha --require test/setup.js --compilers js:babel-register
```

The 'setup.js' file contains the configuration of fake DOMs used in the simulation
of the 'Exchange Rates' component (see the **Note** in the previous section). When testing, the 'componentsTest' file is ran first, followed by the 'autoTests' file. The unit tests created follow the outline as described in the list from the **tactics** section. The test files are located within the '[test](https://github.com/JerJohn15/stock-quotes-and-recco/tree/master/test)' and [tests](https://github.com/JerJohn15/stock-quotes-and-recco/tree/master/tests) folders of the main project.

**Note:** Since  **Release v2.2**, I've added automated tests with Selenium. This caused some issues with the tests performed in **serverTest**. In order to run **serverTest** you will need to move it to the 'test' folder, move **autoTests** to the 'tests' folder, and run the test command in package.json. In a future update, I plan merging these tests inside autoTests.   

See the image below of the expected output for both component and automated tests:

![v2.4 Test](http://s8.postimg.org/qdocicuqt/selenium_v2_4.png)

For component test output results refer to
[this](http://s10.postimg.org/b5cfd4yyh/Untitled_picture.png) image.
