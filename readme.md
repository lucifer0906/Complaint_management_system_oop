# 🏛️ SPCMS — Smart Public Complaint Management System

> **A Full-Stack Complaint Management Platform for Public Governance**  
> Built with C++ (OOP) Backend + React.js Frontend + SQLite Database  
> Demonstrates **35+ OOP concepts** in a real-world, production-grade application

---

## 📌 Problem Statement

In India and many developing nations, citizens face serious challenges when reporting public infrastructure problems like broken roads, water supply failures, and electricity outages. The existing grievance redressal mechanisms suffer from:

- **No centralized platform** — Citizens must visit government offices physically to file complaints, wasting time and effort.
- **Zero transparency** — Once a complaint is filed, citizens have no way to track its progress or know which officer is handling it.
- **No accountability** — Officers can ignore complaints indefinitely with no consequences, leading to unresolved public issues.
- **No escalation mechanism** — If an officer fails to act, the complaint stays stuck forever. There is no automatic forwarding to a senior authority.
- **No performance tracking** — Government bodies lack data on officer responsiveness, department workload, and resolution rates.

### 💡 Our Solution

**SPCMS** provides a digital platform where citizens can register complaints online and get **instant acknowledgment**. Each complaint is **automatically assigned** to the relevant department officer. The system enforces a strict **24-hour SLA (Service Level Agreement)**:

> **If an officer does not resolve or act on a complaint within 24 hours, the system automatically escalates (forwards) the complaint to a Senior Officer for immediate attention.**

This ensures:
- ✅ Citizens always know the real-time status of their complaint
- ✅ Officers are held accountable with ratings and deadlines
- ✅ Senior officers receive escalated complaints automatically — no manual follow-up needed
- ✅ Admins get full analytics dashboards to monitor system health
- ✅ The entire complaint lifecycle is transparent, tracked, and auditable

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔐 **JWT Authentication** | Secure login/signup with password hashing (salt + DJB2 hash) |
| 👥 **4 User Roles** | Citizen, Officer, Senior Officer, Admin — each with dedicated dashboards |
| 📋 **Complaint Lifecycle** | Register → Auto-Assign → In Progress → Resolve → Accept/Reject → Close |
| ⏰ **24-Hour Auto-Escalation** | Overdue complaints automatically forwarded to Senior Officers |
| ⭐ **Officer Rating System** | Citizens rate officers 1–5 stars after complaint resolution |
| 📊 **Analytics Dashboard** | Bar, Doughnut, and Line charts powered by Chart.js |
| 🌙 **Dark/Light Mode** | Theme toggle with localStorage persistence |
| 🔔 **Notification System** | Real-time alerts for status changes and escalations |
| 📱 **Responsive Design** | Works seamlessly on desktop, tablet, and mobile |
| 🗃️ **SQLite Database** | Persistent storage using the Singleton design pattern |
| 🛡️ **Input Validation** | Regex-based server-side + client-side validation |
| 📎 **File Attachments** | Citizens can upload photos as complaint evidence |

---

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph Client["🌐 React.js Frontend (Port 5173)"]
        LP["LoginPage<br/>(Login/Signup)"]
        DP["DashboardPage<br/>(Role-Based Views)"]
        CT["ComplaintTable<br/>(Search + Filter)"]
        CF["ComplaintForm<br/>(New Complaint)"]
        SC["StatCard<br/>(Animated Counters)"]
        CH["Charts<br/>(Bar/Doughnut/Line)"]
    end

    subgraph Server["⚙️ C++ Backend Server (Port 8080)"]
        WS["WebServer<br/>(cpp-httplib REST API)"]
        AM["AuthManager<br/>(JWT + Password Hash)"]
        VL["Validator<br/>(Regex Input Checks)"]
        DB["Database<br/>(Singleton Pattern)"]
        EM["EscalationManager<br/>(Friend Class)"]
        JU["JsonUtil<br/>(Serialization)"]
    end

    subgraph Storage["💾 SQLite Database"]
        UT["users"]
        CT2["complaints"]
        NT["notifications"]
    end

    LP -->|"POST /api/auth/login"| WS
    LP -->|"POST /api/auth/signup"| WS
    DP -->|"GET /api/dashboard/stats"| WS
    CT -->|"GET /api/complaints"| WS
    CF -->|"POST /api/complaints"| WS

    WS --> AM
    WS --> VL
    WS --> DB
    WS --> EM
    WS --> JU
    
    DB --> UT
    DB --> CT2
    DB --> NT
