
# VLESS over WebSocket (WS) on Google Cloud Run + CDN

This project allows you to deploy a **VLESS proxy** server over **WebSocket** using **Xray-core**, fully containerized with Docker and deployed to **Google Cloud Run**, fronted by **Google Cloud CDN**.

---

# Features

- ✔️ VLESS over WebSocket (WS)
- ✔️ Deployed on Google Cloud Run (serverless + autoscaling)
- ✔️ Works with Google Cloud Load Balancer + CDN
- ✔️ Dockerized and easy to deploy
- ✔️ Designed for domain fronting, bypassing, FreeNet

---

# ⚠️ Important Notice

- ❌ Google Cloud IPs starting with `34.*` and `35.*` **do NOT work** reliably with V2Ray/VLESS.
- ✅ Use a **custom domain with HTTPS** via **Google Load Balancer + CDN** for proper functionality.

---

## 🔧 Configuration Overview

### `config.json`
```json
{
  "inbounds": [
    {
      "port": 8080,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "dcdd3214-c106-45d2-82e2-598c1e7bd121",
            "level": 0
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/imkothu"
        }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom"
    }
  ]
}
````

> 🔐 Replace the UUID with your own for security. You can generate you uuid at www.uuidgenerator.net

---

## 🐳 Docker Deployment

### Step 1: Build Docker Image

```bash
docker build -t gcr.io/YOUR_PROJECT_ID/vless-ws .
```

### Step 2: Push to Container Registry

```bash
docker push gcr.io/YOUR_PROJECT_ID/vless-ws
```

### Step 3: Deploy to Google Cloud Run

```bash
gcloud run deploy vless-ws \
  --image gcr.io/YOUR_PROJECT_ID/vless-ws \
  --platform managed \
  --region asia-northeast1 \
  --allow-unauthenticated \
  --port 8080
```

> ☑️ Make sure to allow **unauthenticated access** so that you can connect without authenticating. Most of v2ray client doesn't have authentication option.

---

# 🌐 Setup Google CDN + Load Balancer

1. Go to **Google Cloud Console > Network services > Load balancing**
2. Create a new **HTTP(S) Load Balancer**
3. Add your **Cloud Run service** as a backend
4. **Enable CDN** on the backend
5. Attach a **custom domain** and **SSL certificate**

> 🔒 HTTPS is handled by Google; no need to configure TLS in Xray.

---

## Client Configuration (V2Ray, Xray)

Use the following settings in your client app: (change your uuid and wspath in json file and in doker file accordingly)

| Setting    | Value                                  |
| ---------- | -------------------------------------- |
| Protocol   | VLESS                                  |
| Address    | `your.domain.com`                      |
| Port       | `443` (HTTPS)                          |
| UUID       | `dcdd3214-c106-45d2-82e2-598c1e7bd121` |
| Encryption | none                                   |
| Transport  | WebSocket (WS)                         |
| WS Path    | `/imkothu`                           |
| TLS        | Yes (via Google CDN)                   |

---

## 🧪 Tested Clients

* ✅ **Windows**: V2RayN
* ✅ **Android**: SagerNet / V2RayNG (Download client app at googleplay)
* ✅ **iOS**: Streisand / V2Box (Download client app at Appstore)
* ✅ **macOS/Linux**: Xray CLI

# (After downloading the client app, tap on (+) sign and Import from Clipboard> then the address should be like this 

vless://[your-uuid]@[your_domain].run.app:443?encryption=none&security=tls&type=ws&host=[your_domain].run.app&path=/[your_path_name]#CloudRun-VLESS
here in my app, [your_domain] = thuratun.europe-west1.run.app   [your_uuid] = dcdd3214-c106-45d2-82e2-598c1e7bd121   [your_path_name] = imkothu
---

## 🛡 Tips for Better Stealth

* Use random UUIDs and WS paths
* Combine with Cloudflare DNS and proxy
* Rotate domains if needed
* Enable logs in debug environments only


#Important 
Use your own random uuid and rand path.

+++ You should download this raw file in zip first and edit your configuration using notepad, for example, editing uuid and path. +++ Then upload it on your GitHub account.
---

## 📄 License

This project is licensed under the **MIT License**.

---

# Author

For educational  purpose only. And credited to everyone who created first (https://t.me/imkothu)
Email: contact@thuratun.om
Visit: thuratun.com

---



