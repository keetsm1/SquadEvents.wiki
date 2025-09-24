# 🏗️ Project Design & Architecture  
<a name="top"></a>

This page documents the **system design and architecture** of the Campus Events & Ticketing Web Application.  
It focuses on **how the system is structured**, **how components interact**, and **key design considerations**.  

---

# 🏛️ High-Level Architecture  

```text
+-----------------------+        +------------------ ---+        +----------------+
|    Frontend (UI)      | <----> |     Backend (API)    | <----> | Database Layer |
| React.js (HTML Pages) |        | Express.js (Node.js) |        |    PostgreSQL  |
+-----------------------+        +----------------------+        +----------------+
