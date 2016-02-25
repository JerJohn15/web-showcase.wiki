#Test Plan for stock-quotes-and-recco

##Introduction

This is a test plan for the Stock-Quotes-and-Recco project. As of now, it only covers testing conducted by the author, Jeremiah Johnson, but this could change in the near future. Both white and black box testing techniques are demonstrated here. The tests being performed currently are unit tests for the "Exchange Rates" component (within *ComponentsTest.js* in the *test* folder)  and the accessing of the values from the Open Exchange Rates API (within *serverTest.js*). I have categorized these tests as "component" and "server" tests.

These tests were conducted using the [Mocha](https://www.npmjs.com/package/mocha) package from the [Node JS](https://nodejs.org/en/) package manager.   

##Scope


###General

Describe what is being tested here (all functions of product, existing interfaces,
integration of all functions)

The tests which I have created can be broken down into two categories: component
and server tests. The component test, covers all of the tests which will be performed within the component, while the server test performs tests while it has a connection to the server.

The 'Exchange Rates' component, is the only component being tested as of the current writing of this test plan. The goal of it is to convert a user-inputted currency from US dollars to its evaluate foreign currency. It contains the following features:

- Two Input Fields (for entering in a US currency and displaying the converted output)
- A Select Option (for choosing a foreign currency)

The single server test being conducted is for validating the exchange rates data collected from the 'Open Exchange Rates' API. These include the base currency (USD) and each of the foreign currency values - European Euro (Euro), British Pound (BPD), and Japanese Yuan (Yuan) -.

###Tactics

The following is a list of how I planned on implementing both the Exchange Rate component and server tests:

**Note**: Where I insert the use of the word "Check", I am referring to the creation of an assertion.

**Open Exchange Rates Test**
a. Create a description for describing the test criteria.

1. Open a connection to the Open Exchange Rates API link

2. Retrieve all of the data from the API link.

3. Check if 'USD' value is contained within the JSON array.

4. Check if 'EUR', 'JPY', and 'GBP' are contained within the JSON array.

**Exchange Rates Test**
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

##Testing Strategy

###Unit Testing

####Definition

To perform these tests requires some knowledge of the Node JS package manager, JavaScript, and assertions. Other knowledge required includes the ability to troubleshoot and configure software.

Other than having Node JS, one needs to install the following Node packages:
-[Mocha](https://www.npmjs.com/package/mocha)
-JS Dom
-Expect
-react-addons-test-utils
-react
-React DOM
- Babel Core (this is Babel 6)

**Note:** Mocha by default does not contain DOM support when testing components, so
this is why JS DOM  is needed (refer to the description after the [renderIntoDocument](https://facebook.github.io/react/docs/test-utils.html) method in Facebook's TestUtils class). Babel core is required in order for the mocha test command to run correctly (see the [Running Tests](https://github.com/JerJohn15/stock-quotes-and-recco) section in the project README file for more information).

####Methodology

To run tests requires the use of the command:

```javascript
mocha --require test/setup.js --compilers js:babel-register
```

The 'setup.js' file contains the configuration of fake DOMs used in the simulation
of the 'Exchange Rates' component (see the **Note** in the previous section). When testing, the 'componentsTest' file is ran first, followed by the 'serverTest' file. The unit tests created follow the outline as described in the list from the **tactics** section. Both test files are located within the '[test](https://github.com/JerJohn15/stock-quotes-and-recco/tree/master/test)' folder of the main project. See the image below of the expected output of all unit tests:

![componentsTest](http://s10.postimg.org/b5cfd4yyh/Untitled_picture.png)
