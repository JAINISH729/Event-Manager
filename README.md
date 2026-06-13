# 🎉 Event Management System

A modern and responsive **Event Management System** built using **Node.js, Express.js, MongoDB Atlas, EJS, Multer, and Bootstrap**.

This application allows administrators to create, manage, update, and delete events while displaying upcoming events on the public website.

---

## 🚀 Features

### Admin Features

✅ Add New Events  
✅ Upload Event Images  
✅ Edit Event Details  
✅ Delete Events  
✅ Manage Event Status (Active / Inactive)  
✅ View All Events in Dashboard

### Public Features

✅ Display Upcoming Events  
✅ Event Cards with Images  
✅ Event Date & Time Information  
✅ Organizer Details  
✅ Event Category  
✅ Ticket Pricing  
✅ Available Seats

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- Bootstrap
- EJS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### File Upload
- Multer

---

## 📂 Project Structure

```bash
Event-Management/
│
├── config/
│   └── db.js
│
├── models/
│   └── Event.js
│
├── controllers/
│   └── eventController.js
│
├── routes/
│   └── eventRoutes.js
│
├── public/
│   ├── css/
│   ├── images/
│   └── uploads/
│
├── views/
│   │── header.ejs
│   │── footer.ejs
│   │
│   ├── index.ejs
│   ├── add-event.ejs
│   ├── edit-event.ejs
│   └── view-event.ejs
│
├── .env
├── app.js
├── package.json
└── README.md
```

---



---

# 📸 Application Screenshots

## 🏠 Homepage (Before Events Added)

Shows the Upcoming Events section when no events are available.

<img width="1882" height="898" alt="Screenshot 2026-06-13 163342" src="https://github.com/user-attachments/assets/279be5a8-5976-48b2-bc27-2a77c2f1132f" />


---

## ➕ Create New Event

Admin panel page used for creating events and uploading event images.

<img width="1907" height="888" alt="Screenshot 2026-06-13 163420" src="https://github.com/user-attachments/assets/2c55aba8-89f6-4a4f-a888-534a8997b3ae" />


---

## 📋 Event view-table (No Data)

Displays an empty table when there are no events available.

<img width="1917" height="931" alt="Screenshot 2026-06-13 163428" src="https://github.com/user-attachments/assets/b589c4cf-7c4b-44d5-a84e-9304749ab387" />

---

## 📊 Event table

Admin dashboard displaying all events with Edit and Delete actions.

### Features

- Event Image
- Event Name
- Organizer
- Date & Time
- Location
- Category
- Price
- Seats
- Status
- Edit / Delete Actions

<img width="1918" height="651" alt="Screenshot 2026-06-13 164742" src="https://github.com/user-attachments/assets/f2a52df4-3c4a-417d-9835-5b73fb6a0c9b" />


---

## 🎫 Public Event Listing

Events displayed on the website for visitors.

### Event Card Information

- Event Poster
- Event Name
- Organizer
- Date
- Time
- Ticket Price

<img width="1788" height="882" alt="Screenshot 2026-06-13 164754" src="https://github.com/user-attachments/assets/ab3930e1-9510-4689-bb93-e4b3bbb77d53" />

## MONGODB DataStorage
<img width="1776" height="947" alt="Screenshot 2026-06-13 165303" src="https://github.com/user-attachments/assets/aebc0156-e0ce-44cb-a08c-1d8e1eb7e23c" />


---
# 📌 Sample Event Data

```json
{
  "eventName": "KHI KHI COMEDY SHOW",
  "organizerName": "KUKDI CHOPDi",
  "eventDate": "2026-06-14",
  "eventTime": "18:00",
  "location": "Kukdi Chopdi : Surat",
  "category": "Other",
  "ticketPrice": 149,
  "totalSeats": 1000,
  "status": "Active"
}
```

---

# 🌟 Future Enhancements

- User Authentication
- Event Booking System
- Online Payment Integration
- Seat Reservation System
- Search & Filter Events
- Event Categories Management
- Cloudinary Image Upload
- User Dashboard
- Ticket Generation

---
