# Sales Summary Application

This is a single-page web application built with vanilla HTML, CSS, and JavaScript. It's designed to fetch sales data embedded as a Data URI, calculate the total sales, and display the summary on the page. The application leverages Bootstrap 5 for a responsive and professional user interface.

## Features

*   **Client-Side Data Processing**: Fetches and processes CSV data directly in the browser using JavaScript.
*   **Total Sales Calculation**: Automatically sums the 'sales' column from the provided CSV data.
*   **Dynamic Title**: Sets the document title to 'Sales Summary test-seed-1'.
*   **Responsive Design**: Utilizes Bootstrap 5 for a mobile-first, responsive layout.
*   **Loading & Error States**: Provides visual feedback during data loading and displays user-friendly error messages if issues occur.
*   **Vanilla Stack**: Built purely with HTML, CSS, and JavaScript, without any build tools or frameworks.

## Setup

This application is a single-page setup and requires no complex build process or server.

1.  **Save the files**: Save the `index.html`, `README.md`, and `LICENSE` files into a single directory.
2.  **Open `index.html`**: Simply open the `index.html` file in your preferred web browser.

That's it! The application will load, process the embedded sales data, and display the total sales.

## Usage

Upon opening `index.html`:

1.  A loading indicator will appear while the application processes the sales data.
2.  Once processing is complete, the total sales figure will be displayed in a prominent section.
3.  The browser tab title will update to "Sales Summary test-seed-1".
4.  If any errors occur during data parsing or calculation, an error message will be shown instead of the sales total.

## Technologies Used

*   **HTML5**: For the structure of the web page.
*   **CSS3**: For custom styling and layout.
*   **JavaScript (ES6+)**: For all client-side logic, data parsing, and dynamic content updates.
*   **Bootstrap 5.3.3**: Loaded via CDN for responsive design and pre-built UI components.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.