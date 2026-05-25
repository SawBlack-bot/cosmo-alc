# 📦 Cloud Stock Management System

A real-time, mobile-responsive web application designed for tracking alcohol inventory production, mixing formulas, and stock adjustments. This system connects directly to a secure Supabase cloud backend to keep multi-user data synced across all devices simultaneously without requiring a traditional login wall.

---

## 🚀 Live Access Link

To access the live production system directly from your mobile device or PC browser, open the URL below:

👉 **[https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPO-NAME/adjust.html](https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPO-NAME/adjust.html)**
*(⚠️ Note: Replace `YOUR-GITHUB-USERNAME` and `YOUR-REPO-NAME` with your actual GitHub account details.)*

---

## 🛠️ Key Features

- **No Login Required:** Tailored for rapid workplace access. Staff can open the link and instantly log inventory changes.
- **Real-Time Cloud Sync:** Uses Supabase infrastructure to keep global stock quantities up-to-date across all open browser screens instantly.
- **Smart Material Deduction:** - Submitting **Mixing (ผสมแอลกอฮอล์)** transactions automatically calculates and deducts bulk Alcohol 95%, M100, and M200 inputs based on set formulas.
  - Submitting **Production (ผลิตแอลกอฮอล์)** automatically deducts matching empty packaging items (1L, 5L, 16L gallons, or 75cc bottles) and respective formula tank liquids.
- **Dynamic Matrix Reporting:** Offers real-time views filtered by day or month, alongside a one-click **"Save Report"** option to export data into `.csv` (Excel-ready) formats.

---

## 📋 Production & Mixing Formulas Implemented

### 1. Mixing Workflow (ผสมแอลกอฮอล์ - ถังใหญ่)
* **F1 Formula (200 Liters):** Consumes 1 Bulk 95% Tank + 3.4L M100 + 6.8L M200.
* **F3 Formula (200 Liters):** Consumes 1 Bulk 95% Tank + 3.4L M100 + 13.6L M200.

### 2. Packaging Deductions (ผลิตสำเร็จรูป)
When ready retail units are entered, the system deducts individual empty containers automatically:
* **1 Liter Production:** Deducts **แกลลอนถังเปล่า 1ลิตร**
* **5 Liters Production:** Deducts **แกลลอนถังเปล่า 5ลิตร**
* **16/16.8 Liters Production:** Deducts **แกลลอนถังเปล่า 16ลิตร**
* **75 cc Production:** Deducts **ขวดแก้ว 75 cc**

---

## 📱 How Staff Members Use the System

1. Open the deployment URL on your smartphone browser (e.g., Safari, Samsung Internet, or Chrome).
2. Choose an action block from the main menu dashboard:
   - **สินค้าขาเข้า / สั่งซื้อสินค้า (Incoming):** For adding newly arrived inventory materials to the warehouse.
   - **ผสมแอลกอฮอล์ (Mixing):** For documenting new 200L bulk compound mix batches.
   - **ผลิตแอลกอฮอล์ (Producing):** For registering final packaged retail products ready for sale.
   - **เบิก STOCK (Outgoing):** For removing finished goods or inventory items from the warehouse system.
3. Enter the quantities into the input fields next to the products.
4. Press **SUBMIT** to upload changes directly to the cloud backend database. A confirmation pop-up window will outline your changes upon successful synchronization.

---

## 💾 Local File Architecture

* **`adjust.html`** — The primary frontend interface file containing the Tailwind CSS styling rules, system layout layouts, and Supabase integration logic.
* **`README.md`** — Documenting instructions and system structural data (this file).
