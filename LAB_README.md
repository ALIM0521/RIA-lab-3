# MboaChop Web — Lab 3

## Introduction

In this third lab, I continued developing the MboaChop Web project from Lab 2.

The main objective was to understand how the DOM, browser events and accessibility work together when building an interactive web page.

## What I Worked On

I added a customer basket page called `basket.html`.

The page allows users to interact with their basket through a simple interface. I used the JavaScript DOM to display and update basket information.

I also worked on:

- Selecting and manipulating HTML elements.
- Handling browser events.
- Understanding event propagation, including capture, target and bubble phases.
- Using event delegation to manage user interactions.
- Creating custom events to communicate basket changes.
- Displaying messages through a live region.
- Improving keyboard navigation.
- Managing focus when an item is removed.
- Checking accessibility using automated rules and colour contrast calculations.

I used tests to check the page structure, keyboard interactions and accessibility-related behaviour.

## Technologies Used

- HTML
- CSS
- TypeScript
- JavaScript DOM API
- Node.js
- npm
- Vite
- Vitest
- Testing Library

## Project Structure

- `basket.html`: Contains the customer basket page.
- `public/basket.css`: Contains the styles and colour definitions.
- `src/customer.ts`: Loads the product data and starts the basket interface.
- `src/widget/`: Contains the different functions used to display and manage the basket.
- `src/lab/propagation.ts`: Contains the event propagation experiment.
- `src/a11y/`: Contains accessibility checks and colour contrast calculations.
- `src/checkpoints/unit3/`: Contains the tests for this lab.
- `steps/`: Contains the different versions of files used during the lab.
- `exercises/`: Contains the practical exercise solutions.
- `pitfalls/`: Contains examples of common mistakes.

## How to Run the Project

To install the dependencies:

    npm ci

To run the tests:

    npm test

To check the TypeScript code:

    npm run typecheck

To start the development server:

    npm run dev

The basket page can be accessed at:

    http://localhost:5173/basket.html

The menu page from the previous labs is available at:

    http://localhost:5173/

To build the project:

    npm run build

## Conclusion

In this lab, I learned how to make a web page interactive using the DOM and browser events. I also understood the importance of accessibility, especially for users who navigate with a keyboard or use assistive technologies.

This lab helped me improve my understanding of how to create web interfaces that are both interactive and accessible.
