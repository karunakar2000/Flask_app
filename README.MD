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

---
### 📄 License
This project is licensed under the **MIT License** free to use, modify and distribute.
MIT License

Copyright (c) 2025 Karunakart

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
