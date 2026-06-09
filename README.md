# ⚙️ Nginx Config Templates

Production-ready **Nginx configuration templates** for Node.js, Laravel/PHP, React/Vue/Angular SPA, and Load Balancer setups — with SSL, security headers, gzip, caching, and rate limiting built in.

Built by **Premkumar PG** — used across 15+ enterprise client servers at Hivelance Technologies.

---

## 📁 Templates Included

| File | Use Case |
|---|---|
| `nodejs.conf` | Node.js app with reverse proxy + SSL |
| `laravel.conf` | Laravel / PHP app with PHP-FPM + SSL |
| `react.conf` | React / Vue / Angular SPA + SSL |
| `load-balancer.conf` | Load balancer across multiple backend servers |

---

## ⚡ Features in Every Config

```
✅ HTTP → HTTPS redirect
✅ SSL/TLS (Let's Encrypt ready)
✅ TLS 1.2 & 1.3 only (no old protocols)
✅ Security headers (HSTS, X-Frame, XSS, CSRF)
✅ Gzip compression
✅ Static asset caching
✅ Access & error logging
✅ Block hidden files (.env, .git, .ht)
✅ Custom upload size limit
```

---

## 🚀 How to Use Any Template

### Step 1 — Copy the config
```bash
sudo cp nodejs.conf /etc/nginx/sites-available/yourdomain.com
```

### Step 2 — Edit placeholders
```bash
sudo nano /etc/nginx/sites-available/yourdomain.com
```

Replace these in the file:
```
YOUR_DOMAIN        → yourdomain.com
YOUR_PORT          → 3000 (Node.js port)
YOUR_WEBROOT       → /var/www/myapp
YOUR_PHP_VERSION   → 8.2 (for Laravel)
```

### Step 3 — Enable the site
```bash
sudo ln -s /etc/nginx/sites-available/yourdomain.com \
           /etc/nginx/sites-enabled/yourdomain.com
```

### Step 4 — Test & reload
```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Step 5 — Add SSL (if not done)
```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

---

## 📋 Template Details

### 1. `nodejs.conf` — Node.js Reverse Proxy
```nginx
# Key settings:
proxy_pass http://127.0.0.1:YOUR_PORT;
proxy_set_header X-Real-IP $remote_addr;
limit_req zone=api burst=20 nodelay;   # Rate limiting
```
Best for: Express.js, NestJS, Next.js, Fastify apps

---

### 2. `laravel.conf` — Laravel / PHP
```nginx
# Key settings:
root YOUR_WEBROOT/public;
fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
try_files $uri $uri/ /index.php?$query_string;
```
Best for: Laravel, CodeIgniter, plain PHP apps

---

### 3. `react.conf` — React / Vue / Angular SPA
```nginx
# Key settings:
try_files $uri $uri/ /index.html;   # SPA routing
expires 1y;                          # Aggressive asset cache
no-cache for index.html              # Always fresh entry point
```
Best for: React, Vue, Angular, Svelte frontends

---

### 4. `load-balancer.conf` — Load Balancer
```nginx
# Key settings:
upstream backend_pool {
    least_conn;
    server 192.168.1.101:3000 weight=3;
    server 192.168.1.102:3000 weight=1;
    server 192.168.1.103:3000 backup;
}
```
Best for: High traffic apps, HA setups, multiple app servers

---

## 🛠️ Real-World Use Case

> Used these configs to deploy **15+ enterprise client applications** at Hivelance Technologies.
> Node.js + Nginx reverse proxy for REST APIs, Laravel configs for CMS platforms,
> React configs for frontend dashboards, and load balancer for high-availability setups.
> 99.9% uptime maintained across all deployments.

---

## 👨‍💻 Author

**Premkumar PG** — Linux Server Administrator & DevOps Engineer

- 📧 premkumarpg2231@gmail.com
- 📞 +91 99441 59546
- 🔗 [LinkedIn](https://linkedin.com/in/premkumar-pg)
- 🐙 [GitHub](https://github.com/premkumarpg)
- 📍 Bangalore, Karnataka

---

## 📄 License

MIT License — free to use, modify and distribute.
