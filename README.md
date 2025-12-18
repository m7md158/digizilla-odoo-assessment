# Digizilla Odoo Module – Python Developer Assessment

This repository contains the solution for the **Python Developer Assessment Task** provided by Digizilla.

The task was implemented using **Odoo 17 Community Edition** and follows Odoo best practices for custom module development.

---

##  Overview

The objective of this task was to create a custom Odoo module named **Digizilla** that demonstrates backend development skills, data modeling, UI customization, logging, and reporting.

---

##  Implemented Features

### 🔹 Custom Model
- Model name: `digizilla.digizilla`
- Fields:
  - Name (required)
  - Gender
  - Country
  - Joining Date
  - Tags
  - Customers (Many2many with Odoo customers)
  - Company (required, Many2one with Odoo companies)
  - Notes (Text field in a separate tab)
  - Comments (Char field in a separate tab)

---
![Demo](running-images/1.png)

![Demo2](running-images/2.png)



### 🔹 Views
- **List View**
- **Kanban View**
- **Form View**
  - Organized using tabs:
    - Notes
    - Comments


![Views](running-images/3.png)


---

### 🔹 Change Tracking (Messages & Logs)
- Integrated Odoo **Chatter** using `mail.thread`
- All main fields are tracked
- Any change to tracked fields is logged automatically in the form view

---

### 🔹 UI Customization
- The **Create button is hidden in the Form View** using JavaScript (Odoo Web Assets)
- Create action remains available in List and Kanban views

---

### 🔹 PDF Report
- Custom **QWeb PDF report**
- Displays all model fields:
  - Name, Gender, Country, Joining Date
  - Tags, Customers, Company
  - Notes, Comments
- The report **excludes chatter/messages**, as required

![Report](running-images/4.png)

---

##  Technical Stack
- Python 3
- Odoo 17 Community
- PostgreSQL
- JavaScript (Odoo Web Client)
- QWeb Reports

---

##  How to Run the Module

1. Clone the repository:
```bash
git clone https://github.com/m7md158/digizilla-odoo-assessment.git
