# Technical Documentation – Assignment 2

## Overview

This project is an enhanced version of the Assignment 1 portfolio website. It introduces interactivity, dynamic content, and improved user experience using JavaScript.

---

## Dynamic Content Implementation

The Projects section includes a filtering feature that allows users to display projects based on selected categories such as Java, Web, or Team.

Each project is assigned a `data-category` attribute, and JavaScript is used to compare the selected filter with the project category. Projects that do not match are hidden, while matching projects remain visible.

---

## Data Handling

The website uses `localStorage` to store the user's theme preference (dark or light mode).

When the user selects a theme, the preference is saved locally in the browser. When the page is reloaded, the stored value is retrieved and applied automatically, ensuring a consistent user experience.

---

## User Interaction Features

Several interactive features were implemented:

- Show More / Show Less button in the About section to reveal additional content.
- Back to Top button that appears when the user scrolls down and allows smooth scrolling to the top.
- Contact form validation that checks for empty fields and validates the email format.
- Dynamic project filtering based on user-selected categories.

---

## Animation and Transitions

The website includes simple animations to improve user experience:

- Hover effects on buttons and cards
- Smooth transitions for color and layout changes
- Smooth scrolling behavior when navigating or using the Back to Top button

---

## Error Handling and User Feedback

The application provides clear feedback to the user:

- Displays error messages when form fields are empty or invalid
- Shows a success message when the form is submitted correctly
- Displays a message when no projects match the selected filter

---

## Responsive Design

Responsive design was implemented using:

- Flexbox for layout of navigation and sections
- CSS Grid for organizing skills and project cards
- Media queries to adjust layout for mobile and tablet devices

The layout adapts to different screen sizes, ensuring usability across desktop, tablet, and mobile.

---

## Testing

The website was tested using:

- Browser resizing
- Chrome DevTools device simulation
- Manual testing of all interactive features
- Validation of form behavior and theme persistence

---

## Conclusion

This project demonstrates clear improvement over Assignment 1 by introducing interactive features, handling user data, and improving the overall user experience using JavaScript.