[README.md](https://github.com/user-attachments/files/22202659/README.md)
# 🏨 Hostal.com – Hostel Management System

A web-based hostel management system built with **PHP, MySQL, HTML, CSS, and JavaScript**.  
This project helps administrators and hostellers manage reservations, meals, guest requests, announcements, and reviews in a digital environment.

---

## 🚀 Features

### 👨‍💼 Admin
- Manage hostellers and users  
- Add, update, and delete meals  
- Post announcements and events  
- Approve or decline guest requests  
- Manage reviews and feedback  

### 🏠 Hosteller
- Login/Signup with OTP verification  
- Reserve hostel rooms online  
- Order meals  
- Submit guest requests  
- View announcements, events, and notices  
- Write and manage reviews  

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** PHP (Procedural)  
- **Database:** MySQL (`hostel_db.sql` provided)  
- **Server:** Apache (XAMPP / WAMP recommended)  

---

## 📂 Project Structure

```
Hostal.com/
│── HostelQR.*                # QR system for hostellers
│── Hosteller_portal.*         # Hosteller portal files
│── Login_Signup.*             # Login and signup system with OTP
│── add_user.php / css         # Add new users
│── admin.*                    # Admin dashboard
│── db_connection.php          # Database connection file
│── reservation.php            # Reservation system
│── order_meal.php             # Meal ordering
│── fetch_*.php                # Fetch data from DB (reviews, events, users etc.)
│── submit_*.php               # Submit forms (announcements, reviews etc.)
│── hostel_db.sql              # Database schema & sample data
└── ...
```

---

## ⚙️ Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/hostal.com.git
   cd hostal.com/Hostal.com
   ```

2. **Set Up the Database**
   - Open `phpMyAdmin` (http://localhost/phpmyadmin)  
   - Create a new database (e.g., `hostel_db`)  
   - Import `hostel_db.sql`  

3. **Configure Database Connection**
   - Edit `db_connection.php` with your MySQL credentials:
     ```php
     $host = "localhost";
     $user = "root";
     $password = "";
     $dbname = "hostel_db";
     ```

4. **Run the Project**
   - Move project folder to `htdocs` (XAMPP) or `www` (WAMP)  
   - Start **Apache** and **MySQL** from XAMPP/WAMP  
   - Open in browser: `http://localhost/Hostal.com/home.php`  

---

## 🔐 Default Credentials

- **Admin Login**  
  - Username: `admin`  
  - Password: `admin123`  

*(You can change this inside the database after import.)*

---

## 📸 Screenshots (Optional)

_Add screenshots of login, dashboard, reservation, etc._  

---

## 📌 Future Enhancements

- Role-based authentication (Admin, Hosteller, Guest)  
- Email notifications for reservations and meal orders  
- Payment gateway integration  
- Modernized UI with Bootstrap/Tailwind  

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first  
to discuss what you would like to change.  

---

## 📜 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.  
