# College Lab Materials Supply System

## About the Project

This is a simple web-based project for managing materials in a college
laboratory or store.

The system helps the lab store in-charge keep track of available items,
issue materials to classrooms, record returns, and check which items
need restocking.

I created this project to understand how an inventory and material-issue
management system works.

## Technologies Used

-   HTML5
-   CSS3
-   JavaScript
-   MySql

## Features

-   Login screen for the lab store in-charge.
-   Dashboard showing item types, stock quantity, issues, and low-stock
    items.
-   Add and view laboratory materials.
-   Store item details such as category, quantity, unit, reorder level,
    and location.
-   Issue materials to classrooms with faculty and issue details.
-   Return reusable materials to stock.
-   Maintain an issue log.
-   View item usage and currently issued materials.
-   View reports such as stock by category and materials issued per
    classroom.
-   Identify items that need restocking.

## How to Run the Project

1.  Download or clone this repository.
2.  Open the project folder.
3.  Open `index.html` in a web browser.
4.  Sign in using the demo login details below.
5.  Explore the inventory, issue, return, usage, and report sections.

No separate server installation is required for this front-end demo.

## Demo Login

-   **Username:** `admin`
-   **Password:** `admin123`

These are demonstration credentials included in the project code. They
are not suitable for protecting real or confidential information.

## How the System Works

1.  **Login:** The lab store in-charge signs in.
2.  **Inventory:** Lab materials are recorded with their quantity, unit,
    category, storage location, and reorder level.
3.  **Issue materials:** The user selects an item and enters the
    quantity, classroom, faculty, date, and issuer details.
4.  **Stock update:** The available quantity is reduced when materials
    are issued.
5.  **Return:** Reusable materials can be returned and added back to the
    stock.
6.  **Usage:** The system shows which materials are issued frequently
    and which are still out.
7.  **Restocking:** Items at or below their reorder level are
    identified.

## Important Limitations

-   This is currently a front-end demonstration built with HTML, CSS,
    and JavaScript.
-   The login check is performed in the browser using a hard-coded demo
    username and password. It is not secure authentication.
-   Inventory and issue information is held in JavaScript while the page
    is open. It is not connected to a backend or database, so changes
    may be lost when the page is refreshed.
-   Do not enter real passwords, private information, or confidential
    college inventory data.

## Future Improvements

-   Add a backend and connect the project to a database.
-   Implement secure login and password handling.
-   Save inventory, issue, and return records permanently.
-   Add different roles for administrators, faculty, and store staff.
-   Add search and filter options for inventory records.
-   Add downloadable reports.

## Project Goal

The goal of this project is to make laboratory material tracking easier
and to understand the basic workflow of inventory management, issuing
materials, returning reusable items, and monitoring stock.