```

---

## 🔄 Complaint Lifecycle Flow

This flowchart shows the complete journey of a complaint from registration to closure, including the **24-hour auto-escalation** mechanism:

```mermaid
flowchart TD
    A["🧑 Citizen Files Complaint<br/>(via Web Dashboard)"] --> B["System Validates Input<br/>(Validator Class)"]
    B --> C["Creates Complaint in DB<br/>Status: Pending"]
    C --> D["Auto-Assigns Officer<br/>by Department Match"]
    D --> E["Status: Assigned<br/>Officer Notified"]
    E --> F["👮 Officer Updates<br/>Status: In Progress"]
    F --> G["👮 Officer Submits<br/>Resolution Proof"]
    G --> H["Status: Resolved<br/>Citizen Notified"]
    H --> I{"🧑 Citizen Reviews<br/>Resolution"}
    
    I -->|"✅ Accept"| J["Status: Closed"]
    J --> K["⭐ Citizen Rates Officer<br/>1-5 Stars + Feedback"]
    K --> L["✅ COMPLAINT CLOSED"]
    
    I -->|"❌ Reject"| M["Status: In Progress<br/>Reopened for Officer"]
    M --> F
    
    E --> N{"⏰ 24-Hour<br/>Deadline Check"}
    F --> N
    N -->|"Exceeded"| O["🔺 EscalationManager<br/>Status: Escalated"]
    O --> P["Reassigned to<br/>Senior Officer"]
    P --> F
    N -->|"Within SLA"| Q["Within 24 hrs ✓"]
