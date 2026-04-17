**HNG DevOps Stage 1**

Project Description

This is a minimal REST API built as part of the HNG DevOps Stage 1 task.
It exposes three endpoints that return JSON responses and is deployed on a cloud server using Nginx as a reverse proxy.

The application runs on an internal port while Nginx handles all public traffic.

**Tech Stack**
Node.js
Express
Nginx (Reverse Proxy)
PM2 (Process Manager)
AWS EC2 (Ubuntu Server)

**Local Setup Instructions**
1. I clone the repository
git clone https://github.com/isiakaoladayo/hng-stage1-api.git
cd hng-stage1-api
2. Install dependencies
npm install
3. Run the application
node index.js
4. Test locally
curl http://localhost:3000/
curl http://localhost:3000/health
curl http://localhost:3000/me

**My API Endpoints**
1. GET /

Response:

{
  "message": "API is running"
}

2. GET /health

Response:

{
  "message": "healthy"
}

3. GET /me

Response:

{
  "name": "Isiaka Ismail",
  "email": "oladayoisiaq@gmail.com",
  "github": "https://github.com/isiakaoladayo"
}

**Live Deployment**

Base URL:

http://isiakaismail.duckdns.org/

**Deployment Architecture**
Client → Nginx (Port 80) → Node.js App (Port 3000)
Nginx handles incoming HTTP requests
The Node.js app runs on a private port (3000)
Public access is restricted to port 80 only

**Notes**
All endpoints return:
HTTP 200 status
Content-Type: application/json
Application is managed using PM2 to ensure uptime
Port 3000 is not publicly accessible (secured via AWS Security Group)

**Author**
Name: Isiaka Ismail Oladayo
Email: oladayoisiaq@gmail.com
GitHub: https://github.com/isiakaoladayo
