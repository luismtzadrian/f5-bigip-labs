# 🔵 F5 BIG-IP Labs

> Hands-on F5 BIG-IP LTM lab series built on AWS — documenting real configurations,
> traffic flow analysis, and progressive feature builds.

![Platform](https://img.shields.io/badge/Platform-AWS-orange?style=flat-square&logo=amazon-aws)
![F5](https://img.shields.io/badge/F5-BIG--IP%20VE-red?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

---

## Lab Index

| # | Lab | Concepts Covered | Status |
|---|-----|-----------------|--------|
| 01 | [Basic LTM Virtual Server](labs/01-ltm-basic-vip/) | Node, Pool, VIP, SNAT Automap, HTTP Monitor | ✅ Complete |
| 02 | Multi-member Pool + Load Balancing | Round Robin, Least Connections, member states | 🔜 Next |
| 03 | iRule — X-Forwarded-For | Header insertion, client IP visibility | 🔜 Planned |
| 04 | SSL Offload | Client-side TLS termination, cert management | 🔜 Planned |

---

## Lab 01 — Basic LTM Virtual Server

### Objective
Build the first working F5 LTM service path using AWS-hosted BIG-IP VE
and a Linux backend web server.

### Topology

┌─────────────────┐
                │   Mac Client    │
                │  curl :8080     │
                └────────┬────────┘
                         │ TCP :8080
                         ▼
                    [ Internet ]
                         │
                         ▼
          ┌──────────────────────────────┐
          │         AWS VPC              │
          │      172.31.0.0/20           │
          │                              │
          │  ┌────────────────────────┐  │
          │  │    F5 BIG-IP VE        │  │
          │  │  VIP: <F5-SELF-IP>     │  │
          │  │  Port: 8080            │  │
          │  │  SNAT: Automap         │  │
          │  │  Pool: backend_http    │  │
          │  └───────────┬────────────┘  │
          │              │ TCP :80       │
          │              ▼               │
          │  ┌────────────────────────┐  │
          │  │  backend1 (t3.micro)   │  │
          │  │  Amazon Linux 2023     │  │
          │  │  Apache httpd          │  │
          │  │  <BACKEND-PRIVATE-IP>  │  │
          │  └────────────────────────┘  │
          └──────────────────────────────┘


### Traffic Flow

**Request path:**
Mac → Internet → F5 VIP:8080 → SNAT rewrites src IP → backend1:80

**Return path:**
backend1 → replies to F5 SNAT IP → F5 translates back → Mac

> **Why SNAT?** In a single-NIC AWS deployment, the backend has no route
> back to the real client IP. SNAT Automap rewrites the source to the F5
> self-IP so return traffic always flows back through F5, keeping the
> session symmetric.

### F5 LTM Configuration

```tcl
ltm virtual vs_backend_http {
    destination <F5-SELF-IP>:8080
    ip-protocol tcp
    pool pool_backend_http
    profiles { tcp { } }
    source 0.0.0.0/0
    source-address-translation { type automap }
    translate-address enabled
    translate-port enabled
}

ltm pool pool_backend_http {
    members {
        backend1:http {
            address <BACKEND-PRIVATE-IP>
            session monitor-enabled
            state up
        }
    }
    monitor http
}

ltm node backend1 {
    address <BACKEND-PRIVATE-IP>
    description "AWS backend web server"
}
```

### Security Group Design

| Resource | Rule | Source |
|----------|------|--------|
| F5 BIG-IP | TCP 22, 8443, 8080 | Home IP only |
| backend1 | TCP 22 | Home IP only |
| backend1 | TCP 80 | 172.31.0.0/16 (VPC only) |

> Backend is never directly exposed to the internet. All public traffic
> flows through the F5 VIP.

### Key Lessons Learned

- A self-IP ending in `.0` is valid when the subnet mask is `/20` —
  `172.31.0.0/20` makes `.0` a usable host address
- `tmsh` shell does not support bash redirection (`>`). Exit to bash
  first: `tmsh list ltm > f5-config.txt`
- SNAT Automap is required in single-NIC AWS deployments for return
  traffic symmetry
- Always create GitHub repos **empty** when pushing an existing local
  repo to avoid merge conflicts on init

### Validation

```bash
curl http://<F5-PUBLIC-IP>:8080
# Expected: Hello from the backend1
```

---

## Environment

| Component | Detail |
|-----------|--------|
| F5 BIG-IP | VE — AWS (single-NIC) |
| Backend | EC2 t3.micro, Amazon Linux 2023 |
| Web server | Apache httpd |
| Backup | UCS archive saved post-lab |

---

## Author

**Luis Adrian Martinez** · Network Associate Director  
CCNP · Gen AI Yellow Belt · [iamadrian.tech](https://iamadrian.tech)