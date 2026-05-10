TravelMemory Application Deployment on AWS EC2
📌 Project Overview

This project demonstrates the deployment of the TravelMemory MERN stack application on Amazon EC2 with:

React Frontend
Node.js Backend
MongoDB Database
Nginx Reverse Proxy
AWS Load Balancer
Cloudflare Domain Integration
Scalable Multi-Instance Architecture

Repository Used:
TravelMemory GitHub Repository

🚀 Tech Stack
Technology	Purpose
React.js	Frontend
Node.js + Express	Backend
MongoDB	Database
Nginx	Reverse Proxy
AWS EC2	Hosting
AWS Load Balancer	Traffic Distribution
PM2	Process Management
Cloudflare	DNS & Domain Management
📂 Project Structure
TravelMemory/
│
├── backend/
│   ├── server.js
│   ├── .env
│
├── frontend/
│   ├── src/
│   │   ├── urls.js
│
└── README.md
🛠️ Deployment Steps
1️⃣ Launch EC2 Instance
Login to AWS Console
Navigate to EC2
Launch Ubuntu 22.04 Instance
Configure:
Allow HTTP (80)
Allow HTTPS (443)
Allow SSH (22)

Connect to EC2:

ssh -i your-key.pem ubuntu@your-ec2-public-ip
2️⃣ Install Required Packages

Update system:

sudo apt update && sudo apt upgrade -y

Install Node.js:

curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y

Install Git:

sudo apt install git -y

Install Nginx:

sudo apt install nginx -y

Install PM2:

sudo npm install -g pm2
3️⃣ Clone Repository
git clone https://github.com/UnpredictablePrashant/TravelMemory.git
cd TravelMemory
4️⃣ Backend Configuration

Navigate to backend:

cd backend

Install dependencies:

npm install

Create .env file:

PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

Start backend using PM2:

pm2 start server.js --name backend
pm2 save
5️⃣ Configure Nginx Reverse Proxy

Create configuration file:

sudo nano /etc/nginx/sites-available/travelmemory

Add configuration:

server {
    listen 80;

    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';

        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

Enable configuration:

sudo ln -s /etc/nginx/sites-available/travelmemory /etc/nginx/sites-enabled/

Test nginx:

sudo nginx -t

Restart nginx:

sudo systemctl restart nginx
6️⃣ Frontend Configuration

Navigate to frontend:

cd ../frontend

Install dependencies:

npm install

Update urls.js

Example:

const baseURL = "http://yourdomain.com/api";

export default baseURL;

Build React app:

npm run build

Install serve package:

sudo npm install -g serve

Run frontend:

pm2 start "serve -s build -l 5000" --name frontend
pm2 save
7️⃣ Configure Frontend Reverse Proxy

Update nginx configuration:

server {
    listen 80;

    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:5000;
    }

    location /api {
        proxy_pass http://localhost:3000;
    }
}

Restart nginx:

sudo systemctl restart nginx
8️⃣ Scaling the Application
Create Multiple Backend Instances
pm2 start server.js -i max --name backend-cluster
Create Multiple Frontend Instances
pm2 start "serve -s build -l 5000" -i max --name frontend-cluster
9️⃣ Configure AWS Load Balancer
Open AWS EC2 Console
Navigate to:
Load Balancers
Create:
Application Load Balancer
Add:
EC2 instances
Configure Listener:
HTTP : 80
Health Check Path:
/

After creation, AWS provides:

example-alb-123456.ap-south-1.elb.amazonaws.com
🔟 Domain Setup with Cloudflare

Login to Cloudflare:

Cloudflare Official Website

Add DNS Records
CNAME Record
Type	Name	Target
CNAME	www	ALB DNS endpoint

Example:

www → example-alb-123456.ap-south-1.elb.amazonaws.com
A Record
Type	Name	IPv4 Address
A	@	EC2 Public IP
1️⃣1️⃣ Enable HTTPS

Use Cloudflare SSL/TLS:

Navigate to SSL/TLS
Select:
Full
Enable:
Always Use HTTPS
1️⃣2️⃣ Verify Deployment

Check:

Frontend accessible
Backend API working
Load balancer distributing traffic
Domain connected successfully
HTTPS enabled
📈 Deployment Architecture
Architecture Flow
User
  ↓
Cloudflare DNS
  ↓
AWS Load Balancer
  ↓
EC2 Instances
  ├── Frontend (React)
  └── Backend (Node.js)
          ↓
      MongoDB
📊 Draw.io Architecture Diagram

Design Diagram Using:

Draw.io Website

Suggested Components:

User
Cloudflare
AWS Load Balancer
EC2 Instances
Nginx
React Frontend
Node Backend
MongoDB
🔒 Security Best Practices
Use HTTPS
Store secrets in .env
Restrict security groups
Enable firewall
Use PM2 for process recovery
Enable Cloudflare protection
✅ Final Deliverables

✔ Fully deployed MERN application
✔ EC2 hosting configured
✔ Nginx reverse proxy setup
✔ Load balancing enabled
✔ Cloudflare domain integration