```

---

## 📁 Project Structure

```
SPCMS/
│
├── 📄 web_main.cpp                # Application entry point (starts REST API server)
├── 📄 compile_web.bat             # Build script (compiles C++ backend)
├── 📄 spcms_web.exe               # Compiled web server binary
│
├── 📂 include/                    # C++ Header Files (Class Declarations)
│   ├── User.h                     # Abstract base class (pure virtual functions)
│   ├── Citizen.h                  # Derived: User → Citizen (single inheritance)
│   ├── Officer.h                  # Derived: User → Officer (single inheritance)
│   ├── SeniorOfficer.h            # Derived: User → Officer → SeniorOfficer (multilevel)
│   ├── Admin.h                    # Derived: User → Admin (single inheritance)
│   ├── Complaint.h                # Abstract base class (pure virtual + operator overloading)
│   ├── RoadComplaint.h            # Derived: Complaint + Trackable (multiple inheritance)
│   ├── WaterComplaint.h           # Derived: Complaint + Trackable (multiple inheritance)
│   ├── ElectricityComplaint.h     # Derived: Complaint + Trackable (multiple inheritance)
│   ├── Trackable.h                # Mixin class for event history tracking
│   ├── ComplaintSystem.h          # Central controller (composition + friend class)
│   ├── EscalationManager.h        # Friend class of Complaint (24-hr auto-escalation)
│   ├── Exceptions.h               # Custom exception hierarchy (try-catch)
│   ├── Validator.h                # Static validation methods (regex)
│   ├── Database.h                 # SQLite wrapper (Singleton pattern)
│   ├── AuthManager.h              # JWT token + password hashing
│   ├── WebServer.h                # REST API server (composition pattern)
│   ├── JsonUtil.h                 # JSON serialization utilities
│   ├── httplib.h                  # Third-party: cpp-httplib HTTP server
│   └── sqlite3.h                  # Third-party: SQLite C library header
│
├── 📂 src/                        # C++ Source Files (Class Implementations)
│   ├── User.cpp                   # Base user with authentication logic
│   ├── Citizen.cpp                # Citizen-specific methods
│   ├── Officer.cpp                # Officer methods + rating system
│   ├── SeniorOfficer.cpp          # Senior officer escalation handling
│   ├── Admin.cpp                  # Admin analytics + reporting
│   ├── Complaint.cpp              # Complaint lifecycle + operator overloading
│   ├── RoadComplaint.cpp          # Road department complaint logic
│   ├── WaterComplaint.cpp         # Water department complaint logic
│   ├── ElectricityComplaint.cpp   # Electricity department complaint logic
│   ├── ComplaintSystem.cpp        # Core business logic controller
│   ├── EscalationManager.cpp      # Auto-escalation engine (24-hour SLA)
│   ├── Validator.cpp              # Input validation with regex
│   ├── Database.cpp               # SQLite CRUD operations
│   ├── AuthManager.cpp            # JWT generation/verification + hashing
│   ├── WebServer.cpp              # REST API route handlers (all endpoints)
│   ├── Trackable.cpp              # Event history tracking implementation
│   └── sqlite3.c                  # Third-party: SQLite C library source
│
├── 📂 frontend/                   # React.js Frontend Application
│   ├── package.json               # Dependencies (react, chart.js, lucide)
│   ├── vite.config.js             # Vite dev server config with API proxy
│   ├── index.html                 # HTML entry point
│   └── src/
│       ├── main.jsx               # React entry point (renders App)
│       ├── App.jsx                # Router + context providers
│       ├── index.css              # Complete design system (themes, animations)
│       ├── context/
│       │   ├── AuthContext.jsx    # Authentication state management
│       │   └── ThemeContext.jsx   # Dark/Light mode toggle
│       ├── pages/
│       │   ├── LoginPage.jsx      # Login/Signup with tabbed UI
│       │   └── DashboardPage.jsx  # Main dashboard (role-based layout)
│       ├── components/
│       │   ├── Sidebar.jsx        # Role-based navigation menu
│       │   ├── Topbar.jsx         # Theme toggle + notification bell
│       │   ├── StatCard.jsx       # Animated stat counter cards
│       │   ├── BarChart.jsx       # Complaints by category chart
│       │   ├── DoughnutChart.jsx  # Status distribution chart
│       │   ├── LineChart.jsx      # Complaints over time chart
│       │   ├── ComplaintTable.jsx # Searchable, filterable complaint list
│       │   ├── ComplaintForm.jsx  # New complaint registration form
│       │   ├── ProfileCard.jsx   # User profile display
│       │   ├── UserTable.jsx      # Admin user management table
│       │   └── ProtectedRoute.jsx # Auth guard for protected pages
│       └── utils/
│           ├── api.js             # Fetch wrapper with JWT token injection
│           └── validation.js      # Client-side input validation
│
├── 📂 data/                       # Runtime Data
│   └── spcms.db                   # SQLite database file
│
└── 📂 uploads/                    # Complaint photo attachments
```

---

## 🧬 OOP Concepts Demonstrated

### Class Hierarchy Diagram

```mermaid
classDiagram
    class User {
        <<abstract>>
        #userId: int
        #username: string
        #password: string
        #name: string
        #email: string
        +getRole()* Role
        +getRoleString()* string
        +authenticate() bool
    }
    
    class Citizen {
        -citizenId: int
        -address: string
        -nextCitizenId: static int
        +getRole() Role
    }
    
    class Officer {
        -officerId: int
        -department: string
        -level: int
        -totalRating: double
        -ratingCount: int
        +getRole() Role
        +addRating() void
        +getAverageRating() double
    }
    
    class SeniorOfficer {
        -escalatedHandled: int
        -specialization: string
        +getRole() Role
        +handleEscalatedComplaint()
    }
    
    class Admin {
        -adminLevel: string
        +getRole() Role
        +viewTotalComplaints()
        +viewWorstPerformingOfficers()
    }
    
    class Complaint {
        <<abstract>>
        #complaintId: int
        #description: string
        #status: string
        #severity: string
        #citizenRating: int
        +getDepartment()* string
        +displayTypeSpecificInfo()* void
        +operator++() Complaint
        +operator==() bool
    }
    
    class RoadComplaint {
        -location: string
        -wardNumber: int
        +getDepartment() string
    }
    
    class WaterComplaint {
        -supplyType: string
        +getDepartment() string
    }
    
    class ElectricityComplaint {
        -meterNumber: string
        +getDepartment() string
    }
    
    class Trackable {
        -history: vector~string~
        +addEvent() void
        +showHistory() void
    }
    
    class EscalationManager {
        -maxEscalationLevel: int
        -totalEscalations: int
        +checkAndEscalate() bool
        +runFullCheck() int
    }

    User <|-- Citizen : Single Inheritance
    User <|-- Officer : Single Inheritance
    User <|-- Admin : Single Inheritance
    Officer <|-- SeniorOfficer : Multilevel Inheritance
    Complaint <|-- RoadComplaint : Hierarchical
    Complaint <|-- WaterComplaint : Hierarchical
    Complaint <|-- ElectricityComplaint : Hierarchical
    Trackable <|-- RoadComplaint : Multiple Inheritance
    Trackable <|-- WaterComplaint : Multiple Inheritance
    Trackable <|-- ElectricityComplaint : Multiple Inheritance
    EscalationManager ..> Complaint : friend class
