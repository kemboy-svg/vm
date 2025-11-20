# 🧰 Virtualization and Home Lab Setup (KVM on Ubuntu)

## Objective
Set up an isolated virtualization environment to test new server configurations safely.

## Host Machine
- Ubuntu 22.04 LTS
- Apache, PHP, phpMyAdmin installed
- Virtualization: KVM + Virt-Manager

## Virtual Machines
| VM | Role | IP | Network |
|----|------|----|----------|
| webserver | Apache host | 192.168.50.10 | corpnet |
| dbserver | MySQL host | 192.168.50.20 | corpnet |
| client | Testing machine | 192.168.50.30 | corpnet |

## 🧪 Steps

### **1. Verified hardware virtualization**
Confirmed that the host supports VT-x / AMD-V virtualization.
![Hardware Virtualization Check](screenshots/cpucheck.png)

---

### **2. Installed KVM and libvirt**
Set up KVM, Libvirt, and Virt-Manager for virtualization management.
![KVM Installation](screenshots/kvm-install.png)

---

### **3. Created internal network (`corpnet`)**
Configured an isolated virtual network for communication between the VMs.
![corpnet Network](screenshots/network.png)

---

### **4. Created 3 virtual machines**
Deployed the following VMs inside the `corpnet` network:
- webserver  
- dbserver  
- client  
![VM Dashboard](screenshots/virt-manager.png)

---

### **5. Configured static IPs**
Assigned each VM a permanent IP within the 192.168.50.0/24 subnet.
![Static IP Config](screenshots/netplan.png)

---

### **6. Installed Apache & MySQL**
Installed Apache on the webserver and MySQL on the database server.
![Apache Test](screenshots/apache.png)
![MySQL ](screenshots/mysqlInstalled_MySQL.png)


---

### **7. Tested internal connectivity**
Verified communication between all VMs using ping and service checks.
![Ping Test](screenshots/ping_test.png)


## Screenshots
![Virt-Manager Dashboard](screenshots/virt-manager.png)
![Network Config](screenshots/network.png)
![Ping Test](screenshots/ping.png)
![Apache Test](screenshots/apache.png)

## Conclusion
This lab provides a safe environment for testing networked services before production.
