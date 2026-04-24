# SecurePerimeter: OIDC-Protected Zero Trust Gateway

[![DevOps](https://img.shields.io/badge/DevOps-Networking-blue)](https://github.com/AnupamDhiman)
[![Security](https://img.shields.io/badge/Security-IAM%20%2F%20OIDC-red)](https://github.com/AnupamDhiman)
[![Infrastructure](https://img.shields.io/badge/Infrastructure-Docker-green)](https://github.com/AnupamDhiman)

## 🎯 Project Overview
This project demonstrates a **Zero-Trust Infrastructure** pattern. Instead of relying on application-level login screens, it uses an **Identity-Aware Proxy** (OAuth2-Proxy) to protect isolated services. This is a critical pattern for high-security enterprise environments, where defense-in-depth and centralized IAM are mandatory.

### Key Skills Demonstrated:
- **IAM (Identity & Access Management):** Centralized identity management using Keycloak.
- **Networking:** Network isolation where internal services have NO public ports.
- **Authentication Protocols:** OIDC (OpenID Connect) and OAuth2 flows.
- **Reverse Proxying:** Using an edge gateway to handle authentication before traffic reaches the app.
- **Infrastructure as Code:** Fully reproducible environment via Docker Compose.

---

## 🏗️ Architecture & Flow

The architecture follows the **Identity-Aware Proxy (IAP)** pattern.

### The Flow:
1. **Request:** User attempts to access `http://localhost:4180`.
2. **Intercept:** The Gateway (OAuth2-Proxy) checks for a valid session cookie.
3. **Redirect:** If no cookie exists, the user is redirected to **Keycloak (IdP)**.
4. **Auth:** User logs into Keycloak. Keycloak sends an OIDC Authorization Code back to the Gateway.
5. **Exchange:** Gateway exchanges the code for a JWT (JSON Web Token) via a back-channel.
6. **Access:** Gateway sets a secure cookie and forwards the request to the **Isolated Nginx App**.

```mermaid
sequenceDiagram
    participant User
    participant Gateway as OAuth2-Proxy
    participant IDP as Keycloak (IAM)
    participant App as Internal Nginx

    User->>Gateway: Request http://localhost:4180
    Gateway-->>User: Redirect to Keycloak (OIDC Flow)
    User->>IDP: Enter Credentials
    IDP-->>User: Auth Code
    User->>Gateway: Return Auth Code
    Gateway->>IDP: Exchange Code for JWT
    IDP-->>Gateway: JWT Token (Identity)
    Gateway-->>User: Set Secure Session Cookie
    Gateway->>App: Forward Request with Headers
    App-->>User: Protected Content
```

---

## 🚀 Quick Start (1-Hour Roadmap)

### 1. Provision Infrastructure
```bash
git clone https://github.com/AnupamDhiman/SecurePerimeter.git
cd SecurePerimeter
docker-compose up -d
```

### 2. Configure the IAM Provider (Keycloak)
- **Login:** Access `http://localhost:8080` (admin/admin).
- **Realm:** Create a realm named `SecureProject`.
- **Client:** Create a client `gateway-proxy`.
    - Enable **Client Authentication**.
    - Redirect URI: `http://localhost:4180/oauth2/callback`.
- **Secret:** Go to 'Credentials' tab, copy the **Client Secret**.

### 3. Update the Perimeter
Update your `docker-compose.yml` with the actual secret from Keycloak:
```yaml
environment:
  OAUTH2_PROXY_CLIENT_SECRET: "PASTE_YOUR_SECRET_HERE"
```
Restart the gateway: `docker-compose up -d gateway`.

---

## 🛡️ Security Highlights

### 1. Zero Public Exposure
The `internal-app` (Nginx) has **no host ports** mapped. It is physically impossible to access it from the internet without going through the authenticated Gateway.

### 2. Group-Based Access Control (RBAC)
The configuration is pre-set to look for an `admin-group` in the OIDC token. This demonstrates your ability to manage **Privileged Access Management (PAM)**.

### 3. Identity Propagation
The Gateway can be configured to pass the user's ID, Email, and Groups as HTTP Headers (`X-Auth-Email`) to the backend, allowing the app to know exactly who is logged in without having its own database.

---

## 📈 Future Enhancements (Roadmap)
- [ ] Add **Trivy** vulnerability scanning to the CI/CD pipeline.
- [ ] Deploy to **Kubernetes** using a Helm Chart.
- [ ] Integrate **HashiCorp Vault** for dynamic secret management of OIDC credentials.

---
**Author:** Anupam Dhiman  
**Focus:** DevOps | Networking | Cyber Security | IAM
