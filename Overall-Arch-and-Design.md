# Block Diagram

```mermaid
graph TD
  subgraph Client
    Router[Router + Navigation Shell]
    Auth[AuthContext]
    Pay[PaymentContext]
    Student[Student UX — Search / Friends / Tickets]
    Organizer[Organizer UX — Create / Edit / Scan]
    Admin[Admin Dashboards & Approvals]
  end
  subgraph SupabaseBackend
    AuthSvc[Auth Service]
    REST[Table REST APIs]
    RPC[mock_process_payment & get_latest_payment]
    Realtime[Realtime Channels]
  end
  subgraph PostgresDB
    Profiles[profiles]
    Events[events + registrations + tickets]
    Friends[friendships]
    Orgs[organizations + organization_applications]
    Payments[payments]
  end
  Router --> Auth
  Router --> Student
  Router --> Organizer
  Router --> Admin
  Auth --> AuthSvc
  Pay --> RPC
  Student --> REST
  Student --> Realtime
  Organizer --> REST
  Admin --> REST
  AuthSvc --> Profiles
  REST --> Profiles
  REST --> Events
  REST --> Friends
  REST --> Orgs
  Realtime --> Friends
  RPC --> Payments
  Payments --> Events
```

---

<img width="764" height="763" alt="Screenshot 2025-11-23 at 11 00 51 PM" src="https://github.com/user-attachments/assets/8876d474-b482-417a-b028-e2c55a9dc5da" />



---
![UML_Class_Diagram_Events_Package](https://github.com/user-attachments/assets/896eee94-73cf-41bb-89f8-a4bd86bce07c)

