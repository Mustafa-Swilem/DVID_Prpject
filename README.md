# 🚗 DVLD – Driving & Vehicle License Department

\<p align="center">   \<strong>A C# Windows Forms Desktop Application for Managing Driving License Services\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/C%23-Programming-purple?logo=csharp](https://img.shields.io/badge/C%23-Programming-purple?logo=csharp)" />   \<img src="[https://img.shields.io/badge/.NET-Windows%20Forms-512BD4?logo=dotnet](https://img.shields.io/badge/.NET-Windows%20Forms-512BD4?logo=dotnet)" />   \<img src="[https://img.shields.io/badge/Database-SQL%20Server-red?logo=microsoftsqlserver](https://img.shields.io/badge/Database-SQL%20Server-red?logo=microsoftsqlserver)" />   \<img src="[https://img.shields.io/badge/Data%20Access-ADO.NET-blue](https://img.shields.io/badge/Data%20Access-ADO.NET-blue)" />   \<img src="[https://img.shields.io/badge/Architecture-Three--Layer-success](https://img.shields.io/badge/Architecture-Three--Layer-success)" /> \</p>

---

## 📌 Overview

**DVLD (Driving & Vehicle License Department)** is a desktop application developed using C# and Windows Forms to manage driving license department operations.

The system provides an organized environment for managing people, drivers, users, driving license applications, tests, and different types of licenses.

The application uses Microsoft SQL Server for database management and ADO.NET for database connectivity. It follows **Three-Layer Architecture** to separate responsibilities and maintain a structured codebase.

---

## ✨ Main Features

- 🔐 **User Authentication:** Login system and user management.
- 👥 **People Management:** Manage and maintain personal records.
- 🚘 **Drivers Management:** Organize and manage driver information.
- 📝 **Applications Management:** Handle local driving license applications.
- 🧪 **Tests Management:** Manage test types, appointments, and results.
- 🪪 **License Management:** Manage local and international driving licenses.
- 📋 **Detained Licenses:** Manage detained license records.
- 🖥️ **Main Dashboard:** Centralized interface for accessing application modules.

---

## 🛠️ Technologies Used

| Technology               | Description                                |
| ------------------------ | ------------------------------------------ |
| C#                       | Main programming language                  |
| Windows Forms            | Desktop User Interface                     |
| SQL Server               | Relational Database Management             |
| ADO.NET                  | Database Connectivity and Operations       |
| OOP                      | Object-Oriented Programming                |
| Three-Layer Architecture | Separation of Application Responsibilities |
| Visual Studio            | Development Environment                    |

---

## 🏗️ Application Architecture

The project follows **Three-Layer Architecture**, separating the application into three independent layers.

```text
                  DVLD Application
                         |
             Presentation Layer (UI)
                  Windows Forms
                         |
                         ▼
              Business Logic Layer
                     (BLL)
                         |
                         ▼
               Data Access Layer
                     (DAL)
                         |
                         ▼
                   SQL Server
```

### 1. Presentation Layer (DVLD)

Responsible for:

- Displaying Windows Forms interfaces.
- Handling user interactions.
- Presenting application data.

### 2. Business Logic Layer (DVLD_Buisness)

Responsible for:

- Implementing business rules.
- Processing application operations.
- Coordinating between the presentation and data access layers.

### 3. Data Access Layer (DVLD_DataAccess)

Responsible for:

- Connecting to SQL Server.
- Executing database operations.
- Retrieving, inserting, updating, and deleting records using ADO.NET.

---

## 📸 Application Screenshots

Explore the application interfaces and different system modules.

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221007.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221210.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221433.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221608.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221653.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221740.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221807.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221841.png" width="85%" /> \</p>

\<p align="center">   \<img src="Screenshots/Screenshot%202026-12-09%20221930.png" width="85%" /> \</p>

\<p align="center">
&#x20; \<img src="Screenshots/Screenshot%202026-12-09%20222046.png" width="85%" />
\</p>

\<p align="center">
&#x20; \<img src="Screenshots/Screenshot%202026-12-09%20222124.png" width="85%" />
\</p>

\<p align="center">
&#x20; \<img src="Screenshots/Screenshot%202026-12-09%20222222.png" width="85%" />
\</p>

---

## ⚙️ Getting Started

### Prerequisites

Before running the application, make sure you have:

- Microsoft Visual Studio.
- .NET Framework version compatible with the solution.
- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).

### Installation

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Open the solution**

Open `DVLD.sln` using Visual Studio.

**3. Configure the database**

Make sure SQL Server is installed and the required DVLD database is available.

**4. Configure the connection string**

Update the database connection string according to your local SQL Server configuration.

**5. Build and Run**

Build the solution and run the application from Visual Studio.

---

## 📂 Project Structure

```text
Project/
│
├── DVLD/
│   └── Presentation Layer
│
├── DVLD_Buisness/
│   └── Business Logic Layer
│
├── DVLD_DataAccess/
│   └── Data Access Layer
│
├── Screenshots/
│   └── Application Screenshots
│
└── README.md
```

---

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:

- Applying Object-Oriented Programming principles.
- Designing and working with relational databases.
- Building Windows Forms desktop applications.
- Connecting applications to SQL Server using ADO.NET.
- Implementing Three-Layer Architecture.
- Organizing code using Separation of Concerns.
- Developing structured, maintainable software.

---

## 👨‍💻 Author

**Mustafa Elsayed Ibrahim**

Computer Science Student – Zagazig University

- GitHub: [Mustafa-Swilem](https://github.com/Mustafa-Swilem)

---

\<p align="center">
&#x20; \<strong>Built with C# and .NET\</strong>
&#x20; \<br/>
&#x20; \<sub>Learning, Building, and Improving.\</sub>
\</p>
