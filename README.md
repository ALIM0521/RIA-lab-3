
# Lab 3 — DOM, Events and Accessibility

## 1. Introduction

In this lab, I continued developing the MboaChop Web application by focusing on DOM manipulation, event handling, and accessibility.

I worked on the customer basket interface, using native browser APIs to display products, manage user interactions, and improve keyboard navigation and accessibility.

## 2. Objectives

The main objectives of this lab were to:

- Create a separate basket page.
- Use semantic HTML elements.
- Manipulate the DOM using JavaScript and TypeScript.
- Display catalogue products and basket items.
- Understand event capturing and bubbling.
- Implement event delegation.
- Create and handle custom events.
- Display accessible status messages.
- Implement keyboard navigation.
- Manage focus when basket items are removed.
- Improve accessible names and roles.
- Check colour contrast.
- Test the application and generate a production build.

## 3. Technologies and Tools

- HTML5
- CSS3
- JavaScript
- TypeScript
- DOM API
- Node.js
- npm
- Vite
- Vitest
- Testing Library
- jsdom

## 4. Project Structure

- `basket.html`: Contains the customer basket page.
- `public/basket.css`: Contains the basket page styles.
- `src/customer.ts`: Loads application data and initializes the basket interface.
- `src/widget/`: Contains DOM helpers, basket rendering, event handling, and keyboard navigation.
- `src/lab/`: Contains event propagation experiments.
- `src/a11y/`: Contains accessibility utilities and colour-contrast calculations.
- `src/checkpoints/`: Contains tests for the lab.
- `steps/`: Contains files related to the different development steps.

## 5. Installation and Execution

To install dependencies:

```bash
npm install
```

To run the tests:

```bash
npm test
```

To check TypeScript:

```bash
npm run typecheck
```

To start the development server:

```bash
npm run dev
```

To generate the production build:

```bash
npm run build
```

The main menu page is available at `/`, while the customer basket page is available at `/basket.html`.

## 6. Conclusion

This lab helped me understand how to create interactive web interfaces using the DOM and browser events. I also gained practical experience with keyboard navigation, focus management, semantic HTML, and accessibility principles.
