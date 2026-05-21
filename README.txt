# ✈️ Flight Reservation System

## 📝 Project Description
A comprehensive flight reservation system connecting passengers, flights, airplanes, airports, bookings, and payments. Developed as part of a database course project.

## 🗂️ Repository Contents
- **/database-schema**: SQL scripts for table creation and initial data insertion.
- **/forms-builder**: Oracle Forms Builder project file (`.fmb`).
- **/documentation**: Diagrams and full system documentation.

## 🗄️ Database Schema
The database includes the following tables with their relationships:
*   **Passenger**, **Flight**, **Airplane**, **Airport**, **Booking**, **Payment**

*(You can add an ERD image here after uploading it to GitHub Images)*
![ERD Diagram](link-to-your-image)

## 🖥️ User Interfaces (Forms)
Three main canvases were built using Oracle Forms Builder:
*   **Canvas 1 (Passenger/Booking)**: Master-Detail relationship between passenger and their bookings.
*   **Canvas 2 (Payment)**: Radio buttons for payment status and a save alert.
*   **Canvas 3 (Airplane/Flight)**: A checkbox for flight type and a summary field to calculate minimum capacity.

*(You can add screenshots here)*
![Main Screen](link-to-another-image)

## 🚀 How to Run the Project
1.  Import the SQL files from the `/database-schema` folder into Oracle SQL Developer or any Oracle‑compatible database tool.
2.  Open the `.fmb` file in Oracle Forms Builder.
3.  Connect the forms to your database.

## 🔮 Future Improvements
-   Develop a web interface.
-   Add user login and authentication.
-   Implement cancellation and refund features.