```

### Complete OOP Concepts Checklist (35 Concepts)

| # | OOP Concept | Where It's Used | Code Example |
|---|-------------|-----------------|--------------|
| 1 | **Class & Object** | All `.h`/`.cpp` files | `Citizen c("Rajesh", ...)` creates an object |
| 2 | **Encapsulation** | All classes | Private data members + public getters/setters |
| 3 | **Abstraction** | `User.h`, `Complaint.h` | Pure virtual `getRole() = 0` hides implementation |
| 4 | **Single Inheritance** | `Citizen.h`, `Officer.h`, `Admin.h` | `class Citizen : public User` |
| 5 | **Multilevel Inheritance** | `SeniorOfficer.h` | `User → Officer → SeniorOfficer` (3 levels) |
| 6 | **Hierarchical Inheritance** | `RoadComplaint.h`, etc. | 3 classes derive from `Complaint` base |
| 7 | **Multiple Inheritance** | `RoadComplaint.h` | `class RoadComplaint : public Complaint, public Trackable` |
| 8 | **Runtime Polymorphism** | `ComplaintSystem.cpp` | `vector<Complaint*>` calling virtual methods |
| 9 | **Pure Virtual Functions** | `Complaint.h` | `virtual string getDepartment() const = 0;` |
| 10 | **Virtual Functions** | `Complaint.h` | `virtual void forwardToOfficer();` |
| 11 | **Virtual Destructor** | `User.h`, `Complaint.h` | `virtual ~Complaint();` prevents memory leaks |
| 12 | **Function Overriding** | `RoadComplaint.cpp` | `getDepartment()` returns `"Road"` |
| 13 | **Operator Overloading** | `Complaint.h` | `++` (escalate severity), `==` (compare), `<<` (stream output) |
| 14 | **Friend Function** | `Complaint.h` | `friend void displayFullReport(const Complaint&)` |
| 15 | **Friend Class** | `Complaint.h` | `friend class EscalationManager` — accesses private members |
| 16 | **Static Data Members** | `Complaint.h`, `User.h` | `static int nextId;` auto-increments IDs |
| 17 | **Static Methods** | `Validator.h` | `static ValidationResult validateEmail(...)` |
| 18 | **this Pointer** | All setter methods | `this->name = n;` |
| 19 | **Inline Functions** | All getter methods | `inline int getId() const { return id; }` |
| 20 | **Constructor Overloading** | All classes | Default, Parameterized, Copy constructors |
| 21 | **Copy Constructor** | `Complaint.h` | `Complaint(const Complaint& other)` — deep copy |
| 22 | **Scope Resolution Operator** | All `.cpp` files | `void Complaint::setStatus(...)` |
| 23 | **Access Specifiers** | All classes | `private`, `protected`, `public` sections |
| 24 | **Enum Class** | `User.h` | `enum class Role { CITIZEN, OFFICER, SENIOR_OFFICER, ADMIN }` |
| 25 | **Exception Handling** | `Exceptions.h`, all systems | `try-catch` blocks with custom exceptions |
| 26 | **Custom Exceptions** | `Exceptions.h` | `class ComplaintNotFoundException : public exception` |
| 27 | **Nested Struct** | `AuthManager.h` | `struct TokenPayload { ... }` inside AuthManager class |
| 28 | **STL Vectors** | `ComplaintSystem.h` | `vector<Complaint*> complaints` for dynamic arrays |
| 29 | **STL Maps** | `Database.h` | `map<string, int> getStatsSummary()` |
| 30 | **File I/O** | `ComplaintSystem.cpp` | `ofstream`, `ifstream` for data persistence |
| 31 | **Singleton Pattern** | `Database.h` | Private constructor + `static Database& getInstance()` |
| 32 | **Composition** | `WebServer.h` | WebServer **contains** `Database&` + `AuthManager` |
| 33 | **Dynamic Memory** | `ComplaintSystem.cpp` | `new RoadComplaint(...)`, `delete` in destructor |
| 34 | **Pointers to Objects** | `ComplaintSystem.h` | `vector<Complaint*>` enables polymorphism |
| 35 | **RAII** | `Database.cpp` | `~Database() { sqlite3_close(db); }` — destructor releases resources |

---

## 🔐 How Authentication Works

```mermaid
sequenceDiagram
    participant C as Citizen (Browser)
    participant F as React Frontend
    participant B as C++ Backend
    participant D as SQLite Database

    C->>F: Enter email + password
    F->>B: POST /api/auth/login
    B->>B: Hash password (salt + DJB2)
    B->>D: SELECT user WHERE email AND hash match
    D-->>B: User record found
    B->>B: Generate JWT token
    B-->>F: { token, user: { role, name } }
    F->>F: Store token in localStorage
    F-->>C: Redirect to Dashboard

    Note over F,B: All subsequent API calls include<br/>Authorization: Bearer <JWT>
    
    C->>F: Click "View Complaints"
    F->>B: GET /api/complaints (+ JWT header)
    B->>B: Verify JWT signature
    B->>D: Fetch complaints for user
    D-->>B: Complaint records
    B-->>F: JSON array of complaints
    F-->>C: Render complaint table
