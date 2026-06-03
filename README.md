# Online Election Voting System

A modern web-based Online Election Voting System developed using PHP, MySQL, HTML, CSS, Bootstrap, and JavaScript. The system provides secure voter registration, authentication, vote casting, voter profile management, and live election results.

## Project Overview

The Online Election Voting System is designed to simplify and digitize the voting process. It allows registered voters to securely cast their votes online while ensuring that each voter can vote only once.

### Key Features

* Secure voter registration and login system
* CNIC-based voter verification
* One-person-one-vote mechanism
* Party selection and vote submission
* Live vote counting and result display
* Voter profile management
* Responsive and modern user interface
* Election guidelines and voting instructions
* Session-based authentication and security

---

## Technologies Used

* PHP
* MySQL
* HTML5
* CSS3
* Bootstrap
* JavaScript
* Font Awesome

---

## Software Requirements

Install any one of the following local server environments:

* XAMPP
* WAMP
* MAMP
* LAMP

---

## Installation Guide

### Step 1

Clone or download the project:

```bash
git clone https://github.com/your-username/Online-Election-Voting-System.git
```

### Step 2

Move the project folder into your server directory:

For XAMPP:

```text
C:/xampp/htdocs/
```

### Step 3

Start:

* Apache
* MySQL

from the XAMPP Control Panel.

### Step 4

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

### Step 5

Create a new database:

```text
online_voting
```

### Step 6

Import the SQL database file included with the project.

### Step 7

Update database credentials inside:

```text
connection.php
```

Example:

```php
$con = mysqli_connect("localhost","root","","online_voting");
```

### Step 8

Run the project:

```text
http://localhost/Online-Election-Voting-System
```

---

## System Modules

### Home Page

* Project introduction
* Party information
* Election awareness content

### Registration Module

* New voter registration
* Secure account creation

### Login Module

* User authentication
* Session management

### Voting Module

* CNIC verification
* Party selection
* Secure vote submission

### Profile Module

* Voter information
* Voting status
* Selected party details

### Results Module

* Real-time vote statistics
* Election results dashboard

---

## Security Features

* Session-based authentication
* Duplicate vote prevention
* CNIC validation
* Single vote per voter
* Database input sanitization

---

## Future Enhancements

* Admin Dashboard
* Election Scheduling
* Candidate Management
* Email Verification
* OTP Authentication
* Graphical Analytics Dashboard
* Multi-Election Support

---

## Screenshots

Add project screenshots inside the repository and reference them here.

```markdown
![Home Page](images/homepage.png)
![Voting Page](images/voting.png)
![Results Page](images/results.png)
```

---

## Author

Developed by **Rohan Ali**

For educational and learning purposes.

---

## License

This project is open-source and available for educational use.
