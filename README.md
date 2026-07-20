# 🏥 CampusCare

A web-based Hospital Management System developed using **Python Flask** that simplifies hospital operations by allowing patients to book appointments, doctors to manage prescriptions, and administrators to maintain medical staff and hospital records. The system provides an easy-to-use interface for efficient patient care and appointment management. The project includes modules for authentication, appointment scheduling, prescription management, and medicine availability. :contentReference[oaicite:0]{index=0}

---

## 📌 Features

### 👤 User Authentication
- User Registration
- Secure Login & Logout
- Session Management

### 🏥 Hospital Information
- Homepage with hospital details
- Medical staff information
- Medical facilities available
- Contact information

### 📅 Appointment Management
- Book appointments online
- Select doctor department
- Choose date and time slot
- View booked appointments
- Edit appointment details
- Delete appointments

### 💊 Prescription Management
- Doctors can add prescriptions
- Edit existing prescriptions
- Patients can view their prescriptions

### 👨‍⚕️ Staff Management
- Add new medical staff
- Manage doctor information

### 💉 Medicine Availability
- Display available medicines
- Update medicine stock status

---

## 🛠 Tech Stack

### Frontend
- HTML5
- CSS3
- Bootstrap
- JavaScript
- Jinja2 Templates

### Backend
- Python
- Flask

### Database
- SQLite

### Other Libraries
- Flask-SQLAlchemy
- Flask-Login
- Werkzeug

---

## 📂 Project Structure

```
Hospital-Management-System/
│
├── static/
│   ├── css/
│   ├── images/
│   └── js/
│
├── templates/
│   ├── home.html
│   ├── login.html
│   ├── signup.html
│   ├── booking.html
│   ├── bookings.html
│   ├── facilities.html
│   ├── prescription.html
│   └── medicines.html
│
├── app.py
├── models.py
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/Hospital-Management-System.git
```

### Navigate to project folder

```bash
cd Hospital-Management-System
```

### Create Virtual Environment

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Linux/Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Visit

```
http://127.0.0.1:5000/
```

---

## 📷 Types of pages

The project includes the following pages:

- Home Page
- User Registration
- Login
- Medical Facilities
- Appointment Booking
- Appointment Dashboard
- Edit Appointment
- View Prescription
- Edit Prescription
- Add Staff
- Medicine Availability

---

## 🔄 Workflow

1. User registers and logs in.
2. Patient books an appointment.
3. Appointment details are stored in the database.
4. Doctor reviews appointment.
5. Doctor adds or updates prescription.
6. Patient views prescription.
7. Administrator manages staff and medicine availability.

---

## 🎯 Future Improvements

- Email notifications
- SMS appointment reminders
- Online payment integration
- Doctor dashboard
- Admin analytics
- Medical history tracking
- File upload for reports
- Responsive mobile interface

---

## 📖 Learning Outcomes

This project helped in understanding:

- Flask Web Development
- CRUD Operations
- Authentication & Sessions
- Database Management
- MVC Architecture
- Form Handling
- Template Rendering
- Backend Development

---

---

## 👥 Team Members

This project was developed collaboratively by:

- **Vaishali Yadav**
- **Parth Singh**

B.Tech Computer Science & Engineering  
National Institute of Technology Delhi

---

## 🤝 Acknowledgements

This project was developed as an academic project to demonstrate the implementation of a Hospital Management System using Flask and SQLite. It focuses on streamlining hospital operations such as patient appointment booking, prescription management, staff management, and medicine availability through a user-friendly web application.
