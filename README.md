# AWS VM Migration Project

## Overview
This project demonstrates the migration of an **On-Premises / Laptop Virtual Machine (VM)** to **AWS Cloud** using an **OVA file**, **Amazon S3 Bucket**, and **Amazon Machine Image (AMI)**.

The application hosted inside the VM contains an HTML-based web application with a 20GB storage volume.

---

## Architecture Diagram

On-Premises / Laptop VM  
⬇ Export as `.ova` file  
⬇ Upload to Amazon S3 Bucket  
⬇ Import as AMI  
⬇ Launch EC2 Instance on AWS  
⬇ Application Running on AWS VM

---

## Technologies Used

- **Virtual Machine (VM)**
- **OVA Export**
- **Amazon S3**
- **Amazon EC2**
- **Amazon AMI**
- **HTML Application**

---

## Migration Steps

### 1. Prepare On-Premises VM
- Local VM contains the HTML application.
- Attached storage volume: **20GB**

### 2. Export VM
- Export the VM as an **OVA file**.

### 3. Upload to AWS S3
- Create an **S3 Bucket**
- Upload the exported `.ova` file.

### 4. Import as AMI
- Use AWS VM Import/Export service.
- Convert uploaded OVA into an **AMI**.

### 5. Launch EC2 Instance
- Launch a new EC2 instance using the imported AMI.
- Attach 20GB storage.

### 6. Verify Application
- Access the EC2 public IP.
- Verify the HTML application is working successfully.

---

## AWS Services Used

| Service | Purpose |
|--------|---------|
| Amazon S3 | Store OVA file |
| Amazon AMI | Create machine image |
| Amazon EC2 | Run migrated VM |

---

## Benefits of Migration

- Easy cloud deployment  
- Scalability  
- Better availability  
- Backup & recovery  
- Reduced local hardware dependency  

---
<img width="1920" height="856" alt="Screenshot 2026-05-01 140451" src="https://github.com/user-attachments/assets/7e9f9878-b185-4a9a-a934-1a0df4d3b352" />
<img width="1920" height="859" alt="Screenshot 2026-05-01 140702" src="https://github.com/user-attachments/assets/8170625d-f14e-4b82-be6d-2fa09cb903fe" />
<img width="1920" height="1020" alt="Screenshot 2026-05-01 140747" src="https://github.com/user-attachments/assets/0d883897-d2a4-42a9-abdd-12e3046a0b5b" />
<img width="1920" height="1020" alt="Screenshot 2026-05-01 140337" src="https://github.com/user-attachments/assets/e780865c-bf22-45c7-906f-5b01b61ab490" />
<img width="1920" height="856" alt="Screenshot 2026-05-01 140600" src="https://github.com/user-attachments/assets/3ecddf0c-b9a2-4432-8b69-8cfd0ab02269" />




 
