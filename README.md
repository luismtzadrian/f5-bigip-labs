# F5 BIG-IP Labs

![Platform](https://img.shields.io/badge/Platform-AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![F5](https://img.shields.io/badge/F5-BIG--IP%20VE-E4001B?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-00C851?style=flat-square)
![CCNP](https://img.shields.io/badge/Author-CCNP-1BA0D7?style=flat-square)

Hands-on F5 BIG-IP LTM lab series built on AWS — real configurations,
traffic flow analysis, and progressive feature builds.

---

## Lab Index

| # | Lab | Concepts | Status |
|---|-----|----------|--------|
| 01 | [Basic LTM Virtual Server](#lab-01--basic-ltm-virtual-server) | Node · Pool · VIP · SNAT Automap · HTTP Monitor | ✅ Done |
| 02 | Multi-member Pool + Load Balancing | Round Robin · Least Conn · member states | 🔜 Next |
| 03 | iRule — X-Forwarded-For | Header insert · client IP visibility | 🔜 Planned |
| 04 | SSL Offload | Client-side TLS termination · cert mgmt | 🔜 Planned |

---

## Lab 01 — Basic LTM Virtual Server

First working F5 LTM service path on AWS using BIG-IP VE (single-NIC)
and a Linux backend web server.

### Topology

```mermaid
graph TD
    A["💻 Mac Client\ncurl http://&lt;F5-PUBLIC-IP&gt;:8080"]

    subgraph INTERNET["🌐 Internet"]
        B["Public Routing"]
    end

    subgraph VPC["☁️ AWS VPC — 172.31.0.0/20"]
        subgraph F5BOX["F5 BIG-IP VE  (single-NIC)"]
            C["🔵 Virtual Server\nvs_backend_http\nVIP &lt;F5-SELF-IP&gt;:8080\nSNAT: Automap"]
        end
        subgraph BACKEND["EC2 — backend1 (t3.micro)"]
            D["🟢 Apache httpd\n&lt;BACKEND-PRIVATE-IP&gt;:80\n'Hello from the backend1'"]
        end
    end

    A -->|"TCP :8080 — src: home IP"| B
    B -->|"dst: &lt;F5-PUBLIC-IP&gt;:8080"| C
    C -->|"SNAT rewrites src → F5 self-IP\ndst: &lt;BACKEND-PRIVATE-IP&gt;:80"| D
    D -->|"reply to F5 self-IP"| C
    C -->|"F5 translates back\nsrc: &lt;F5-PUBLIC-IP&gt;"| A
```

### Why SNAT Automap?

In a single-NIC AWS deployment the backend has no route back to the real
client IP. SNAT Automap rewrites the source to the F5 self-IP so return
traffic always flows through F5, keeping the session symmetric.
Without it: backend responds directly to client → session breaks.

### F5 LTM Config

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

| Resource | Port | Source |
|----------|------|--------|
| F5 BIG-IP | 22, 8443, 8080 | Home IP only |
| backend1 | 22 | Home IP only |
| backend1 | 80 | 172.31.0.0/16 (VPC only — not public) |

### Validation

```bash
curl http://<F5-PUBLIC-IP>:8080
# Expected: Hello from the backend1
```

### Key Lessons

- Self-IP ending in `.0` is valid — `172.31.0.0/20` makes it a usable host
- `tmsh` doesn't support bash redirection. Exit to bash first: `tmsh list ltm > config.txt`
- SNAT Automap is required in single-NIC AWS for return traffic symmetry
- Create GitHub repos **empty** when pushing existing local repos

---

## Author

**Luis Adrian Martinez Vergara** · Network Associate Director · CCNP  
[iamadrian.tech](https://iamadrian.tech)