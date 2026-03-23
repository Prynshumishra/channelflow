## 🏨 Channel Manager

A modern, full-stack Hotel Channel Manager web application designed to streamline hotel operations including booking management, inventory tracking, and real-time availability visualization.

Built using Next.js 15, React 19, and MongoDB, this system provides a secure and scalable solution for managing hotel workflows with JWT-based authentication.

🚀 Features

🔐 Secure Authentication

JWT-based login/signup system

Password hashing using bcryptjs

Role-based access for Admin & Staff

📅 Real-Time Booking Calendar

Visual representation of bookings

Track room occupancy from check-in to check-out

Avoid double bookings

🏨 Booking Management

Create, update, and delete bookings

Categorize bookings by room type/status

Real-time updates

👨‍💼 Staff Management

Add and manage staff accounts

Role-based permissions

🛡️ Protected Routes

Middleware-based authentication

Auto redirection for unauthorized users

⚡ Scalable Backend

API routes using Next.js server functions

Efficient MongoDB queries


🧑‍💻 Tech Stack

🔹 Frontend

Next.js 15 – App Router & SSR support

React 19 – Component-based UI

Tailwind CSS – Responsive and modern UI

Lucide React – Clean icon system

🔹 Backend

Next.js API Routes – Serverless backend

JWT (jsonwebtoken) – Secure authentication

bcryptjs – Password encryption

Middleware – Route protection

🔹 Database

MongoDB (Mongoose) – NoSQL database for scalable data storage

🔐 Authentication & Security

JWT stored via:

httpOnly cookies (recommended)

or localStorage

Passwords hashed before storing


/app
  /api
  /dashboard
  /login
  /register
/components
/lib
/models
/middleware.js



## 📈 Future Improvements

🔄 Real-time sync with OTA platforms (Booking.com, Airbnb)

📊 Analytics dashboard for occupancy & revenue

📱 Mobile responsiveness improvements

🔔 Notification system (email/SMS alerts)

🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a PR.

👨‍💻 Author

Priyanshu Mishra

Final Year B.Tech – Information Technology Madan Mohan Malaviya University of Technology (MMMUT)

GitHub: https://github.com/Prynshumishra

Portfolio: https://priyanshumishra.vercel.app/
