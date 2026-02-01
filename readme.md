# Cloud VM Setup Guide (AWS & GCP)

**complete, beginner‑friendly, step‑by‑step guide**

* Create an **Ubuntu Virtual Machine (VM)** on **AWS EC2** and **Google Cloud Platform (GCP)**
* Connect to the VM using **SSH**
* Install a **Desktop GUI** on Ubuntu
* Access the VM from a **remote PC using Remote Desktop (RDP / XRDP)**

Every step is written so that **anyone can follow it from scratch**.

---

## TABLE OF CONTENTS

1. Prerequisites
2. AWS EC2 Ubuntu VM Setup

   * Create Instance
   * Connect via SSH
   * Install GUI & XRDP
   * Remote Desktop Connection
3. GCP Ubuntu VM Setup

   * Create VM
   * Connect via SSH
   * Install GUI & XRDP
   * Firewall Configuration
   * Remote Desktop Connection
4. Common Fixes & Tips
5. Cost & Security Best Practices

---

## 1. PREREQUISITES

Before starting, make sure you have:

* A laptop/PC with **Windows / Linux / macOS**
* A stable internet connection
* An **AWS account** (free tier is enough)
* A **Google Cloud account** (free credits recommended)
* Basic idea of copy‑paste commands (no advanced Linux knowledge required)

---

# PART A — AWS EC2 UBUNTU VM SETUP

## 2. CREATE UBUNTU VM ON AWS EC2

### Step 1: Login to AWS

1. Go to [https://aws.amazon.com](https://aws.amazon.com)
2. Click **Sign in to the Console**
3. Login with your credentials

---

### Step 2: Open EC2 Dashboard

1. In the AWS search bar, type **EC2**
2. Open **EC2 → Instances**
3. Click **Launch Instance**

---

### Step 3: Configure Instance

**Name**:

```
ubuntu-gui-ec2
```

**AMI (OS)**:

* Select **Ubuntu Server 22.04 LTS (64‑bit)**

**Instance Type**:

* `t2.micro` (Free tier)
* OR `t3.small` for smoother GUI

---

### Step 4: Create Key Pair

1. Click **Create new key pair**
2. Name: `ubuntu-ec2-key`
3. Type: RSA
4. Format: `.pem`
5. Download and store safely

> ⚠️ Losing this key means losing access to the VM

---

### Step 5: Network & Security Group

Allow the following **Inbound Rules**:

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |
| RDP  | 3389 | My IP  |

---

### Step 6: Launch Instance

1. Click **Launch Instance**
2. Wait until **Instance State = Running**
3. Copy **Public IPv4 Address**

---

## 3. CONNECT TO AWS VM USING SSH

### Step 7: Open Terminal on Local PC

Navigate to the folder where `.pem` file exists:

```bash
cd Downloads
```

Set permission:

```bash
chmod 400 ubuntu-ec2-key.pem
```

Connect:

```bash
ssh -i ubuntu-ec2-key.pem ubuntu@PUBLIC_IP
```

Type `yes` and press Enter.

---

## 4. INSTALL GUI & XRDP ON AWS VM

### Step 8: Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Step 9: Install Ubuntu Desktop

```bash
sudo apt install ubuntu-desktop -y
```

When asked, choose:

```
gdm3
```

---

### Step 10: Install XRDP

```bash
sudo apt install xrdp -y
sudo systemctl enable xrdp
sudo systemctl start xrdp
```

Add permission:

```bash
sudo adduser xrdp ssl-cert
```

---

### Step 11: Set Password

```bash
sudo passwd ubuntu
```

---

### Step 12: Reboot

```bash
sudo reboot
```

---

## 5. CONNECT TO AWS VM USING REMOTE DESKTOP

1. Open **Remote Desktop (mstsc)** on Windows
2. Enter **Public IP**
3. Username: `ubuntu`
4. Password: (set earlier)
5. Session: **Xorg**

---

# PART B — GCP UBUNTU VM SETUP

## 6. CREATE UBUNTU VM ON GCP

### Step 1: Login to GCP

1. Go to [https://console.cloud.google.com](https://console.cloud.google.com)
2. Create or select a project

---

### Step 2: Open Compute Engine

1. Navigation Menu → **Compute Engine**
2. Click **VM Instances**
3. Click **Create Instance**

---

### Step 3: Configure VM

**Name**:

```
ubuntu-gui-gcp
```

**Region / Zone**:

* Choose nearest (example: asia‑south1)

**Machine Type**:

* `e2-medium` (2 vCPU, 4 GB RAM)

---

### Step 4: Boot Disk

1. Click **Change**
2. OS: Ubuntu
3. Version: Ubuntu 22.04 LTS
4. Disk Size: 30 GB
5. Click **Select**

---

### Step 5: Create VM

Click **Create** and wait until VM is running.

---

## 7. CONNECT TO GCP VM USING SSH

1. Click **SSH** next to the VM
2. Browser terminal opens

---

## 8. INSTALL GUI & XRDP ON GCP VM

### Step 6: Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Step 7: Install Desktop

```bash
sudo apt install ubuntu-desktop -y
```

Choose `gdm3` when prompted.

---

### Step 8: Install XRDP

```bash
sudo apt install xrdp -y
sudo systemctl enable xrdp
sudo systemctl start xrdp
sudo adduser xrdp ssl-cert
```

Set password:

```bash
sudo passwd $USER
```

---

## 9. CONFIGURE GCP FIREWALL FOR RDP

1. Go to **VPC Network → Firewall**
2. Click **Create Firewall Rule**

**Settings**:

* Direction: Ingress
* Source IP ranges:

```
YOUR_PUBLIC_IP/32
```

* Protocols & Ports:

```
tcp:3389
```

---

## 10. CONNECT TO GCP VM USING REMOTE DESKTOP

1. Copy **External IP** of VM
2. Open **Remote Desktop (mstsc)**
3. Enter External IP
4. Username: your GCP username
5. Password: the one you set

---

## COMMON FIXES

### Black Screen after RDP Login

```bash
echo "gnome-session" > ~/.xsession
sudo systemctl restart xrdp
```

---

## COST & SECURITY BEST PRACTICES

* Stop VM when not in use
* Restrict RDP to your IP only
* Never expose SSH/RDP to `0.0.0.0/0` long term
* Delete unused VMs and disks

---

## DONE 🎉

You now have a **complete cloud VM setup guide** for both **AWS and GCP** with **GUI remote access**.