```

---

## ⏰ How Auto-Escalation Works (24-Hour SLA)

The `EscalationManager` is declared as a **friend class** of `Complaint`, giving it direct access to private members. It runs periodically and checks every assigned complaint:

```mermaid
flowchart LR
    A["EscalationManager<br/>runFullCheck()"] --> B{"For each<br/>complaint"}
    B --> C{"Status =<br/>Assigned or<br/>In Progress?"}
    C -->|No| D["Skip"]
    C -->|Yes| E{"Time since<br/>assignment<br/>> 24 hours?"}
    E -->|No| F["Within SLA ✓"]
    E -->|Yes| G["Set status = Escalated"]
    G --> H["Find Senior Officer<br/>in same department"]
    H --> I["Reassign complaint"]
    I --> J["Notify citizen +<br/>senior officer"]
    J --> K["Increment<br/>escalation counter"]
```

**Why Friend Class?** The `EscalationManager` needs to directly modify private fields of `Complaint` (like `status`, `assignedOfficerId`, `escalationLevel`) without going through setters — this is a textbook use of the `friend class` concept in C++.

---

## 🚀 How to Build & Run

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **g++ (MinGW-w64 POSIX)** | C++17 | Compiles the backend server |
| **Node.js** | v18+ | Runs the React frontend |
| **npm** | Any recent | Package manager for dependencies |

### Step-by-Step

```bash
# Terminal 1 — Build & start the C++ backend server
cd Complaint_management_system_oop-main
.\compile_web.bat         # Compile backend (first time only)
.\spcms_web.exe           # Start REST API server on port 8080

