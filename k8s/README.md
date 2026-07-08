# Kubernetes Employee Directory Project

A robust, multi-tier CRUD web application containerized with Docker and orchestrated on a local Kubernetes cluster. The architecture isolates the frontend application layer, relational database layer, and memory caching layer into microservices using advanced Kubernetes deployment strategies.

## 🛠️ System Architecture

The project is structured into three primary functional layers:

* **Application Frontend/API:** Written in Python, served via `Gunicorn`, and exposed externally outside the cluster via a `NodePort` service mapping.
* **Database Engine:** A relational `MySQL 8.0` database utilizing a fallback native authentication plugin (`mysql_native_password`) for reliable driver connection handling.
* **Cache Provider:** A high-performance `Redis` container tracking transient session memory.

---

## 🏗️ Technical Implementation Details

* **InitContainers:** Used to enforce precise multi-tier service dependencies. The `employee-app` pods stay in an initialization phase until standard networking probes successfully verify that the `mysql` port (`3306`) and `redis` port (`6379`) are ready to accept connections.
* **Environment Configuration:** Managed dynamically via decoupled `ConfigMaps` and `Secrets` to keep deployment configurations environment-agnostic.
* **Data Persistence:** Backed by explicit `PersistentVolumeClaims` to avoid ephemeral data losses when relational database pods are recycled.

---

## 📂 Project Structure

```text
kubernetes-employee-project/
├── app/
│   ├── app.py                  # Core application routing logic
│   ├── requirements.txt        # Python library dependencies
│   ├── Dockerfile              # Optimization layer container build spec
│   ├── static/                 # Stylesheet assets
│   └── templates/              # HTML layout definitions
├── k8s/
│   ├── 00-namespace.yaml       # Isolated deployment space
│   ├── 01-secrets.yaml         # Secure database credential storage
│   ├── 02-configmap.yaml       # Non-sensitive app properties
│   ├── 03-mysql-pvc.yaml       # Persistent disk requests
│   ├── 04-mysql-deployment.yaml# Relational database pod specifications
│   ├── 05-mysql-service.yaml   # Internal database abstraction layer
│   ├── 06-redis-deployment.yaml# Caching deployment pod specifications
│   ├── 07-redis-service.yaml   # Internal cache abstraction layer
│   ├── 08-app-deployment.yaml  # Core frontend application spec
│   └── 09-app-service.yaml     # Public NodePort routing mapping
└── README.md                   # System configuration documentation
