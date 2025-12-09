## Colorful Flask GUI - DevSecOps Demo App

A mini DevSecOps-friendly web application built using **Python + Flask**, containerized with **Docker**, displaying system metadata with a colorful interactive UI.

---

### Features

🔹 Displays live server metadata:
- Hostname
- IP Address
- FQDN
- Current Date

🔹 Interactive UI with dynamic colors (JavaScript)

🔹 Responsive & Modern CSS

🔹 Fully containerized (Portable application)

---

### Run with Docker

```bash
docker build -t colorful-app .
docker run -d -p 80:80 colorful-app


# Practical portfolio Portable container 

Docker	App fully containerized
Flask / Python	Dynamic values rendered (hostname, IP, date)
DevOps thinking	Static + dynamic UI with system metadata
Frontend basics	Custom UI, color change logic
Deployability	Can run on EC2, Kubernetes, Azure WebApps, etc.

# Next Step (Upcoming)

CI/CD pipeline (GitHub Actions) for automated Docker build & push (Flask + HTML UI + Docker → Continuous Deployment Demo)