# Terminal 2 — Start the React frontend
cd frontend
npm install               # Install dependencies (first time only)
npm run dev               # Start dev server on port 5173
```

Open **http://localhost:5173** in your browser.

### Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| 🔧 Admin | admin@spcms.gov.in | Admin@123 |
| 👔 Senior Officer | senior@spcms.gov.in | Senior@123 |
| 👮 Officer | sharma@pwd.gov.in | Officer@123 |
| 🧑 Citizen | rajesh@gmail.com | Citizen@123 |

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Backend Language** | C++17 | Business logic, OOP class hierarchy |
| **Web Server** | cpp-httplib | HTTP server, REST API routing, CORS |
| **Database** | SQLite3 | Persistent relational storage |
| **Authentication** | Custom JWT | Token-based stateless auth with hashing |
| **Frontend** | React.js 19 + Vite | Modern single-page application |
| **Charts** | Chart.js + react-chartjs-2 | Data visualization (bar, doughnut, line) |
| **Icons** | Lucide React | SVG icon library |
| **Routing** | React Router DOM v7 | Client-side navigation |
| **Styling** | Vanilla CSS | Custom design system with dark/light themes |

---

## 📡 REST API Endpoints

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| `POST` | `/api/auth/login` | All | Authenticate and receive JWT |
| `POST` | `/api/auth/signup` | Public | Register a new citizen |
| `GET` | `/api/complaints` | Authenticated | List complaints (role-filtered) |
| `POST` | `/api/complaints` | Citizen | Register a new complaint |
| `PUT` | `/api/complaints/:id/status` | Officer | Update complaint status |
| `PUT` | `/api/complaints/:id/resolve` | Officer | Submit resolution proof |
| `PUT` | `/api/complaints/:id/accept` | Citizen | Accept resolution |
| `PUT` | `/api/complaints/:id/reject` | Citizen | Reject resolution |
| `PUT` | `/api/complaints/:id/rate` | Citizen | Rate officer (1–5) |
| `GET` | `/api/dashboard/stats` | Authenticated | Get analytics summary |
| `GET` | `/api/notifications` | Authenticated | Get user notifications |
| `GET` | `/api/users` | Admin | List all users |
| `POST` | `/api/escalation/check` | Officer/Admin | Trigger escalation check |

---

## 🧪 Viva Preparation — Frequently Asked Questions

### Q1: What problem does this project solve?
**A:** Citizens lack a transparent, accountable platform to register public complaints. Officers can ignore complaints with no consequences. SPCMS solves this by providing an online complaint portal with automatic 24-hour escalation — if an officer doesn't act within 24 hours, the complaint is automatically forwarded to a senior officer.

### Q2: How does auto-escalation work?
**A:** The `EscalationManager` (friend class of `Complaint`) periodically checks all assigned complaints. If any complaint has been in "Assigned" or "In Progress" status for more than 24 hours, it changes the status to "Escalated" and reassigns it to a Senior Officer in the same department. The citizen and senior officer are both notified.

### Q3: What types of inheritance are used?
**A:**
- **Single Inheritance:** `Citizen`, `Officer`, `Admin` each extend `User`
- **Multilevel Inheritance:** `SeniorOfficer` extends `Officer` which extends `User` (3 levels)
- **Hierarchical Inheritance:** `RoadComplaint`, `WaterComplaint`, `ElectricityComplaint` all extend `Complaint`
- **Multiple Inheritance:** `RoadComplaint : public Complaint, public Trackable` (inherits from two base classes)

### Q4: Why use `vector<Complaint*>` instead of `vector<Complaint>`?
**A:** To achieve **runtime polymorphism**. Storing base class pointers allows us to call virtual methods like `getDepartment()` which dispatch to the correct derived class (`RoadComplaint`, `WaterComplaint`, etc.) at runtime. Storing by value would cause **object slicing** — the derived class data would be lost.

### Q5: Explain the Singleton Pattern in Database.
**A:** The `Database` class has a private constructor, so you cannot create instances directly. Instead, you call `Database::getInstance()` which returns a reference to a single static instance. This ensures only one database connection exists throughout the application. It prevents issues like multiple connections competing for the SQLite file lock.

### Q6: What is a Friend Class and where is it used?
**A:** A friend class can access private and protected members of another class. `EscalationManager` is declared as `friend class EscalationManager` inside `Complaint.h`. This allows the escalation engine to directly modify private fields like `status` and `escalationLevel` without public setters — maintaining encapsulation for all other classes while granting special access to the escalation system.

### Q7: How does operator overloading work here?
**A:** Three operators are overloaded in `Complaint`:
- `++` (prefix): Escalates severity (Low → Normal → Emergency)
- `==`: Compares two complaints by ID
- `<<`: Outputs complaint details to a stream (`cout << complaint`)

### Q8: How is authentication implemented?
**A:** The system uses a custom JWT (JSON Web Token) implementation. On login, the server hashes the password using salt + DJB2 algorithm, verifies it against the database, and generates a JWT containing the user's ID, role, and expiry. The frontend stores this token in localStorage and sends it as a `Bearer` token in the `Authorization` header for all API calls. The server verifies the JWT signature on every protected endpoint.

### Q9: What design patterns are used?
**A:**
- **Singleton:** `Database` class (one instance)
- **Composition:** `WebServer` contains `Database&` and `AuthManager` objects
- **RAII:** Database connection closed in destructor `~Database()`
- **Abstract Factory (implicit):** Different complaint types created based on department selection

### Q10: What happens when a citizen rejects a resolution?
**A:** The complaint status is changed back to "In Progress" and the officer is notified to rework the solution. The complaint essentially re-enters the lifecycle, and the 24-hour escalation timer resets.

---

## 📜 License

This project is built for educational purposes as a **C++ Object-Oriented Programming** course project. It demonstrates real-world application of 35+ OOP concepts in a full-stack web application.

---

*Built with ❤️ using C++ and React.js — SPCMS v2.0*