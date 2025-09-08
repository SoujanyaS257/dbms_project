# Resort Manager System 🏨🛎️

A database-driven web application built with **PHP** and **MySQL** to manage resort operations such as guest registrations, room bookings, reviews, and manager controls.

🚀 Features
- User registration and login system
- Room search and booking
- Manager dashboard for room assignments and booking management
- Guest reviews and contact messaging
- Styled interface with images and CSS

🛠️ Installation
1. **Clone the Repository**
```bash
git clone https://github.com/your-username/dbms_project.git
cd dbms_project/Resort-Manager-System
```

2. **Set Up Database**
- Open your MySQL server (XAMPP, WAMP, MAMP, or other)
- Import the `resort.sql` file into your MySQL server
- Update the `connect.php` file with your MySQL username and password

3. **Run the Project**
- Place the `Resort-Manager-System` folder in your local server directory (e.g., `htdocs` for XAMPP)
- Start Apache and MySQL in your local server
- Open your browser and go to:
```
http://localhost/Resort-Manager-System/index.php
```

▶️ Usage
- Users can register, log in, search rooms, and make bookings  
- Managers can view bookings, assign rooms, and manage reviews  
- All booking and user data is stored securely in the MySQL database

📂 Project Structure
```
Resort-Manager-System/
│
├── index.php           # Homepage
├── login.php           # User login
├── registartion.php    # User registration
├── booking.php         # Booking functionality
├── assignroom.php      # Room assignment by manager
├── resort.sql          # Database schema
├── style.css           # Stylesheet
├── img/                # Room and resort images
├── include/            # Header and footer files
└── ...other PHP modules (reviews, search, contact, etc.)
```

📜 License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

🙌 Acknowledgements
- PHP – Backend scripting
- MySQL – Database management
- XAMPP/WAMP/MAMP – Local server setup
- Draw.io / ERD tools – Database design diagrams
