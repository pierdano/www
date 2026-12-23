# www
# A Google VM offers backend to my private Website
# 🚀 AI Portfolio & Hybrid Cloud Infrastructure

Personal web platform and AI automation lab designed to host an interactive portfolio, a dynamic Python blog, and AI agents orchestrated via **n8n**.

The entire architecture is built using a **Zero-Cost Hybrid Cloud** approach, decoupling the public layer (frontend + secure reverse proxy) from the private compute layer on a Linux virtual machine with zero inbound ports exposed to the internet.

🌐 **Live Demo:** adriano.is-a.si

---

## 🏗️ System Architecture

```text
┌────────────────────┐
│ Recruiter Browser  │
└─────────┬──────────┘
          │ HTTPS (SSL/TLS)
          ▼
┌──────────────────────────────────────────────────────────┐
│  SEUS Hosting (Frontend + Secure PHP API Gateway)        │
│  • Hosts static UI (HTML/CSS/JS)                         │
│  • api.php acts as a server-side proxy router            │
│  • Injects secret headers (X-Auth-Token) from secrets.php│
└─────────┬────────────────────────────────────────────────┘
          │ Encrypted Tunnel (ngrok)
          ▼
┌──────────────────────────────────────────────────────────┐
│  Google Cloud VM (Debian Linux • Docker Compose)         │
│  • Zero public ports open in the firewall                │
│  • Memory optimization (2GB Swap + Resource Limits)      │
│                                                          │
│  ├── [ngrok]   Reverse tunnel into the internal network  │
│  ├── [Nginx]   Internal reverse proxy for microservices  │
│  ├── [n8n]     Workflow orchestration & AI agents        │
│  └── [Flask]   Dynamic Python blog + SQLAlchemy          │
└──────────────────────────────────────────────────────────┘
```

### Why This Architecture?
* **Zero-Trust Backend Security:** The Google Cloud VM exposes zero public ports (HTTP/HTTPS are blocked at the firewall level). All traffic enters exclusively through an encrypted **ngrok** tunnel.
* **API Key & Endpoint Protection:** The visitor's browser never communicates directly with the VM nor knows the tunnel URL. Every request goes through a server-side PHP gateway (`api.php`) that injects authentication headers before forwarding payloads.
* **Resource Efficiency:** The entire containerized stack (`n8n`, `ngrok`, `Nginx`, `Flask`) is optimized to run 24/7 on an `e2-micro` instance (1 GB RAM + 2 GB Swap) using explicit Docker Compose memory limits.

---

## 🛠️ Tech Stack

* **Frontend & API Gateway:** HTML5, CSS3, Vanilla JavaScript (`Fetch API`), PHP 8 (cURL Proxy), Apache (`.htaccess` hardening).
* **AI & Automation:** n8n (Webhook & Chat Triggers, Header Auth, LLM Integrations).
* **Backend & Web App:** Python 3, Flask, SQLAlchemy, Gunicorn.
* **Infrastructure & DevOps:** Google Cloud Platform (Compute Engine Debian), Docker, Docker Compose, ngrok, Nginx, Let's Encrypt SSL.

---

## 📂 Repository Structure

```text
├── frontend-seus/           # Code deployed to public hosting (adriano.is-a.si)
│   ├── index.html           # Portfolio UI and interactive AI demos
│   ├── api.php              # Universal router to n8n webhooks
│   ├── secrets.example.php  # Configuration template for sensitive variables
│   └── .htaccess            # Forced HTTPS redirect and sensitive file protection
│
├── vm-infrastructure/       # Containerized stack running on Google Cloud VM
│   ├── docker-compose.yml   # Service definitions, internal networks & RAM limits
│   ├── nginx/               # Internal reverse proxy configuration
│   └── flask-blog/          # Dynamic Python Flask blog application
│
├── n8n-workflows/           # JSON exports of AI workflows and automations
│   └── ssl-reminder.json    # Gmail automation for SSL expiration alerts (85 days)
│
└── docs/                    # Technical documentation and deployment guides
    └── setup-guide.md       # Step-by-step infrastructure installation guide
```

---

## ⚙️ Quick Setup (Reproducibility)

1. **VM Infrastructure:**
   * Copy `vm-infrastructure/.env.example` to `.env` and add your `NGROK_AUTHTOKEN`.
   * Start the containers with `docker-compose up -d`.
2. **Frontend & Gateway:**
   * Rename `frontend-seus/secrets.example.php` to `secrets.php` and set your ngrok tunnel URL and secret token.
   * Upload the contents of `frontend-seus/` to the hosting public root.
3. **n8n Workflows:**
   * Import the JSON files from `n8n-workflows/` into the n8n editor, configure your `Header Auth` (`X-Auth-Token`) credentials, and activate the workflows.

---

## 👨‍💻 Author

**Adriano** — *AI Automation & Backend Developer*  
* 🔗 Portfolio: [adriano.is-a.si](https://is-a.si)
* 💼 LinkedIn: 
