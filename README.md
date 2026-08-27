# Medical-Diagnosis-Center-by-Service-Portal-ServiceNow-
# 🏥 Diagnostic Test Center Portal

A **ServiceNow-based Diagnostic Test Center Portal** designed to digitize and simplify the management of diagnostic tests, patient appointments, payments, cancellations, refunds, and medical reports.

The application is developed as a **ServiceNow Scoped Application**, combining Service Portal, custom widgets, Flow Designer, Business Rules, Client Scripts, and GlideRecord to create an integrated diagnostic center management solution.

---

## 📌 Project Overview

The Diagnostic Test Center Portal provides a centralized platform for managing the diagnostic testing workflow.

Users can browse available diagnostic tests, book appointments, view appointment details and status, manage payment information, and access generated diagnostic reports.

The system also automates important backend processes such as **test price calculation, appointment validation, cancellation and refund handling, notifications, and report generation**.

---

## ✨ Key Features

* 🔬 Diagnostic test catalog
* 📅 Online appointment booking
* 🕐 Appointment tracking and status management
* 💰 Automatic test price and cost calculation
* 💳 Payment transaction management
* ❌ Appointment cancellation
* 💸 Automated refund handling
* 📄 Automatic diagnostic report generation
* 🔢 Automatic report number generation
* 📋 Test-specific report findings
* 📧 Automated notifications
* 🖥️ Patient-friendly Service Portal interface

---

## 🏗️ Application Architecture

```text
                    Diagnostic Test Center Portal
                              │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
       Service Portal    Business Logic      Data Layer
            │                 │                 │
      Custom Pages       Flow Designer      Custom Tables
      Custom Widgets     Business Rules     Reference Fields
      HTML/CSS            Client Scripts     GlideRecord
      AngularJS           Script Includes
            │                 │                 │
            └─────────────────┼─────────────────┘
                              │
                    Notifications & Reports
```

---

## 🖥️ Service Portal

The application uses **Service Portal** to provide a user-friendly interface for diagnostic center operations.

Custom pages and widgets are used for:

* Viewing diagnostic tests
* Selecting tests
* Booking appointments
* Viewing appointment information
* Tracking appointment status
* Viewing payment information
* Accessing diagnostic reports

### Custom Widget Technologies

* HTML
* CSS
* AngularJS
* JavaScript
* ServiceNow Server Scripts
* ServiceNow Client Scripts

Client-side functionality is used for dynamic form behavior, validation, and automatic field updates.

---

## 🗄️ Data Layer

The application uses custom ServiceNow tables to organize its core data.

### Main Tables

* **Patient**
* **Diagnostic Test**
* **Appointment**
* **Report**
* **Payment Transaction**

### Table Relationships

```text
Patient
   │
   └── 1 : Many ──→ Appointment
                       │
                       ├── Many : 1 ──→ Diagnostic Test
                       │
                       └── 1 : 1 ─────→ Report

Appointment
   │
   └── Payment Transaction
```

Reference fields connect related records and maintain relationships between patients, appointments, tests, reports, and payments.

**GlideRecord** is used for server-side data retrieval, insertion, updates, and validation.

---

## ⚙️ Business Logic & Automation

The application uses **Flow Designer and Business Rules** to automate different stages of the diagnostic workflow.

### Appointment Processing

The system handles:

```text
Test Selection
      ↓
Appointment Booking
      ↓
Payment Processing
      ↓
Appointment Tracking
      ↓
Test Completion
      ↓
Report Generation
```

Business Rules and Client Scripts are used for:

* Appointment validation
* Test price calculation
* Record updates
* Status-based processing
* Payment-related updates
* Cancellation and refund processing
* Automatic report generation

---

## ❌ Cancellation & Refund Handling

The system includes Business Rule-based automation for appointment cancellation and refund handling.

When an appointment is cancelled, the system processes the corresponding payment information and updates the payment transaction according to the cancellation workflow.

This keeps the **appointment and payment records synchronized** and reduces manual processing.

### Workflow

```text
Appointment
     ↓
Cancellation
     ↓
Business Rule
     ↓
Check Payment
     ↓
Refund Processing
     ↓
Update Payment Transaction
     ↓
Refund Status
```

