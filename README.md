# LicenMerch - Licensed Merchandise E-Commerce Platform

**System Analysis & Design Specification (SADS)**

![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

*เอกสารฉบับนี้จัดทำขึ้นเพื่อใช้ประกอบโปรเจกต์ในรายวิชา DIGITAL PLATFORM FOR SOFTWARE DEVELOPMENT*

---

## สารบัญ (Table of Contents)

1. [ภาพรวมโครงการและวัตถุประสงค์ (Executive Summary)](#1-ภาพรวมโครงการและวัตถุประสงค์-executive-summary)
2. [ขอบเขตและเป้าหมายทางธุรกิจ (Project Scope & Business Goals)](#2-ขอบเขตและเป้าหมายทางธุรกิจ-project-scope--business-goals)
3. [สถาปัตยกรรมของระบบ (System Architecture Design)](#3-สถาปัตยกรรมของระบบ-system-architecture-design)
4. [ความต้องการเชิงฟังก์ชัน (Functional Requirements)](#4-ความต้องการเชิงฟังก์ชัน-functional-requirements)
5. [ความต้องการเชิงคุณลักษณะ (Non-Functional Requirements)](#5-ความต้องการเชิงคุณลักษณะ-non-functional-requirements)
6. [การออกแบบโครงสร้างข้อมูล (Database & Data Model)](#6-การออกแบบโครงสร้างข้อมูล-database--data-model)
7. [แนวทางการทำงานร่วมกัน (Team Collaboration & Version Control)](#7-แนวทางการทำงานร่วมกัน-team-collaboration--version-control)
8. [กระบวนการส่งมอบซอฟต์แวร์ (CI/CD & DevOps Pipeline)](#8-กระบวนการส่งมอบซอฟต์แวร์-cicd--devops-pipeline)
9. [แผนการดำเนินงาน (Project Timeline & Milestones)](#9-แผนการดำเนินงาน-project-timeline--milestones)
10. [การจัดการความเสี่ยง (Risk Management)](#10-การจัดการความเสี่ยง-risk-management)

---

## 1. ภาพรวมโครงการและวัตถุประสงค์ (Executive Summary)

**LicenMerch** เป็นแพลตฟอร์มพาณิชย์อิเล็กทรอนิกส์สำหรับสินค้าลิขสิทธิ์แท้ (Licensed Merchandise E-Commerce Platform) ที่รวบรวมสินค้าลิขสิทธิ์อย่างเป็นทางการจากค่ายดัง ได้แก่ ทีมแข่งขัน Formula 1 (เช่น Red Bull Racing, Scuderia Ferrari), ศิลปินและวงดนตรีระดับโลก (เช่น Taylor Swift, BLACKPINK), และสโมสรฟุตบอลชั้นนำ (เช่น Manchester United, Real Madrid)

แพลตฟอร์มนี้มุ่งเน้นการมอบประสบการณ์การซื้อขายที่รวดเร็ว ปลอดภัย และสร้างความมั่นใจในความเป็นสินค้าของแท้ 100% ให้แก่แฟนคลับ ผ่านระบบตรวจสอบรหัสโฮโลแกรม (Hologram Verification) พร้อมทั้งสนับสนุนการทำธุรกรรมส่วนแบ่งลิขสิทธิ์ (Royalty Management) สำหรับผู้ถือครองสิทธิ์ (IP Holders) อย่างโปร่งใส

**วัตถุประสงค์:**

- เพื่อพัฒนาระบบร้านค้าสินค้าลิขสิทธิ์ออนไลน์ที่ตอบโจทย์แฟนคลับและรองรับการสั่งซื้อจริง
- เพื่อเชื่อมโยงฐานข้อมูลการจัดการลิขสิทธิ์และส่วนแบ่งรายได้ (Royalty Tracking) สำหรับเจ้าของลิขสิทธิ์แต่ละกลุ่ม
- เพื่อสร้างระบบยืนยันความแท้ของสินค้า (Authenticity Verification System) เพื่อความมั่นใจของลูกค้า
- เพื่อศึกษาและประยุกต์ใช้เทคโนโลยีสมัยใหม่ในการพัฒนาซอฟต์แวร์ ได้แก่ Frontend (Next.js/React), Backend (Node.js/Express) และฐานข้อมูล PostgreSQL

## 2. ขอบเขตและเป้าหมายทางธุรกิจ (Project Scope & Business Goals)

### 2.1 เป้าหมาย (Business Goals)

1. เพิ่มความน่าเชื่อถือและยอดขายสินค้าลิขสิทธิ์แท้ผ่านระบบยืนยันความแท้ของสินค้า
2. อำนวยความสะดวกในการจัดหมวดหมู่สินค้าตามแบรนด์/ลิขสิทธิ์ (เช่น กรองตามค่ายศิลปิน ทีม F1 หรือทีมฟุตบอล)
3. มีระบบจัดการสัญญาลิขสิทธิ์ (License Agreement) และคำนวณส่วนแบ่งยอดขาย (Royalty Share) เพื่อความโปร่งใสแก่พันธมิตรผู้ถือสิทธิ์
4. รองรับการสั่งซื้อล่วงหน้า (Pre-order) สำหรับสินค้า Limited Edition หรือสินค้าเปิดตัวใหม่ของศิลปิน/ทีมกีฬา

### 2.2 ขอบเขตระบบ (System Boundaries)

- **ผู้ใช้งานทั่วไป/ลูกค้า (Customer):**
  - สมัครสมาชิก/เข้าสู่ระบบ
  - ค้นหาและกรองสินค้าตามแบรนด์/ผู้ถือลิขสิทธิ์ (F1, ศิลปิน, ฟุตบอล)
  - สั่งซื้อสินค้า, ทำรายการ Pre-order, และใช้โค้ดส่วนลด
  - ตรวจสอบความแท้ของสินค้าผ่านรหัสโฮโลแกรม (Holographic Serial Check)
  - รีวิวและให้คะแนนสินค้า
- **ผู้ดูแลระบบ (Admin):**
  - จัดการข้อมูลสินค้าลิขสิทธิ์และสต๊อกสินค้า
  - จัดการสัญญาและรายชื่อผู้ถือลิขสิทธิ์ (IP Holders) พร้อมระบุสัดส่วน Royalty Rate
  - อัปเดตสถานะการจัดส่งสินค้าและคูปองส่วนลด
  - ตรวจสอบรายงานยอดขายและยอดเงินนำจ่ายส่วนแบ่งลิขสิทธิ์ (Royalty Report)

## 3. สถาปัตยกรรมของระบบ (System Architecture Design)

ระบบใช้สถาปัตยกรรมแบบ **Client-Server Architecture** โดยแยกส่วน Frontend และ Backend เพื่อให้ง่ายต่อการดูแลและพัฒนาต่อยอด (Separation of Concerns) พร้อมเพิ่ม **Royalty & License API** เพื่อจัดการสัญญาและคำนวณยอดส่วนแบ่งลิขสิทธิ์โดยเฉพาะ

```mermaid
graph TD
    Client([Web Browser / Mobile View]) -->|HTTPS / REST API| Gateway[API Gateway / Routing]

    subgraph Frontend [Frontend Layer - Next.js / React]
        UI[User Interface Components]
        State[State Management - Redux/Context]
    end
    Client -.-> Frontend

    subgraph Backend [Backend Services - Node.js + Express]
        Gateway --> Auth[Auth Controller<br/>JWT Security]
        Gateway --> Product[Product & Review API]
        Gateway --> Order[Order & Cart API]
        Gateway --> Promo[Coupon API]
        Gateway --> Royalty[Royalty & License API<br/>Verification System]
    end

    subgraph Database [Database Layer - Local]
        DB[(Relational Database<br/>PostgreSQL/MySQL)]
    end

    Auth --> DB
    Product --> DB
    Order --> DB
    Promo --> DB
    Royalty --> DB
```

## 4. ความต้องการเชิงฟังก์ชัน (Functional Requirements)

ความต้องการเชิงฟังก์ชันที่ระบบสามารถทำได้ แบ่งออกเป็น 2 ส่วนหลักๆ ดังนี้:

### 4.1 ระบบหน้าเว็บสำหรับลูกค้า (Customer Frontend)

| รหัส | ฟังก์ชัน | รายละเอียด | ความสำคัญ |
| :--- | :--- | :--- | :--- |
| **C-01** | การจัดการบัญชี | สมัครสมาชิก, เข้าสู่ระบบ, ออกจากระบบ, แก้ไขข้อมูลส่วนตัว | High |
| **C-02** | ค้นหาและกรองสินค้า | ค้นหาชื่อสินค้า, กรองตามประเภทลิขสิทธิ์ (ทีม F1, ศิลปิน, ทีมฟุตบอล) | High |
| **C-03** | ระบบตะกร้าสินค้า | เพิ่มสินค้า, ปรับปรุงจำนวน, ลบสินค้า, คำนวณราคารวม | High |
| **C-04** | ระบบสั่งซื้อและ Pre-order | ชำระเงินสำหรับสินค้าปกติและสั่งซื้อล่วงหน้า (Pre-order) สำหรับสินค้ารุ่นลิมิเต็ด | High |
| **C-05** | การตรวจสอบสินค้าแท้ | ตรวจสอบรหัสโฮโลแกรม (Hologram Verification) เพื่อเช็คประวัติการออกรหัสลิขสิทธิ์ของสินค้านั้นๆ | High |
| **C-06** | ระบบหลังการขาย | ติดตามสถานะคำสั่งซื้อ, ดูประวัติการซื้อ, และเขียนรีวิวให้คะแนนสินค้า (Review & Rating) | Medium |

### 4.2 ระบบหลังบ้าน (Admin Dashboard)

| รหัส | ฟังก์ชัน | รายละเอียด | ความสำคัญ |
| :--- | :--- | :--- | :--- |
| **A-01** | การจัดการสินค้าและสต๊อก | เพิ่ม/แก้ไข/ลบสินค้า โดยต้องระบุค่ายลิขสิทธิ์ที่เชื่อมโยง (License ID) และจำนวนสต๊อก | High |
| **A-02** | การจัดการสัญญาลิขสิทธิ์ | จัดการแบรนด์/ผู้ถือลิขสิทธิ์ (F1 Team, Artist, Club) และกำหนดค่า Royalty Percentage | High |
| **A-03** | การจัดการคำสั่งซื้อ | ดูรายการสั่งซื้อทั้งหมด, เจนรหัสโฮโลแกรมประจำสินค้า และอัปเดตสถานะการส่งสินค้า | High |
| **A-04** | ระบบรายงานส่วนแบ่งลิขสิทธิ์ | แสดงรายงานยอดส่วนแบ่งที่ต้องจ่ายให้แก่คู่ค้าผู้ถือสิทธิ์ (Royalty Report) ตามรายปี/เดือน | High |
| **A-05** | การจัดการโปรโมชั่น | สร้างโค้ดส่วนลด (Coupon Code) และกำหนดวันหมดอายุ | Medium |

## 5. ความต้องการเชิงคุณลักษณะ (Non-Functional Requirements)

- **Performance:** หน้าเว็บและระบบกรองสินค้าตามแบรนด์ต้องโหลดได้อย่างรวดเร็ว API รองรับการค้นหารหัสโฮโลแกรมแบบ Real-time
- **Security:** 
  - การจัดเก็บรหัสผ่านผู้ใช้ผ่านการเข้ารหัสแบบแฮช (Hashing)
  - ป้องกันการเข้าถึง API แอดมินด้วย JWT Role-based Authorization (Customer/Admin)
  - ความปลอดภัยและการสร้างอัลกอริทึมเข้ารหัสรหัสโฮโลแกรมไม่ให้ถูกเดาสุ่มได้ง่าย
- **Usability:** หน้าเว็บออกแบบสไตล์ Premium Luxury เหมาะกับสินค้าของสะสม แฟนคลับ และรองรับ Responsive UI 100%
- **Availability:** รองรับการเข้าชมพร้อมกันจำนวนมากในช่วงเปิตตัวสินค้า Pre-order ของศิลปินหรือสินค้าแชมป์ F1

## 6. การออกแบบโครงสร้างข้อมูล (Database & Data Model)

เพื่อให้เข้าใจความสัมพันธ์ของข้อมูลที่เกี่ยวเนื่องกับสัญญาลิขสิทธิ์และการจ่ายค่าส่วนแบ่ง จึงได้ออกแบบ Entity Relationship (ERD) ดังนี้:

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ REVIEWS : writes
    LICENSES ||--o{ PRODUCTS : owns
    PRODUCTS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ REVIEWS : receives
    ORDERS ||--|{ ORDER_ITEMS : includes
    COUPONS |o--o{ ORDERS : applies_to
    ORDER_ITEMS ||--o{ ROYALTY_TRANSACTIONS : generates

    USERS {
        int id PK
        string name
        string email
        string password_hash
        string role "Customer/Admin"
    }
    LICENSES {
        int id PK
        string partner_name "e.g. Scuderia Ferrari, Taylor Swift, Liverpool FC"
        string category "F1 Team / Artist / Football"
        decimal royalty_rate "e.g. 0.15"
        datetime contract_expiry
    }
    PRODUCTS {
        int id PK
        int license_id FK
        string name
        text description
        decimal price
        int stock
        string authenticity_prefix "e.g. FERR-XXXX"
    }
    ORDERS {
        int id PK
        int user_id FK
        decimal total_amount
        string status "Pending/Shipped/Delivered"
        datetime created_at
        int coupon_id FK
    }
    ORDER_ITEMS {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
        decimal price
        string serial_number "Unique Holographic ID"
    }
    ROYALTY_TRANSACTIONS {
        int id PK
        int order_item_id FK
        int license_id FK
        decimal computed_royalty
        datetime transaction_date
    }
    REVIEWS {
        int id PK
        int product_id FK
        int user_id FK
        int rating "1-5"
        text comment
    }
    COUPONS {
        int id PK
        string code
        decimal discount
        datetime expiry_date
    }
```

## 7. แนวทางการทำงานร่วมกัน (Team Collaboration & Version Control)

ทีมใช้ **Git / GitHub** ในการจัดการ Source Code โดยประยุกต์ใช้หลักการ **Git Flow** เพื่อลดความขัดแย้งของโค้ด:

1. **Branching Strategy:**
   - `main`: เก็บซอร์สโค้ดที่เสถียรที่สุด พร้อมสำหรับการรันนำเสนอ
   - `develop`: กิ่งหลักสำหรับการรวมงานใหม่ๆ ที่กำลังพัฒนา
   - `feature/*`: สำหรับพัฒนาแต่ละฟีเจอร์แยกกัน เช่น `feature/licensing`, `feature/hologram-check`
2. **Commit Convention:**
   - ใช้รูปแบบชัดเจน เช่น `feat: add hologram verification`, `fix: resolve royalty payout calculation`
3. **Pull Requests (PR):**
   - การนำโค้ดจาก `feature` เข้าสู่ `develop` ต้องทำผ่าน Pull Request 

## 8. กระบวนการส่งมอบซอฟต์แวร์ (CI/CD & DevOps Pipeline)

นำเทคโนโลยี **GitHub Actions** มาใช้ในการสร้าง Pipeline พื้นฐาน:

```mermaid
graph LR
    A[Push / Pull Request] --> B[GitHub Actions]
    B --> C{Run CI}
    C -->|Linter Check| D[Check Code Style]
    D -->|Unit Tests| E[Run Basic Tests]
    E -->|Pass| F[Ready to Merge / Deploy]
    E -->|Fail| G[Alert Developer]
```

- **Continuous Integration (CI):** ทุกครั้งที่มีการอัปเดตโค้ด ระบบจะตรวจเช็ค Syntax และรูปแบบโค้ด (Linter) 
- **Database & Environment:** ใช้ Local Database (`.env` configuration) เพื่อความสะดวกรวดเร็วในการพัฒนาระดับการศึกษา

## 9. แผนการดำเนินงาน (Project Timeline & Milestones)

| Milestone | รายละเอียด |
| :--- | :--- |
| **Phase 1: Design** | ออกแบบ UI Premium, Database ERD (ตาราง Licenses และ Royalty) และ Flow การสุ่มรหัสโฮโลแกรม |
| **Phase 2: Core Dev** | พัฒนาระบบ Auth, การกรองสินค้าค่ายลิขสิทธิ์ และโมดูล License Management |
| **Phase 3: Shopping** | ระบบจัดซื้อ/Pre-order สินค้าศิลปิน/กีฬา, ชำระเงิน และการคำนวณราคารวม |
| **Phase 4: Verification** | ระบบสุ่มรหัสโฮโลแกรมตอนสั่งซื้อ และสร้างหน้าเว็บสำหรับตรวจสอบหมายเลขซีเรียลของแท้ |
| **Phase 5: Royalties** | ระบบหลังบ้านสำหรับคู่ค้า (Royalty Dashboard) คำนวณสรุปยอดรายได้นำจ่ายตามแบรนด์ |
| **Phase 6: Delivery** | ทำการเชื่อมต่อระบบทั้งหมด ทดสอบร่วมกัน และเตรียมทำ Demo รันระบบผ่านเครื่อง Local |

## 10. การจัดการความเสี่ยง (Risk Management)

| ความเสี่ยง (Risks) | ผลกระทบ | แผนการจัดการรองรับ (Mitigation Plan) |
| :--- | :---: | :--- |
| **ปัญหาลิขสิทธิ์รั่วไหล / รหัสของแท้ถูกลอกเลียนแบบ** | สูง | ใช้ระบบเข้ารหัสหมายเลขโฮโลแกรมด้วยอัลกอริทึมที่ปลอดภัยและบันทึกประวัติการเคลมรหัสอย่างเขวดงวด |
| **การคำนวณส่วนแบ่ง (Royalty) คลาดเคลื่อน** | สูง | จัดทำสคริปต์ Unit Test ทดสอบการปัดทศนิยมและความถูกต้องในระบบสั่งซื้อทุกช่องทาง |
| **การสั่งซื้อล่วงหน้าพร้อมกันถล่มทลาย (Pre-order traffic)** | ปานกลาง-สูง | พัฒนาระบบคิวคำสั่งซื้อ (Order Queueing) เพื่อลดภาระการเขียนข้อมูลลง PostgreSQL พร้อมกัน |

---

## 11. รายชื่อสมาชิกกลุ่ม
| รหัสนักศึกษา | ชื่อ-นามสกุล | หน้าที่ |
| :--- | :---: | :--- |
| 67160165 | นายธนกร หีบเงิน | - |
| 67160449 | นายณฐมน โชติกุล | - |
| 67167855 | นายกฤตณัฐ อิ้วสมจิตร | - |
| 67167855 | นางสาว กนกร ทะทอง

---

*&copy; 2026 LicenMerch Development Team. Document version 1.0 (Draft)*
