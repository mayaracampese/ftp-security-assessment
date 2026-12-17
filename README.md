# FTP Security Assessment

**Weak Credentials Testing in an Isolated Lab Environment**

## 1. Project Overview

This project presents a security assessment of an FTP service in an isolated laboratory environment.

The objective was to identify the FTP service, evaluate its authentication security and demonstrate the risks associated with weak credentials.

## 2. Lab Environment

- Attacking machine: Kali Linux
- Target machine: Metasploitable 2
- Network: Isolated virtual lab

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network and service discovery |
| Hydra | Authentication security testing |
| Kali Linux | Security testing environment |
| Metasploitable 2 | Intentionally vulnerable target |

## 4. Methodology

The assessment was performed in the following stages:

1. Preparation of the isolated laboratory.
2. Network configuration and connectivity verification.
3. Identification of the FTP service using Nmap.
4. Controlled authentication testing using Hydra.
5. Analysis of the results.

## 5. Findings

The assessment identified an accessible FTP service and demonstrated that a valid credential could be discovered using a controlled password-list test.

This result highlights the risks associated with weak or default credentials.

## 6. Security Recommendations

- Replace default credentials.
- Enforce strong password policies.
- Limit authentication attempts.
- Monitor failed login attempts.
- Restrict FTP access to authorized systems.
- Prefer secure file transfer protocols such as SFTP.

## 7. Disclaimer

This assessment was conducted exclusively in an isolated and authorized laboratory environment using intentionally vulnerable systems.

No external systems were targeted.

## 8. Author

**Mayara Campese**

Cybersecurity | Blue Team | Network Security

## 9. Laboratory Evidence

### 1. Lab Setup
![Lab Setup](01-lab-setup.png)

### 2. Network Configuration
![Network Configuration](02-network-config.png)

### 3. Connectivity Test
![Connectivity Test](03-connectivity-test.png)

### 4. Service Discovery
![Service Discovery](04-service-discovery.png)

### 5. Network Reachability
![Network Reachability](05-network-reachability.png)

### 6. FTP Port Scan
![FTP Port Scan](06-ftp-port-scan.png)

### 7. Authentication Test
![Authentication Test](07-authentication-test.png)
