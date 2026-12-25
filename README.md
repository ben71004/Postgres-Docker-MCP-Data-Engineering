# Data Engineering with Postgres & Docker MCP

A robust local data engineering pipeline leveraging the **Model Context Protocol (MCP)** to securely orchestrate, manage, and audit a containerized PostgreSQL database cluster.

This project demonstrates container virtualization, automated data seeding of 40,000+ records, security hardening using the Principle of Least Privilege, and hands-on experience bridging LLM-based development IDEs (Cursor/Windsurf) with backend system protocols.

---

## 🏗️ Architecture Overview

The system design bridges physical developer workstations with containerized backend services using independent MCP communication layers:

```mermaid
graph TD
    subgraph HOST["Host Workstation (Windows)"]
        IDE[Windsurf / Cursor IDE]
        D_MCP[Docker MCP Server]
        P_MCP[PostgreSQL MCP Server]
    end

    subgraph Docker Container Virtualization
        Engine[Docker Desktop Engine]
        Container[(PostgreSQL 16 Container: pg-local)]
    end

    IDE -->|Local Named Pipe connection| D_MCP
    D_MCP -->|Container Orchestration API| Engine
    Engine -->|Spins Up / Manages| Container
    
    IDE -->|Stdio Protocol| P_MCP
    P_MCP -->|Restricted TCP Port 5432 Connection| Container
```

---

## 📊 Database Schema & Relationships

The e-commerce analytical engine models transactions through four primary entities. Below is the Entity-Relationship (ER) diagram representing the structure of our 40,000+ record dataset:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "places"
    ORDERS ||--|{ ORDER_ITEMS : "contains"
    PRODUCTS ||--|{ ORDER_ITEMS : "ordered in"

    CUSTOMERS {
        integer customer_id PK "Primary Key"
        varchar first_name "Customer's First Name"
        varchar last_name "Customer's Last Name"
        varchar email "Unique Email Address"
    }
    ORDERS {
        integer order_id PK "Primary Key"
        integer customer_id FK "Foreign Key to Customers"
        timestamp order_date "Transaction Timestamp"
        varchar status "Order Status (Pending/Completed/Shipped)"
    }
    PRODUCTS {
        integer product_id PK "Primary Key"
        varchar name "Product Title"
        numeric price "Unit Retail Price"
        integer stock_quantity "Remaining Inventory Count"
    }
    ORDER_ITEMS {
        integer item_id PK "Primary Key"
        integer order_id FK "Foreign Key to Orders"
        integer product_id FK "Foreign Key to Products"
        integer quantity "Units Purchased"
        numeric unit_price "Historical Purchase Price"
    }
```

---

## 🔒 Production Security Hardening & Best Practices

To transition this container setup from a standard development environment into a production-grade asset, the following database security principles were implemented:

1. **The Principle of Least Privilege (PoLP)**
   - Instead of establishing database connections using the omnipotent administrative `postgres` superuser, we configured and isolated queries to a dedicated, restricted application user (`app`).
   - This encapsulates all application processes, preventing a potential application-level exploit from accessing higher-level server settings or administrative schemas.

2. **Strict Session Isolation & Read-Only Transactions**
   - The PostgreSQL MCP integration was configured to process user-initiated searches and data fetches strictly inside **read-only transactional blocks**. 
   - This acts as an automated firewall, ensuring SQL-injection attacks or LLM hallucinations cannot execute destructive operations (like `DROP TABLE` or `DELETE`) on historical transactional data.

3. **Restricting the Blast Radius**
   - By creating an isolated application-specific schema (`app`) owned entirely by the restricted `app` user, we ensure that other microservices sharing the database cluster remain completely secure and unaffected by any localized system updates.

---

## 🛠️ Windows & Protocol Troubleshooting Journal

Developing database-centric integrations on Windows presents unique local orchestration challenges. The following system-level engineering obstacles were successfully resolved during development:

### 1. Protocol Version Conflicts (MCP SDK v2.x Dependency Crash)
- **The Issue:** A recent major update to the Python Model Context Protocol library (v2.x) removed legacy support for the `@server.list_resources()` decorator, causing the `postgres-mcp` service to fail immediately on startup with an `AttributeError`.
- **The Resolution:** Modified the `mcp.json` settings file to instruct the `uv` package manager to explicitly pin dependencies to legacy-compliant standards, adding the `--with "mcp<2"` argument to guarantee stable backward compatibility.

### 2. Read-Only Transaction Schema Initialization Bypassing
- **The Issue:** Setting up the application schema required administrative execution permissions (`CREATE SCHEMA` and `ALTER ROLE`). However, the Postgres MCP server rejected these statements due to its mandatory read-only transaction configuration.
- **The Resolution:** Utilized the secure `Docker CLI` connection to bypass the MCP network proxy entirely, executing a direct shell script injection straight into the container environment:
  ```powershell
  docker exec -i pg-local psql -U app -d demo -c "CREATE SCHEMA IF NOT EXISTS app AUTHORIZATION app;"
  ```

### 3. Native Port Allocation Conflicts (5432)
- **The Issue:** Initial database startup attempts failed due to port `5432` already being occupied on the localhost interface, caused by a silent local background Windows Service instance of PostgreSQL.
- **The Resolution:** Identified and terminated local listener processes using Windows Services Manager, updating the startup parameter to `Manual` to prevent automated boot-up interference with virtualized Docker workloads.

---

## 🚀 How to Replicate & Run Locally

### Prerequisites
- **Windows 10/11** with [Docker Desktop](https://www.docker.com/products/docker-desktop/) running.
- [uv](https://github.com/astral-sh/uv) installed globally.
- An MCP-compatible IDE (Cursor, Windsurf, or VS Code).

### Steps to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/ben71004/Postgres-Docker-MCP-Data-Engineering.git
   cd Postgres-Docker-MCP-Data-Engineering
   ```

2. **Configure your MCP configurations (`mcp.json`):**
   Place the server configurations inside your IDE's global setting directory, mapping the correct named pipe endpoint for Windows:
   ```json
   "docker": {
     "command": "uv",
     "args": ["run", "--with", "docker-mcp", "--with", "mcp<2", "docker-mcp", "--access-mode=unrestricted"],
     "env": { "DOCKER_HOST": "npipe:////./pipe/docker_engine" }
   }
   ```

3. **Spin up the Docker container & seed the 40,000+ row dataset:**
   ```powershell
   Get-Content demo_data.sql | docker exec -i pg-local psql -U app -d demo
   ```
