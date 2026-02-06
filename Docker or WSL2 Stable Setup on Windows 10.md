<p align="center">
  <h1 align="center">🐳 Docker + WSL2 Stable Setup</h1>
  <p align="center">
    <b>Windows 10 · WSL2 · Pakistan ISPs · No Docker Desktop</b>
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-CE-blue?logo=docker" />
  <img src="https://img.shields.io/badge/WSL2-Ubuntu-orange?logo=ubuntu" />
  <img src="https://img.shields.io/badge/Node-20-green?logo=node.js" />
  <img src="https://img.shields.io/badge/Status-Stable-success" />
</p>

---

## 🚨 The Problem (Real World)

If you are on **Windows 10 + WSL2**, Docker builds often fail with:

- ❌ `TLS handshake timeout`
- ❌ `ECONNRESET`
- ❌ `npm install` stuck forever
- ❌ Works on **AWS EC2** but not on **Laptop**

> Root cause: **WSL2 NAT + ISP MTU + DNS mismatch**

This guide fixes it **permanently**.

---

## 🧠 How This Fix Works (At a Glance)

```

Windows (MTU Fix)
↓
WSL2 (systemd + DNS)
↓
Docker (MTU + DNS)
↓
Docker Build (--network=host)
↓
✅ Stable Builds

````

---

## ⚙️ One-Time System Setup (DO THIS ONCE)

### 🪟 Step 1: Windows MTU Fix
**PowerShell (Run as Admin)**

```powershell
netsh interface ipv4 set subinterface "vEthernet (WSL)" mtu=1400 store=persistent
````

✔ Prevents packet fragmentation on Pakistani ISPs

---

### 🐧 Step 2: Enable systemd + Disable Auto DNS (WSL)

Edit:

```bash
sudo nano /etc/wsl.conf
```

```ini
[boot]
systemd=true

[network]
generateResolvConf=false
```

Restart WSL:

```powershell
wsl --shutdown
```

---

### 🌐 Step 3: Stable DNS (WSL)

```bash
sudo rm /etc/resolv.conf
sudo nano /etc/resolv.conf
```

```txt
nameserver 8.8.8.8
nameserver 8.8.4.4
```

Lock it:

```bash
sudo chattr +i /etc/resolv.conf
```

---

## 🐳 Docker Installation (WSL Ubuntu)

```bash
sudo apt update
sudo apt install ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

---

## 🔧 Docker Daemon Hardening

Edit:

```bash
sudo nano /etc/docker/daemon.json
```

```json
{
  "mtu": 1400,
  "dns": ["8.8.8.8", "8.8.4.4"]
}
```

Restart:

```bash
sudo systemctl restart docker
```

Verify:

```bash
docker network inspect bridge | grep mtu
```

✅ Expected: `1400`

---

## 📐 Project Rules (NON-NEGOTIABLE)

| Rule                           | Status      |
| ------------------------------ | ----------- |
| Install deps inside Dockerfile | ❌ Never     |
| Keep deps in package.json      | ✅ Always    |
| Commit package-lock.json       | ✅ Required  |
| Use `--network=host`           | ✅ Mandatory |

---

## 🏗️ Production-Ready Dockerfile

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app

RUN npm config set fetch-retries 10 && \
    npm config set fetch-retry-maxtimeout 600000 && \
    npm config set fetch-timeout 600000

COPY package.json package-lock.json* ./
RUN npm install --legacy-peer-deps

COPY . .
RUN npm run build

FROM nginx:stable-alpine
RUN rm -rf /usr/share/nginx/html/*

COPY --from=builder /app/dist /usr/share/nginx/html

RUN printf "server {\n\
  listen 80;\n\
  location / {\n\
    root /usr/share/nginx/html;\n\
    index index.html;\n\
    try_files \\$uri \\$uri/ /index.html;\n\
  }\n\
}" > /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

## ▶️ Build & Run

```bash
docker build --network=host -t myapp .
docker run -p 3000:80 myapp
```

Open 👉 **[http://localhost:3000](http://localhost:3000)**

---

## ✅ Tested Environment

* Windows 10 (19045)
* WSL2 Ubuntu
* Docker CE (no Docker Desktop)
* Node 20 + Vite
* Pakistan ISPs (PTCL / Nayatel)
