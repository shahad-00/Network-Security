![Network Security Practical Labs](assets/banner.svg)

![5 Labs](https://img.shields.io/badge/5_Labs-1e4f8f?style=for-the-badge) ![Kali Linux](https://img.shields.io/badge/Kali_Linux-1e4f8f?style=for-the-badge&logo=kalilinux&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-1e4f8f?style=for-the-badge) ![OpenSSL](https://img.shields.io/badge/OpenSSL-1e4f8f?style=for-the-badge&logo=openssl&logoColor=white)

**Contents:** [Overview](#overview) · [Environment and Tools](#environment) · [Lab Index](#labs) · [What I Practiced](#learned) · [Repository Structure](#structure)

<a name="overview"></a>

![Overview](assets/header-overview.svg)

Practical network security labs covering encryption, hashing, integrity verification, Nmap scanning, password security and firewall configuration.

<a name="environment"></a>

![Environment and Tools](assets/header-environment.svg)

The labs were completed on **Windows** and **Kali Linux**, with a virtual machine in **VirtualBox** used as a web server for the firewall lab.

![Kali Linux](https://img.shields.io/badge/Kali_Linux-1e4f8f?style=flat&logo=kalilinux&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-1e4f8f?style=flat) ![OpenSSL](https://img.shields.io/badge/OpenSSL-1e4f8f?style=flat&logo=openssl&logoColor=white) ![Windows](https://img.shields.io/badge/Windows-1e4f8f?style=flat) ![VirtualBox](https://img.shields.io/badge/VirtualBox-1e4f8f?style=flat&logo=virtualbox&logoColor=white) ![CrypTool](https://img.shields.io/badge/CrypTool-1e4f8f?style=flat)

<a name="labs"></a>

![Lab Index](assets/header-labs.svg)

| # | Lab | Focus | Tools |
| --- | --- | --- | --- |
| 00 | [Environment and Tools](labs/Lab_0_Environment.md) | Overview of the systems and tools used | Windows, Kali Linux |
| 01 | [Symmetric and Asymmetric Encryption](labs/Lab_1_Encryption.md) | RC4 in CrypTool, RSA, ccrypt and OpenSSL key generation | CrypTool, ccrypt, OpenSSL |
| 02 | [Hashing and File Integrity Verification](labs/Lab_2_Hashing.md) | MD5, SHA-1 and SHA-256 checksums and detecting changes | WinMD5Free, md5sum, sha256sum |
| 03 | [Network Scanning Using Nmap](labs/Lab_3_Nmap.md) | Host and subnet scans, open ports, services and OS detection | Nmap, ipconfig |
| 04 | [Password Recovery and Firewall Configuration](labs/Lab_4_Passwords_Firewall.md) | Dictionary attacks, salting, and firewall rules for a web server | iSunshare, IIS, VirtualBox |

<a name="learned"></a>

![What I Practiced](assets/header-learned.svg)

- The difference between shared-key and public-key encryption
- Using hashes to verify that a file has not changed
- Discovering devices, open ports and services with Nmap
- Why salting protects passwords against dictionary attacks
- Telling a web-server error apart from a firewall block

<a name="structure"></a>

![Repository Structure](assets/header-structure.svg)

```text
.
├── labs/
│   ├── Lab_0_Environment.md  # Environment and Tools
│   ├── Lab_1_Encryption.md   # Symmetric and Asymmetric Encryption
│   ├── Lab_2_Hashing.md      # Hashing and File Integrity Verification
│   ├── Lab_3_Nmap.md         # Network Scanning Using Nmap
│   └── Lab_4_Passwords_Firewall.md# Password Recovery and Firewall Configuration
├── assets/                   # README artwork
└── README.md
```

![footer](assets/footer.svg)
