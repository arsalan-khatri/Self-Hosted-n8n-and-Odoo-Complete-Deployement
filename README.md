# Production-Ready Self-Hosted Stack: Odoo 17 & n8n

Welcome to the ultimate deployment guide for hosting **Odoo 17 ERP** and **n8n Automation** on your own VPS using Docker. This setup is specifically optimized to solve common production issues like **SSL Mixed Content errors**, **500 Internal Server errors**, and **WebSocket connection drops**.

---

## Key Features
- **Zero Mixed Content Errors:** Pre-configured Nginx headers for seamless HTTPS/SSL performance.
- **Dockerized Architecture:** Isolated environments for Odoo, PostgreSQL, and n8n.
- **Persistence:** Dedicated Docker volumes for database and filestore data.
- **Optimized for n8n:** Webhook and WebSocket support ready for advanced automation workflows.

---

## System Architecture


This deployment uses **Nginx** as a Reverse Proxy to handle SSL termination and forward requests to the Docker containers running Odoo and n8n.

---

## Quick Deployment Guide

### 1. Prerequisites
- A VPS (Ubuntu/Debian recommended).
- Docker and Docker Compose installed.
- Domain names (e.g., `odoo.yourdomain.com` and `n8n.yourdomain.com`) pointing to your VPS IP.

### 2. Deployment
Clone this repository and navigate to the directory:
```bash
git clone [https://github.com/arsalan-khatri/Self-Hosted-n8n-and-Odoo-Complete-Deployement.git](https://github.com/arsalan-khatri/Self-Hosted-n8n-and-Odoo-Complete-Deployement.git)
cd Self-Hosted-n8n-and-Odoo-Complete-Deployement
