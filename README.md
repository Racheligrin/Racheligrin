# Property Brokerage System 🏢🔑
### Full-Stack Web Application | Angular + .NET Web API + SQL Server

An advanced Property Brokerage and Real Estate management system built using a decoupled 3-tier architecture. 
The system features a generic backend routing pattern where the .NET API functions strictly as a secure pipeline, seamlessly forwarding dynamic client requests directly to SQL Server Stored Procedures.

---

## 📐 Architecture Overview
The application is divided into three completely separate layers:
1. **Frontend (Angular):** Contains the user interface and handles all client-side interactions. All backend communications are centralized and executed through a single, dedicated Angular service.
2. **Backend (.NET Web API):** Server-side pipeline containing no hardcoded business logic. It exposes a single generic controller endpoint (`POST /api/exec`) that accepts the target Stored Procedure name along with its parameters in JSON format and routes them directly to the database.
3. **Database (SQL Server):** Houses the complete data model and encapsulates the core application logic within optimized Stored Procedures.

---

## 🗄️ Database Structure (Relational Schema)
The database architecture consists of 3 relational tables tied together with strict Foreign Key constraints to maintain data integrity:

* **`Properties` (Main Table):** Stores comprehensive details of the listed real estate assets (Id, Title, Description, Address, Price, Rooms, StatusId, CategoryId, CreatedAt).
* **`PropertyStatuses` (Lookup Table):** Manages all available states for the listings (e.g., *Available*, *Under Offer*, *Sold*), linked to the main table via `StatusId`.
* **`Categories` (Lookup Table):** Defines structural property classifications (e.g., *Apartment*, *Penthouse*, *Studio*, *Villa*), linked to the main table via `CategoryId`.

---

## ⚙️ Implemented Stored Procedures
All database transactions and operations are managed exclusively through the following Stored Procedures:

1. `sp_Properties_Create` – Adds a new property listing to the central database table.
2. `sp_Properties_Update` – Modifies existing property listing attributes based on a specific record ID.
3. `sp_Properties_GetById` – Extracts deep specifications for a single property using internal `JOIN` statements to resolve relational ID values into human-readable text (`StatusName`, `CategoryName`).
4. `sp_Properties_GetAll` / `sp_Properties_Search` – Retrieves dynamic property lists, incorporating free-text search filters across the Title and Description fields.
5. `sp_Properties_Delete` – Safely deletes a property record from the system using its primary key.

---

## 📦 Local Setup & Execution Guide

Follow these steps to deploy and run the entire application stack on your local machine:

### 1. Database Setup (SQL Server)
1. Open **SQL Server Management Studio (SSMS)**.
2. Connect to your local database engine instance.
3. Locate the `database` folder within this repository, open the `init_database.sql` script, and execute it.
4. The script will automatically build the database schema, lookup tables, stored procedures, and load initial mock records.

### 2. Backend Server Deployment (.NET Web API)
1. Open **Visual Studio** and open the solution file found in the `backend` folder.
2. Ensure your local SQL Server connection string is correctly configured in `appsettings.json`.
3. Launch the project by pressing `Ctrl + F5` (or clicking the Start button).
4. The web server will start, exposing the central endpoint at: `http://localhost:<PORT>/api/exec`.

### 3. Frontend Client Deployment (Angular)
1. Open a new terminal window and navigate to the root of the frontend folder:
   ```bash
   cd frontend
<!--
**Racheligrin/Racheligrin** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
