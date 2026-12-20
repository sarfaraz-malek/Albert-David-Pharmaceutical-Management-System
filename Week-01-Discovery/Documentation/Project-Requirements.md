# Albert David – Pharmaceutical Information and Management System

**Document:** Project Requirements Specification  
**Version:** 1.0 – Initial Draft  
**Project:** Albert David  
**Technology:** Python with Django  
**Prepared for:** BrainyBeam Internship

---

## 1. Project Overview

Albert David – Pharmaceutical Information and Management System is a web-based application developed using Python and Django.

The primary purpose of this system is to provide a centralized platform for pharmaceutical product information, healthcare services, company activities, and communication between customers, distributors, and administrators.

The system will allow customers to explore pharmaceutical products, view product details, and submit enquiries. Distributors will be able to access relevant product and business information.

The administrator will manage pharmaceutical product information, customer details, distributor records, and website content through the management system.

The application will use Django as its backend framework, Django REST Framework for RESTful API development, and SQLite as the development and testing database.

## 2. Project Objectives

The main objectives of the project are:

1. Develop a centralized pharmaceutical information platform.
2. Provide customers with access to pharmaceutical product information.
3. Allow customers to submit product-related enquiries.
4. Provide distributors with relevant product and business information.
5. Enable administrators to manage product information.
6. Maintain customer and distributor records.
7. Provide website content management functionality.
8. Develop a responsive and user-friendly website.
9. Organize pharmaceutical information and communication through a single platform.

## 3. Project Scope

### 3.1 In-Scope

The project description identifies the following areas:

- Pharmaceutical product information.
- Product detail presentation.
- Healthcare services information.
- Company activities and information.
- Customer enquiries.
- Distributor information access.
- Customer record management.
- Distributor record management.
- Product management.
- Website content management.

### 3.2 Out-of-Scope / Not Yet Specified

The following features have not been confirmed in the available project description:

- Online payments and transactions.
- Medicine ordering and delivery.
- Inventory and stock management.
- Prescription uploads.
- Customer registration and authentication.
- Distributor registration and authentication.
- Third-party integrations.

These features will not be treated as confirmed project requirements without further clarification.

## 4. User Roles

The project description identifies three primary user groups.

### 4.1 Customer

Responsibilities and available functionality:

- Explore pharmaceutical products.
- View product details.
- Explore healthcare services.
- View company information and activities.
- Submit enquiries.

### 4.2 Distributor

Responsibilities and available functionality:

- Access relevant pharmaceutical product information.
- Access relevant business information.

The exact distributor access method and permissions are pending clarification.

### 4.3 Administrator

Responsibilities and available functionality:

- Manage pharmaceutical product information.
- Manage customer details.
- Manage distributor records.
- Manage website content.

The exact administrator authentication method and dashboard functionality are pending clarification.

## 5. Functional Requirements

### FR-01: Product Information

The system should provide pharmaceutical product information to website visitors.

### FR-02: Product Details

The system should allow customers to explore individual pharmaceutical product details.

### FR-03: Healthcare Services

The system should provide information about available healthcare services.

### FR-04: Company Information

The system should display information about company activities.

### FR-05: Customer Enquiry

The system should allow customers to submit enquiries.

### FR-06: Distributor Information Access

The system should provide distributors access to relevant product and business information.

### FR-07: Product Management

The administrator should be able to manage pharmaceutical product information.

### FR-08: Customer Management

The administrator should be able to manage customer details.

### FR-09: Distributor Management

The administrator should be able to manage distributor records.

### FR-10: Website Content Management

The administrator should be able to manage website content.

## 6. Non-Functional Requirements

The following are proposed quality requirements for the application.

### 6.1 Usability

The website should have a simple, understandable, and user-friendly interface.

### 6.2 Responsiveness

The website should adapt to different screen sizes, including desktop, tablet, and mobile devices.

### 6.3 Performance

The application should provide reasonable loading and response times.

### 6.4 Security

The application should protect administrative functionality and sensitive information through appropriate access controls.

### 6.5 Maintainability

The application should have an organized and modular code structure to support future development and maintenance.

### 6.6 Reliability

The application should handle user requests and database operations reliably.

## 7. Website Modules

The following modules are proposed based on the available business scope.

1. Home Module
2. About / Company Information Module
3. Pharmaceutical Products Module
4. Product Details Module
5. Healthcare Services Module
6. Company Activities Module
7. Customer Enquiry Module
8. Distributor Information Module
9. Contact Information Module

The final page structure will be established in the website sitemap.

## 8. Administrator Modules

The following administrative modules are identified from the project description.

1. Product Management
2. Customer Management
3. Distributor Management
4. Website Content Management

A custom administrator dashboard is being considered as a proposed implementation approach. Its final structure and permissions require confirmation.

## 9. Technology Stack

| Layer | Technology |
|---|---|
| Frontend Structure | HTML5 |
| Styling | CSS3 |
| Frontend Programming | JavaScript |
| CSS Framework | Bootstrap / Tailwind CSS |
| Programming Language | Python 3.x |
| Backend Framework | Django |
| API Framework | Django REST Framework |
| Development Database | SQLite |
| UI/UX Design | Figma |

## 10. High-Level System Workflow

1. A customer visits the Albert David website.
2. The customer explores pharmaceutical products and other available information.
3. The customer views relevant product details.
4. The customer submits an enquiry.
5. The system handles the enquiry through its backend.
6. The administrator manages product information, customer details, distributor records, and website content.
7. Distributors access relevant pharmaceutical product and business information.

Detailed authentication, enquiry processing, and distributor workflows will be defined after clarification.

## 11. Assumptions and Pending Clarifications

The following points require further clarification:

1. Customer registration and login requirements.
2. Distributor authentication and access permissions.
3. Custom administrator dashboard requirements.
4. API endpoints and API integration requirements.
5. Production database selection.
6. Product categories and detailed product fields.
7. Customer enquiry processing and notification mechanism.
8. Official company logo, branding, and website content.
9. Hosting and deployment requirements.
10. Final client-approved project scope.

---

**Document Status:** Initial Requirements Draft  
**Next Step:** Review requirements and prepare the website sitemap.