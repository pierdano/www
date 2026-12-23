# www
# A Google VM offers backend to my private Website
# 🚀 AI Portfolio & Hybrid Cloud Infrastructure

Piattaforma web personale e laboratorio di automazione AI progettati per ospitare un portfolio interattivo, un blog dinamico in Python e agenti AI orchestrati tramite **n8n**.

L'intera architettura è costruita con un approccio **Zero-Cost Hybrid Cloud**, separando il livello pubblico (frontend + reverse proxy sicuro) dal livello di calcolo privato su macchina virtuale Linux senza porte esposte su Internet.

🌐 **Live Demo:** https://adriano.is-a.si

---

## 🏗️ Architettura del Sistema

```text
┌────────────────────┐
│  Browser Recruiter │
└─────────┬──────────┘
          │ HTTPS (SSL/TLS)
          ▼
┌──────────────────────────────────────────────────────────┐
│  SEUS Hosting (Frontend + Secure PHP API Gateway)        │
│  • Ospita UI statica (HTML/CSS/JS)                       │
│  • api.php agisce da router proxy lato server            │
│  • Inietta Header segreti (X-Auth-Token) da secrets.php  │
└─────────┬────────────────────────────────────────────────┘
          │ Tunnel Cifrato (ngrok)
          ▼
┌──────────────────────────────────────────────────────────┐
│  Google Cloud VM (Debian Linux • Docker Compose)         │
│  • Nessuna porta pubblica aperta nel firewall            │
│  • Ottimizzazione memoria (Swap 2GB + Resource Limits)   │
│                                                          │
│  ├── [ngrok]   Tunnel inverso verso la rete interna      │
│  ├── [Nginx]   Reverse proxy interno per i microservizi  │
│  ├── [n8n]     Orchestrazione workflow e agenti AI       │
│  └── [Flask]   Blog dinamico Python + SQLAlchemy         │
└──────────────────────────────────────────────────────────┘
```

### Perché questa architettura?
* **Sicurezza *Zero-Trust* del Backend:** La VM su Google Cloud non espone alcuna porta pubblica (HTTP/HTTPS chiusi nel firewall). Tutto il traffico entra esclusivamente tramite tunnel cifrato **ngrok**.
* **Protezione delle API Key:** Il browser del visitatore non comunica mai direttamente con la VM né conosce l'URL del tunnel. Tutte le richieste passano da un gateway PHP (`api.php`) che aggiunge gli header di autenticazione lato server prima di inoltrare i payload.
* **Efficienza delle Risorse:** L'intero stack containerizzato (`n8n`, `ngrok`, `Nginx`, `Flask`) è ottimizzato per girare 24/7 su un'istanza `e2-micro` (1 GB RAM + 2 GB Swap) tramite limiti di memoria espliciti su Docker Compose.

---

## 🛠️ Stack Tecnologico

* **Frontend & API Gateway:** HTML5, CSS3, Vanilla JavaScript (`Fetch API`), PHP 8 (cURL Proxy), Apache (`.htaccess` hardening).
* **AI & Automation:** n8n (Webhook & Chat Triggers, Header Auth, LLM Integrations).
* **Backend & Web App:** Python 3, Flask, SQLAlchemy, Gunicorn.
* **Infrastruttura & DevOps:** Google Cloud Platform (Compute Engine Debian), Docker, Docker Compose, ngrok, Nginx, Let's Encrypt SSL.

---

## 📂 Struttura del Repository

```text
├── frontend-seus/           # Codice deployato sull'hosting pubblico (adriano.is-a.si)
│   ├── index.html           # Interfaccia portfolio e demo interattive AI
│   ├── api.php              # Router universale verso i webhook n8n
│   ├── secrets.example.php  # Template configurazione variabili riservate
│   └── .htaccess            # Redirect HTTPS forzato e protezione file sensibili
│
├── vm-infrastructure/       # Stack containerizzato su Google Cloud VM
│   ├── docker-compose.yml   # Definizione servizi, reti interne e limiti RAM
│   ├── nginx/               # Configurazione reverse proxy interno
│   └── flask-blog/          # Applicazione blog dinamica in Python Flask
│
├── n8n-workflows/           # Esportazioni JSON dei flussi AI e automazioni
│   └── ssl-reminder.json    # Automazione Gmail per monitoraggio scadenza SSL (85 gg)
│
└── docs/                    # Documentazione tecnica e guide di deployment
    └── setup-guide.md       # Guida passo-passo all'installazione dell'infrastruttura
```

---

## ⚙️ Setup Rapido (Riproducibilità)

1. **Infrastruttura VM:**
   * Copiare `vm-infrastructure/.env.example` in `.env` e inserire il proprio `NGROK_AUTHTOKEN`.
   * Avviare i container con `docker-compose up -d`.
2. **Frontend & Gateway:**
   * Rinominare `frontend-seus/secrets.example.php` in `secrets.php` e inserire l'URL del tunnel ngrok e il token segreto.
   * Caricare il contenuto di `frontend-seus/` nella root pubblica dell'hosting.
3. **Workflow n8n:**
   * Importare i file JSON dalla cartella `n8n-workflows/` nell'editor n8n, configurare le credenziali `Header Auth` (`X-Auth-Token`) e attivare i flussi.

---

## 👨‍💻 Autore

**Adriano** — *AI Automation & Backend Developer*  
* 🔗 Portfolio: https://adriano.is-a.si
* 💼 LinkedIn: 
