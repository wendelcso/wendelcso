# Wendel Cauã Silva de Oliveira

**Computer Science (UFOP) · Applied AI, Data Engineering & Backend Systems**

Ouro Preto, MG, Brazil · [LinkedIn](https://www.linkedin.com/in/wendeloliiv/) · [Email](mailto:wendelcauaoliveira@gmail.com)

Computer Science undergraduate at the Federal University of Ouro Preto (UFOP) and FAPEMIG Undergraduate Researcher on the **MineDeBug** industrial telemetry project. Focused on data pipelines, relational database design, applied machine learning, and backend/IoT software.

## Selected Projects

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [`logistics-optimization-system`](https://github.com/wendelcso/logistics-optimization-system) | Python, LightGBM, OR-Tools, FastAPI, SQLite, Streamlit | Demand forecasting (`MAE 4.35`), CVRP routing, Markdown policy RAG with line citations, tool-calling agent (read-only SQL, Open-Meteo API, alerts), and a 20-question eval benchmark (`35.0% -> 95.0%`). |
| [`erp-management-system`](https://github.com/wendelcso/erp-management-system) | TypeScript, Express, React, MySQL | Multi-module web ERP covering authentication, inventory, billing, suppliers, employees, and equipment maintenance with foreign-key constraints. |
| [`c-dynamic-programming-algorithms`](https://github.com/wendelcso/c-dynamic-programming-algorithms) | C++17, Python, CSV | Exact dynamic programming and branch-and-bound solvers for the 2D 0-1 Knapsack Problem with instance generators and timing benchmarks. |

## Research Experience

**Undergraduate Researcher — IoT & Data Software (`Apr 2026 – Present`)**  
*MineDeBug / UFOP (FAPEMIG — Advisor: Prof. Alan Kardek Rego Segundo)*

- Modularized ESP32 automotive telemetry firmware (`include/` and `src/`), separating the asynchronous `ELM327` state-machine driver from the high-level AT command API (`elm327-api`).
- Implemented binary flash persistence over `LittleFS` with `CRC-8 SMBUS` integrity checks and boot fallback (`BleSettingsStorage` / `BLE 4.0 GATT`) to recover from missing, truncated, or corrupted config files.
- Built a 22-test C++17 native host-testing suite (`g++` + `Makefile` with `Arduino`, `LittleFS/FS`, and `BLEDevice` mocks) validating flash/CRC-8/BLE, ELM327 FIFO/watchdog flows, and `SAE J1939` (`PGN`/`SPN`) decoding without hardware.
- Maintained API and SVG state-machine documentation with `MkDocs` deployed continuously to Cloudflare Workers, alongside MQTT/SQL/Angular remote telemetry integration.

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, SQL, C, C++, Java, TypeScript, JavaScript |
| **Data & AI** | Pandas, NumPy, scikit-learn, LightGBM, Google OR-Tools, RAG (BM25/TF-IDF), Streamlit, Plotly, Power BI |
| **Databases** | PostgreSQL, MySQL, SQLite, SQL Server, SQLAlchemy |
| **Backend, IoT & Tooling** | FastAPI, Flask, Express, React, Angular, REST APIs, ESP32, MQTT, BLE GATT, LittleFS, SAE J1939, Cloudflare Workers, AWS, Docker, Linux, Git, JUnit 5, MkDocs |

## Education & Languages

- **B.Sc. in Computer Science** — Federal University of Ouro Preto (UFOP), 2024 – Present
- **Languages:** Portuguese (Native), English (Advanced)
