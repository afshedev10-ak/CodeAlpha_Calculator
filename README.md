# 🧮 Calculator App - CodeAlpha Internship Project

A fully functional, responsive calculator web application built with **HTML, CSS, and JavaScript**. This project demonstrates clean code architecture, accessibility best practices, and modern UI design principles.

---

## ✨ Features

- ✅ **Basic Arithmetic Operations** — Addition, Subtraction, Multiplication, Division
- ✅ **Chained Operations** — Perform multiple calculations without pressing equals
- ✅ **Decimal Support** — Work with decimal numbers
- ✅ **Error Handling** — Division by zero protection with user-friendly messages
- ✅ **Keyboard Support** — Full keyboard navigation (numbers, operators, Enter, Backspace, Escape)
- ✅ **Responsive Design** — Works seamlessly on mobile, tablet, and desktop
- ✅ **Accessibility Focused** — ARIA labels, screen reader support, keyboard navigation
- ✅ **Beautiful UI** — Neomorphism design with smooth animations and transitions
- ✅ **Live Expression Display** — Shows current math expression above the result

---

## 🎯 How to Use

### Mouse/Touch:
1. Click number buttons to enter digits
2. Click an operator button (+, -, ×, ÷)
3. Enter the second number
4. Press = to see the result
5. Use AC to clear all, DEL to delete last digit

### Keyboard:
- **Numbers:** Press 0-9
- **Operators:** Press +, -, *, /
- **Calculate:** Press Enter or =
- **Delete:** Press Backspace
- **Clear:** Press Escape or Delete
- **Decimal:** Press .

---

## 📁 Project Structure

```
├── index.html          # Page structure & HTML layout
├── style.css           # Styling & responsive design
├── script.js           # Calculator logic & functionality
├── README.md           # This file


---

## 🚀 Live Demo

**[View Calculator Live](https://codealpha-calculator.netlify.app/)**
*Or open `index.html` directly in your browser*

---

## 📝 File Breakdown

### 1. **index.html** — Page Structure
- Semantic HTML5 structure
- Bootstrap CDN for responsive grid system
- Accessibility attributes (ARIA labels, roles, aria-live)
- Calculator display with expression area
- 16-button grid layout (0-9, operators, decimal, clear, delete, equals)

### 2. **style.css** — Styling & Layout
- **Design:** Neomorphism (soft shadow aesthetic)
- **Colors:** Sky blue palette with white accents
- **Typography:** Outfit font for buttons, JetBrains Mono for display
- **Layout:** CSS Grid for responsive 4-column button layout
- **Responsive:** Media queries for mobile (375px), tablet (480px), and desktop (1024px+)
- **Animations:** Smooth transitions and button press effects
- **Accessibility:** Supports reduced motion preferences

### 3. **script.js** — Calculator Logic
- **State Management:** Tracks firstNumber, secondNumber, operator, and screen state
- **Functions:**
  - `appendNumber()` — Add digits to the current number
  - `appendDecimal()` — Add decimal point (prevents multiple decimals)
  - `setOperator()` — Set math operator
  - `calculate()` — Perform calculation
  - `clearDisplay()` — Reset calculator to initial state
  - `deleteLast()` — Remove last digit
  - `updateExpression()` — Display current math expression
  - `showError()` / `hideError()` — Handle error messages
- **Keyboard Support:** Full keyboard event listener for all operations
- **Precision:** Uses `.toPrecision(10)` to prevent floating-point errors

---

## 🔧 Technologies Used

- **HTML5** — Semantic markup with accessibility attributes
- **CSS3** — Flexbox, Grid, custom properties (variables), media queries
- **JavaScript (ES6+)** — Strict mode, arrow functions, template literals
- **Bootstrap 5** — CDN for responsive utilities
- **Google Fonts** — Outfit & JetBrains Mono fonts

---

## 🎨 Design Highlights

- **Neomorphism Design:** Modern soft shadow aesthetic instead of traditional borders
- **Color Scheme:** Calming sky blue palette (#b7d0e0, #eaf4fb)
- **Operator Colors:** Function buttons in light blue, operators in deeper blue
- **Gradient Equals Button:** Eye-catching gradient for primary action
- **Smooth Interactions:** Hover, active, and focus states for all buttons
- **Mobile First:** Fully responsive with optimized layouts for all screen sizes

---

## 💡 Code Quality

✅ **Best Practices Used:**
- `'use strict'` mode for safer JavaScript
- Semantic HTML structure
- CSS variables for maintainable design
- Clean function separation of concerns
- Proper error handling & validation
- No external dependencies (Bootstrap via CDN only)
- Accessibility-first approach (ARIA labels, keyboard support)

---

## 📱 Browser Support

- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## 🎓 Learning Outcomes

This project demonstrates:
- DOM manipulation and event handling
- State management in JavaScript
- Responsive CSS design
- Accessibility principles (WCAG)
- Error handling and validation
- User experience (UX) design
- Clean code practices

---

## 📞 About

**Project Type:** CodeAlpha Internship Project  
**Created:** 2026  
**License:** No License

---

This project was developed as part of my internship at CodeAlpha
