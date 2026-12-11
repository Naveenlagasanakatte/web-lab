# Web Lab

A collection of standalone HTML, CSS, JavaScript, and PHP exercises for practicing common web development concepts.

## HTML files

| File | Description |
| --- | --- |
| `1.html` | Blank HTML document that can be used as a starter page. |
| `hv.html` | A combined practice page containing institute departments, a timetable, text/CSS examples, a registration form, a newspaper layout, a calculator, and jQuery/AJAX examples. |
| `program1.html` | Institute department list with a moving institute name, a department description, and examples of HTML text formatting. |
| `program2.html` | Styled weekly class timetable using table headings, merged cells, course entries, and a lunch row. |
| `program3.html` | Basic HTML element examples, including headings, paragraphs, a `div`, `span`, date, image, and external link. |
| `program4.html` | Registration form demonstrating required name fields, email and password inputs, a gender selector, date, checkbox, comments, and submit/reset controls. |
| `program5.html` | Newspaper-style page demonstrating semantic sections such as navigation, articles, figures, a featured-articles sidebar, and a statistics table. It links to `style.css` and `breaking-news.jpg`. |
| `program6.html` | Simple semantic news page with navigation, breaking and local stories, featured links, a statistics table, and a footer. |
| `program7.html` | Interactive converter for JSON text, dates, JSON-to-CSV and CSV-to-JSON, plus SHA-256 hashing using CryptoJS. |
| `program8.html` | PHP-backed visitor counter that increments and displays its count in `counter.txt`. |
| `program8b.html` | PHP/MySQL example that retrieves student records, sorts them by name with selection sort, and displays them in a table. |
| `program9.html` | jQuery practice page with buttons to append content and animate a page element. It links to `styles.css` and `script.js`. |
| `program10.html` | AJAX practice page with buttons for loading plain text, jQuery text, and JSON. Its behavior is expected in `script.js`. |
| `short1.html` | Compact institute and department page with a moving heading, department list, and text-formatting examples. |
| `short2.html` | Compact weekly class timetable with days, class periods, and a lunch break. |
| `short5.html` | Compact semantic news page with breaking/local stories, featured items, and a statistics table. |
| `short6.html` | Calculator for arithmetic, remainder, exponentiation, square root, and squaring. |

## Run the pages

Open a standalone HTML page directly in a browser, or serve the project with a local web server. `program8.html` and `program8b.html` contain PHP and must be run through a PHP-enabled web server.

`program8.html` needs permission to create/update `counter.txt` in its directory. `program8b.html` requires a MySQL database named `students` with a `students` table; update its connection settings for your environment.

Some examples reference assets that are not included: `style.css` and `breaking-news.jpg` in `program5.html`, `styles.css` and `script.js` in `program9.html`, and `script.js` in `program10.html`. The jQuery/AJAX sections in `hv.html` also reference `script.js`.
