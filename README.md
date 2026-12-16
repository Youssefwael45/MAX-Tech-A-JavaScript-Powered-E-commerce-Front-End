# 🛒 MAX-Tech: Interactive E-commerce Front-End (HTML · CSS · jQuery)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?logo=jquery&logoColor=white)

A complete multi-page storefront for a computer and tech store.
It has product filtering, a working cart with live totals, product options that change the price, real-time form validation, and a smart checkout form.
Everything runs client-side in **HTML, CSS and JavaScript/jQuery**.

### 🔗 [Live Demo](https://youssefwael45.github.io/MAX-Tech-A-JavaScript-Powered-E-commerce-Front-End/)

---

## 🗺️ Site Map & User Flow

```mermaid
flowchart LR
    I[🏠 index.html<br/>greeting · banner · categories] --> S[🛍️ shop.html<br/>filter · hover images]
    S --> D[📦 shop-single.html<br/>gallery · options → price]
    D --> C[🛒 cart.html<br/>qty · remove · live total]
    C --> P[💳 payment.html<br/>city → state/zip · card format]
    I --> A[about.html]
    I --> CT[contact.html]
    I --> SI[sign-in.html] <--> SU[sign-up.html<br/>real-time validation]
    JS[[main.js + jQuery]] -.-> S & D & C & P & SU
```

---

## ✨ Features

### 1. **Homepage**
-   **Dynamic Greeting:** Welcomes users with a "Good morning," "Good day," or "Good evening" message based on their local time.
-   **Interactive Animations:** Engaging "pulse" animation on the main banner and subtle animations on page load.
-   **Product & Category Previews:** Sections to showcase featured products and main shopping categories.
-   **Functional Search Bar:** A clickable search icon reveals an animated search bar in the navigation.

### 2. **Shop Page**
-   **Product Filtering:** Users can filter products by categories (Laptops, Components, Accessories).
-   **Interactive Product Cards:** Hover effects on product cards to display more information or change appearance.
-   **Dynamic Image Change:** Product images change on hover to give users a better look.
-   **"Out of Stock" Alerts:** A clear alert system for unavailable products.

### 3. **Product Detail Page**
-   **Image Gallery:** A main image with clickable thumbnails to view the product from different angles.
-   **Dynamic Pricing:** The price updates automatically when a user selects different product options (e.g., changing RAM or SSD).
-   **Quantity Selector:** Users can increase or decrease the quantity, with the price updating in real-time.
-   **Add to Cart:** A functional "Add to Cart" button that updates the cart item count in the navigation bar.

### 4. **Shopping Cart**
-   **Full Cart Management:** Users can view all added items, update quantities, or remove items.
-   **Live Price Calculation:** The total cart price is automatically recalculated when quantities change or items are removed.
-   **Out of Stock Status:** The "Proceed to Checkout" action can trigger a visual "out of stock" warning on specific items.

### 5. **User Authentication Forms (Sign-In & Sign-Up)**
-   **Real-time Form Validation:** Instant feedback for users when filling out forms. It validates:
    -   Name (cannot be empty).
    -   Email format.
    -   Age (must be at least 12 years old).
    -   Password strength (must contain letters, numbers, and be at least 6 characters).
    -   Password confirmation (passwords must match).
-   **Interactive UI:** Input fields change color on focus and blur for a better user experience.

### 6. **Payment Page**
-   **Smart Form Fields:** The "State" and "Zip" fields are automatically filled based on the "City" selected by the user (for major Egyptian cities).
-   **Conditional Logic:** The credit card information section only appears if the "Credit Card" payment option is selected.
-   **Email & Credit Card Validation:** Real-time validation for email format and automatic formatting for credit card numbers (adding spaces every 4 digits).

---

## 🧰 Tech Stack
- **HTML5:** 9 pages with semantic markup
- **CSS3:** responsive layout, animations, and separate auth stylesheets
- **JavaScript (ES6):** cart math, validation and DOM updates
- **jQuery:** events, animations and filtering

## 📁 Structure
```
├── index.html · shop.html · shop-single.html · cart.html · payment.html
├── about.html · contact.html · sign-in.html · sign-up.html
├── main.js
└── assets/
    ├── css/   # styles.css, authin.css, authup.css
    └── img/
```

---

## 📸 Screenshots

**Homepage with Dynamic Elements**

<img src="https://github.com/user-attachments/assets/bb70d6de-7b26-490d-865a-fa87eb8f4ad1" alt="Homepage with Dynamic Elements" width="800"/>

**Shop Page with Filtering and Hover Effects**

<img src="https://github.com/user-attachments/assets/d81e7d72-9d10-4a76-82b6-3c33c965ca83" alt="Shop Page with Filtering and Hover Effects" width="800"/>

**Dynamic Product Page with Price Updates**

<img src="https://github.com/user-attachments/assets/015657f4-cc4d-4c0f-ae9b-6f8324df2bc0" alt="Dynamic Product Page with Price Updates" width="800"/>

**Sign-Up Form with Real-time Validation**

<img src="https://github.com/user-attachments/assets/a140b0e5-6973-4581-bbae-6b408c567d68" alt="Sign-Up Form with Real-time Validation" width="800"/>

---

## 👤 Author

**Youssef Wael Mahmoud**
[GitHub @Youssefwael45](https://github.com/Youssefwael45) · [LinkedIn](https://www.linkedin.com/in/youssef-wael-datascience)
