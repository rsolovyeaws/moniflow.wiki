# Project Architecture
Four main microservices:

1. **Metrics Collector**
* Collects logs and metrics from sources like Prometheus, Grafana, Loki, or direct API integrations.
* Stores metrics in a time-series database (e.g., Prometheus, InfluxDB, PostgreSQL with TimescaleDB).
* Uses FastAPI with background workers (e.g., Celery or Async tasks) to process incoming metrics.

2. **Alert Service**
* Evaluates metrics and sends alerts when thresholds are exceeded.
* Uses WebSockets, emails, or integrations with Slack, Telegram, or PagerDuty.
* Implements a rule-based engine (e.g., "CPU usage > 80% for 5 mins → send alert").
* Stores alert rules in PostgreSQL/Redis.

3. **Dashboard Service**
* Provides a real-time UI for system health and logs.
* Uses WebSockets or a polling mechanism for live updates.
* Can integrate with Grafana for visualizations.
* Backend uses FastAPI; frontend could be built with React.js or Vue.js.

4. **User Management**
* Handles authentication (JWT, OAuth, or API keys).
* Manages user roles (Admin, DevOps, Viewer).
* Stores user data in PostgreSQL.