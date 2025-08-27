# 🧪 ITLG Lab Management System

Sistem manajemen laboratorium ITLG untuk mempermudah pengelolaan **jadwal**, **logbook**, **inventaris**, dan **monitoring ruangan**.  
Proyek ini dikembangkan untuk menggantikan sistem manual (spreadsheet) yang sering menimbulkan masalah, seperti:
- Rebutan jadwal di awal semester
- Sisa SKS gantung yang membuat jadwal tidak efisien
- Tidak adanya sistem monitoring penggunaan lab
- Inventaris barang yang belum terdigitalisasi

---

## 👥 Tim Pengembang

| Role | Nama | Tanggung Jawab |
|------|------|----------------|
| 🎯 **Project Manager (Hustler)** | Aini | Koordinasi tim & komunikasi dengan stakeholder, requirement gathering, monitoring timeline & kualitas project |
| 🎨 **UI/UX Designer (Hipster)** | Khara & Sarah | Mendesain antarmuka aplikasi (Figma), membuat user flow (jadwal, logbook, inventory, monitoring), menentukan design system |
| 💻 **Frontend Developer (Hacker)** | Indah | Implementasi UI di React/Next.js, integrasi API & state management |
| ⚙️ **Backend Developer (Hacker)** | Imanuel & Nabilah | Pembuatan REST API (jadwal, logbook, inventory, role management), autentikasi & otorisasi, Mendesain ERD & relasi tabel, optimasi query, integrasi backend |

**Backend Developer**  
- Pembuatan REST API (jadwal, logbook, inventory, role management)  
- Autentikasi & otorisasi  

**Database Engineer**  
- Mendesain ERD & relasi tabel  
- Optimasi query & integrasi backend  

---

## 🚀 Tech Stack

### Frontend
- **Framework**: React.js / Next.js  
- **Styling**: Tailwind CSS  
- **State Management**: React Query / Redux  
- **Routing**: Next Router  

### Backend
- **Framework**: Node.js (Express.js / NestJS)  
- **Authentication**: JWT  
- **API**: REST API (bisa dikembangkan ke GraphQL)  

### Database
- **RDBMS**: PostgreSQL / MySQL  
- **ORM**: Prisma / Sequelize  

### Development Tools
- **Design**: Figma  
- **Version Control**: GitHub  
- **Task Management**: Trello / Jira  
- **API Testing**: Postman  
- **Code Quality**: ESLint, Prettier  

---

## 📋 Fitur Utama

### 🗓️ Penjadwalan Kelas
- Rebutan jadwal awal semester  
- Validasi agar tidak ada sisa SKS gantung  
- Approval BPH sebelum jadwal fix  

### 📘 Logbook Aslab
- Catatan penggunaan ruangan  
- Monitoring via QR Code tiap kelas  
- Bisa dilihat semua aslab & sekretaris ITLG  

### 📦 Inventaris Barang
- Pencatatan stok barang masuk/keluar  
- Monitoring kondisi & lokasi barang  

### 🛰️ Live Monitoring
- Denah laboratorium dengan status kelas real-time  

### 📝 Perizinan
- Ganti / cancel kelas harus diajukan & disetujui BPH  

### 👥 Role Management
- **Aslab**: mengambil jadwal, input logbook  
- **BPH**: membuka rebutan jadwal, approve pengajuan kelas  
- **Sekretaris ITLG**: monitoring penggunaan lab  

---

## 🏗️ Struktur Project

