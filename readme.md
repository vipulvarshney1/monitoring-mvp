# Monitoring Platform (Zabbix-like MVP)

## MVP Features
- User authentication (JWT)
- Host registration
- Agent-based monitoring
  - CPU usage
  - RAM usage
  - Disk usage
- Time-series metrics storage
- Real-time dashboard
- Threshold-based alerts
- Email / Webhook notifications

## Non-Goals (for now)
- SNMP
- Auto-discovery
- Kubernetes monitoring
- Mobile app

## Tech Stack
Frontend: React + Vite  
Backend: NestJS (Node.js)  
Agent: Go  
Database: PostgreSQL + TimescaleDB  
Cache / Queue: Redis  
Charts: ECharts  
Deployment: Docker + Nginx