---

## 📄 Automatic Report Generation

A major feature of the application is the **automatic generation of diagnostic reports**.

When an appointment reaches the **Completed** status, a Business Rule processes the appointment and creates a corresponding report record.

### Report Generation Workflow

```text
Appointment Status
       ↓
    Completed
       ↓
 Business Rule
       ↓
Check Existing Report
       ↓
Get Diagnostic Test
       ↓
Generate Findings
       ↓
Generate Report Number
       ↓
Create Report Record
       ↓
Report Ready
```

The report generation logic retrieves the selected diagnostic test and generates findings based on the test type.

Supported report categories include:

* 🩸 Blood tests
* 🧪 Urine tests
* 🩻 X-ray / imaging tests
* 🦠 COVID / PCR tests
* 🦋 Thyroid tests
* 📋 Generic diagnostic tests

The generated report contains information such as:

* Report number
* Appointment
* Patient
* Report date
* Test details
* Findings
* Report status

---

## 🔢 Report Number Generation

The system automatically generates a unique report number when the report record is created.

For example:

```text
RPT-2026-00025
```

The report number is generated from the current year and the associated appointment number.

This provides an identifiable reference for each diagnostic report.

---

## 💳 Payment Management

A dedicated **Payment Transaction** table is used to maintain payment information associated with appointments.

The payment functionality supports:

* Payment record creation
* Payment status tracking
* Appointment-payment relationship
* Cancellation-related refund processing

---

## 📧 Notifications

Automated notifications are used to communicate important updates throughout the diagnostic workflow.

Notifications include:

* Appointment confirmation
* Payment-related updates
* Appointment status updates
* Report availability notifications
* Cancellation-related notifications

Dynamic information can be included in notifications, such as:

* Patient name
* Test name
* Appointment details
* Payment information
* Report information

---

## 🔍 Monitoring & Troubleshooting

ServiceNow's built-in debugging and monitoring features are used to test and troubleshoot the application.

The project uses:

* **Flow Execution Details**
* **System Logs**
* `gs.info()` debugging
* GlideRecord analysis
* Service Portal Preview

These tools help verify workflow execution, Business Rule behavior, and data processing.

---

## 📈 Scalability & Maintainability

The application follows a modular development approach using:

* Custom Service Portal widgets
* Business Rules
* Client Scripts
* Script Includes where required
* Flow Designer workflows
* Structured table relationships

The application is developed as a **Scoped Application**, making the solution easier to maintain and extend.

---

## 🔮 Future Enhancements

The application can be extended with additional capabilities such as:

* 💳 External payment gateway integration
* 📱 SMS notifications
* 👨‍⚕️ Doctor/technician portal
* 📊 Advanced analytics and dashboards
* 🔗 Integration with external healthcare systems
* 📄 Enhanced report download and printing
* 🏥 Integration with laboratory information systems

---

## 🛠️ Technology Stack

| Technology         | Purpose                          |
| ------------------ | -------------------------------- |
| **ServiceNow**     | Application development platform |
| **Service Portal** | User-facing portal               |
| **Flow Designer**  | Workflow automation              |
| **HTML**           | Widget structure                 |
| **CSS**            | Interface styling                |
| **AngularJS**      | Service Portal functionality     |
| **JavaScript**     | Client and server-side scripting |
| **GlideRecord**    | Database operations              |
| **Business Rules** | Automated business logic         |
| **Client Scripts** | Dynamic form behavior            |
| **Custom Tables**  | Data management                  |

---

## 🎯 Project Objective

The objective of the **Diagnostic Test Center Portal** is to provide a centralized and automated solution for managing diagnostic center operations.

By combining ServiceNow's low-code capabilities with custom scripting and workflow automation, the system simplifies:

**Test Management → Appointment Booking → Payment → Cancellation/Refund → Test Completion → Report Generation**

while providing users with a simple and accessible Service Portal experience.

---

## 👩‍💻 Project Information

**Project:** Diagnostic Test Center Portal
**Platform:** ServiceNow
**Development Approach:** Scoped Application Development
**Focus:** Diagnostic Test & Appointment Management
