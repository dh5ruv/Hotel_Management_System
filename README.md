# Hotel Management System 🏨

A comprehensive desktop-based application designed to streamline and automate daily hotel operations. This system provides an intuitive interface for staff to manage room bookings, track guest records, and handle billing efficiently.

## 🚀 Key Features

* **Reception & Booking:** Seamless check-in process for new guests with real-time room availability.
* **Room Management:** Add, update, and manage room details, including categories (Luxury, Deluxe, Standard).
* **Customer Database:** Maintain a secure ledger of all guest information and stay history.
* **Departmental Overview:** View staff details and manage different hotel departments.
* **Automated Billing:** Fast checkout process with automated bill calculation based on stay duration and room type.
* **Interactive GUI:** Built using Java Swing and AWT for a clean and responsive user experience.

## 🛠️ Tech Stack

* **Programming Language:** Java (JDK 8 or higher)
* **GUI Framework:** Java Swing, AWT
* **Database:** MySQL (Relational Database Management)
* **Connectivity:** JDBC (Java Database Connectivity)

## 🏗️ System Architecture

The project follows a **Client-Server Architecture**. The Java-based frontend communicates with the MySQL backend via the JDBC API to perform CRUD (Create, Read, Update, Delete) operations on the hotel data.

## 📋 Prerequisites

To run this project locally, ensure you have the following installed:
* **Java Development Kit (JDK):** Version 8.0 or above.
* **MySQL Server:** To host the project database.
* **MySQL Connector/J:** JAR file to enable Java-MySQL communication.
* **Integrated Development Environment (IDE):** IntelliJ IDEA, Eclipse, or NetBeans.

## 🔧 Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/dh5ruv/Hotel_Management_System.git](https://github.com/dh5ruv/Hotel_Management_System.git)
    ```
2.  **Database Configuration:**
    * Open MySQL Workbench or CLI.
    * Create a new database (e.g., `hotel_management`).
    * Execute the SQL scripts provided in the project folder to create necessary tables like `login`, `rooms`, and `customers`.
3.  **Import to IDE:**
    * Open your IDE and import the project.
    * Add the **MySQL Connector JAR** file to your project's library/build path.
4.  **Run the Application:**
    * Locate and run the `Login.java` file to start the application.

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project.
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the Branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

---

**Developed by [Dhruv Agarwal](https://github.com/dh5ruv)**
