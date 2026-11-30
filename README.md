
# SOCRAT — Car Service Center Management System

**SOCRAT** (صيانة السيارات الألمانية) is a web application for a German-car service center, built with **Oracle APEX 26** and **Oracle Database**. It runs the whole visit of a car: the customer books online, reception opens a job card, technicians and the store work on it, the car goes through the wash, and the cashier issues the invoice and records payments. The manager follows everything from a live dashboard, and customers get a WhatsApp message when their booking is confirmed.

SOCRAT is the web upgrade of the [Al-Nagma Auto Service Center](https://github.com/Ahmedabozeid12/al-nagma-auto-service-center) system, first built with Oracle Forms & Reports.

The interface is fully Arabic (RTL), with a light and a dark theme that each user can switch between.

> Live demo: `https://oracleapex.com/ords/r/my_apex_555/socrat` — demo accounts are listed in [Demo accounts](#demo-accounts).

---

## Table of contents

- [Features](#features)
- [Roles](#roles)
- [Pages](#pages)
- [Service workflow](#service-workflow)
- [Database](#database)
- [Business rules](#business-rules)
- [Security](#security)
- [Tech stack](#tech-stack)
- [Installation](#installation)
- [Screenshots](#screenshots)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Features

| Area | What it does |
|---|---|
| Appointments | Customers book a time slot online; booked slots are hidden; customers cancel their own bookings in place. Reception confirms or cancels bookings from one list. |
| WhatsApp notifications | Confirming a booking sends the customer a WhatsApp message with the car, plate, date, and time, through a REST API called from a PL/SQL package. |
| Job cards | Master-detail card per visit: vehicle, complaint, odometer, dates, and a grid of services with the technician on each line. |
| Parts & inventory | Parts list with low-stock status, goods receiving from suppliers (stock goes up), parts issued to a job card with live price and stock lookup (stock goes down), supplier list. |
| Car wash | Wash queue (waiting → in progress → done), standalone wash orders or washes linked to a job card. |
| Invoicing | Invoice from a ready job card or a wash order, discount limited by the user's role, 14% VAT, printable invoice. |
| Payments | Full or partial payments by Cash, Visa, InstaPay, or Wallet, with remaining balance per invoice. |
| Dashboard | KPI cards (today's and this month's revenue, outstanding balance, open job cards, stock value), 30-day revenue chart, job cards by status, late cards and low-stock tables. |
| Alerts | Navigation-bar badge with the number of late job cards plus parts under their reorder level. |
| Customer portal | Self sign-up, "my cars" as cards with an Egyptian-style plate, booking, and booking history. |
| Look & feel | Arabic RTL, light/dark theme per user, role-based welcome screen after login, custom CSS and JavaScript components. |

## Roles

| Role | Lands on | Can use |
|---|---|---|
| Manager (`manager_auth`) | Dashboard | Everything: operations, store, finance, settings |
| Supervisor (`super_auth`) | Alerts | Operations and settings |
| Reception (`reception_auth`) | Job cards | Job cards, customers & cars, vehicle history, car wash, bookings |
| Storekeeper (`stor_auth`) | Parts list | Parts, goods receiving, parts issue, suppliers |
| Customer (`CUSTOMER_ONLY`) | Home | My cars, book an appointment, my bookings |

Each user is sent to their role's landing page right after login, and the navigation menu only shows the groups their role may open.

## Pages

| Page | Name | Type |
|---|---|---|
| 9999 | Login | Login page with theme toggle |
| 15 | Customer sign-up | Public form |
| 18 | Home | Static landing page with service cards |
| 1 | Dashboard | Cards, charts, classic reports |
| 20 / 21 | Job cards / Job card | Faceted search + report / modal form with interactive grid |
| 22 | Vehicle history | Search + report |
| 5 | Customers & vehicles | Master-detail (side by side) |
| 34 / 35 | Wash order / Car wash | Modal form / queue report |
| 8 / 11 | Parts / Add part | Report / modal form |
| 41 / 36 | Goods receiving / Receipt | Report / modal form with interactive grid |
| 17 / 19 | Parts issued / Issue part | Report / modal form |
| 25 | Suppliers | Report + modal form |
| 32 / 28 / 31 | Invoices / Create invoice / Invoice | Report / modal form / invoice view |
| 24 | Alerts | Late job cards and low-stock parts |
| 30 | Technicians | Cards with workload bar |
| 12 | Services | Report + modal form |
| 9 | Roles & users | Master-detail |
| 23 / 33 | My cars / Add car | Customer cards / modal form |
| 37 / 38 | Book appointment / My bookings | Customer form / report with cancel button |

## Service workflow

1. **Booking** — the customer picks a car and an available slot (page 37). Reception confirms it, and the customer gets a WhatsApp message.
2. **Job card** — reception opens a job card for the car, with the complaint and odometer (page 21).
3. **Work** — services are added to the card, each with its technician; the store issues parts against the card (page 19).
4. **Wash** — if requested, the car joins the wash queue (page 35).
5. **Ready** — the card moves through its statuses: New → Under inspection → Waiting approval → In progress → In wash → Ready → Delivered.
6. **Invoice** — the cashier invoices the ready card; services, parts, and wash become invoice lines, then discount and 14% VAT apply (page 28).
7. **Payment** — one or more payments close the invoice (page 31).

## Database

![SOCRAT ERD](docs/SOCRAT_ERD.png)

Main tables:

| Table | Holds |
|---|---|
| `CUSTOMERS` | Customer name, phone, national ID, type (individual / company) |
| `VEHICLES` | Plate, make, model, year, color, VIN, size, owner |
| `APPOINTMENTS`, `APPOINTMENT_SLOTS` | Bookings and the time slots they use |
| `JOB_CARDS`, `JOB_STATUS` | Visits and their status |
| `JOB_CARD_SERVICES` | Services done on a card, with technician |
| `SERVICES` | Service catalog with price and expected time |
| `TECHNICIANS` | Technicians, specialty, active flag |
| `PARTS`, `PARTS_ISSUED`, `SUPPLIERS` | Stock, parts used on cards, suppliers |
| `CAR_WASH` | Wash orders and queue |
| `INVOICES`, `INVOICE_ITEMS` | Invoices and their lines |
| `PAYMENTS`, `PAYMENT_METHODS` | Payments and payment methods |
| `USERS`, `ROLES` | Staff users and roles (with max discount per role) |
| `CUSTOMER_ACCOUNTS` | Customer logins |
| `RECEIPTS`, `RECEIPT_ITEMS` | Goods received from suppliers |
| `CAR_WASH_PRICES` | Wash price by wash type and vehicle size |

PL/SQL packages hold the business logic (for example `PKG_PAYMENT` for paid and remaining amounts).

## Business rules

- Receiving goods adds the quantities to stock and updates the part cost; a database trigger keeps stock right when receipt lines are added, changed, or deleted.
- A part can only be issued if enough quantity is on hand; issuing reduces stock in the same transaction.
- Quantities issued must be whole numbers greater than zero.
- A job card's odometer reading can't be lower than the car's last visit.
- Plates, VINs, and phone numbers can't be registered twice.
- A slot that already has an active booking is not offered again; a cancelled booking frees its slot.
- Customers can only cancel their own bookings, and only before the appointment.
- Reception can confirm or cancel a booking only while it is still pending; confirming it sends the WhatsApp message.
- A job card or wash order can be invoiced once.
- The discount on an invoice can't exceed the maximum allowed for the user's role.
- A payment can't be more than the invoice's remaining balance.

## Security

- **Authorization schemes** on every page, not only on menu entries.
- **Checksum-protected URLs** (Page Access Protection) on pages that receive record IDs, so IDs can't be changed by hand in the URL.
- **Session state protection** on application items and computed fields.
- Customer data is filtered by the logged-in customer's ID on the server side, including inside Ajax callbacks.
- Passwords are stored as hashes, never as plain text.
- The WhatsApp API access token is kept in a settings table in the database, not in this repository.

## Tech stack

- Oracle APEX 26.2 (Universal Theme 42)
- Oracle Database, SQL, PL/SQL
- HTML, CSS, JavaScript (APEX JavaScript APIs: `apex.server`, `apex.message`, `apex.region`)
- REST API integration (JSON) for WhatsApp messages
- Theme Roller custom styles: *Socrat Light* and *Socrat Dark*

## Installation

1. **Database objects** — in SQL Workshop → SQL Scripts, run the scripts in `database/` in order:
   tables → sequences → triggers → packages → seed data.
2. **Application** — App Builder → Import → choose `apex/f139248.sql` → install as a new application.
3. **Static files** — make sure the files in `static/` (logo, images, `socrat-welcome.js`) were imported under Shared Components → Static Application Files.
4. **First login** — sign in with the admin account from the seed data and change its password.

> Export the app with App Builder → Export / Import → Export, and the schema with SQL Workshop → Utilities → Generate DDL, then put them in the folders above.

## Screenshots
<img width="1846" height="905" alt="job_cards" src="https://github.com/user-attachments/assets/a88a394e-ade6-44fe-839c-c4d52bc8a877" />
<img width="1850" height="925" alt="invvoice_vuew2" src="https://github.com/user-attachments/assets/312a29e5-c6a7-4f60-88b1-33fdf9b9f2f7" />
<img width="1850" height="925" alt="invvoice_view" src="https://github.com/user-attachments/assets/d0c24e16-11ed-4ae5-bfce-27d312126c8d" />
<img width="1850" height="925" alt="innvoice2" src="https://github.com/user-attachments/assets/02b42f01-03c3-4ba2-a64d-ed81f9db28b5" />
<img width="1850" height="925" alt="innvoice" src="https://github.com/user-attachments/assets/8eb5b85f-705a-46e7-9532-9ff48179976c" />
<img width="1850" height="925" alt="dashboard_light" src="https://github.com/user-attachments/assets/9310ca15-eaa1-44d1-bd9b-07db673f8de1" />
<img width="1817" height="936" alt="dash_board" src="https://github.com/user-attachments/assets/7a456795-d5a9-4d19-a9de-450dab1fc754" />
<img width="1850" height="925" alt="create_account" src="https://github.com/user-attachments/assets/019428d3-5faa-4eee-9002-27e12e65b9a3" />
<img width="1850" height="925" alt="client_home_page" src="https://github.com/user-attachments/assets/81504761-468c-4c83-a4ee-e7bd47b89411" />
<img width="1846" height="905" alt="car_wash" src="https://github.com/user-attachments/assets/63283116-78b2-4cea-8553-f9b69dcfd098" />
<img width="1846" height="905" alt="cars_customers" src="https://github.com/user-attachments/assets/bbea1afc-49fd-4d80-ac60-7b090e2f9200" />
<img width="1846" height="905" alt="car_lo" src="https://github.com/user-attachments/assets/aa205f92-83ec-4fd9-85d4-81141ceb055a" />
<img width="1850" height="925" alt="car_client" src="https://github.com/user-attachments/assets/9930362c-9dae-4256-8731-418b65bf4a3b" />
<img width="1850" height="925" alt="appointemetn2" src="https://github.com/user-attachments/assets/f3212650-fdb3-4682-84b6-609c259b8599" />
<img width="1837" height="907" alt="appointement" src="https://github.com/user-attachments/assets/0c534784-dc5b-4955-8017-5a6d54234299" />
<img width="1850" height="925" alt="add_car_client" src="https://github.com/user-attachments/assets/3b156b43-fa33-4d5d-bdb7-75278db82ee3" />
| Dashboard | Job cards | Invoice |
|---|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Job cards](docs/screenshots/job-cards.png) | ![Invoice](docs/screenshots/invoice.png) |

| Login | Technicians | My cars |
|---|---|---|
| ![Login](docs/screenshots/login.png) | ![Technicians](docs/screenshots/technicians.png) | ![My cars](docs/screenshots/my-cars.png) |

**WhatsApp booking ![Uploading dashboard_light.png…]()
<img width="1817" height="936" alt="dash_board" src="https://github.com/user-attachments/assets/eeb54879-3f75-4831-8a4c-24dcd55071a4" />
<img width="1850" height="925" alt="create_account" src="https://github.com/user-attachments/assets/478f40a4-55af-4809-a927-e3aa95b8d12c" />
<img width="1850" height="925" alt="client_home_page" src="https://github.com/user-attachments/assets/93862d25-1990-466b-b3a4-d8669d7cbac0" />
<img width="1846" height="905" alt="car_wash" src="https://github.com/user-attachments/assets/7b89c4bd-fd04-4298-ad3a-350e57955e1b" />
<img width="1846" height="905" alt="cars_customers" src="https://github.com/user-attachments/assets/7a7786f7-7c81-4170-b700-acd11f7c39f6" />
<img width="1846" height="905" alt="car_lo" src="https://github.com/user-attachments/assets/503ebb0c-11a4-47ee-af11-dfd67730e18c" />
<img width="1850" height="925" alt="car_client" src="https://github.com/user-attachments/assets/31aa7165-04c2-4da6-9680-c58e8bd42414" />
<img width="1850" height="925" alt="appointemetn2" src="https://github.com/user-attachments/assets/a6de0eb7-bf6d-4c88-8e5d-130b41a94679" />
<img width="1837" height="907" alt="appointement" src="https://github.com/user-attachments/assets/9d5d24b4-34b8-4d09-b2eb-46020e6afc93" />
<img width="1850" height="925" alt="add_car_client" src="https://github.com/user-attachments/assets/08470731-f64a-4381-814e-4edaa5877a40" />
<img width="1846" height="905" alt="الحجوزات" src="https://github.com/user-attachments/assets/3a238ace-0077-4e2a-ab2b-3e1ff215b227" />
<img width="1850" height="925" alt="user_roles" src="https://github.com/user-attachments/assets/bce27930-b0d4-4ee0-87fc-c2f377a8cb9f" />
<img width="1850" height="925" alt="techinacls" src="https://github.com/user-attachments/assets/3db49dcd-67b6-4715-be02-4e60e3fb993f" />
<img width="1850" height="925" alt="supplies" src="https://github.com/user-attachments/assets/49481b04-d480-44fb-804d-faef70f529b4" />
<img width="1861" height="932" alt="servicess" src="https://github.com/user-attachments/assets/475c07ed-b4bd-4b11-a8b4-e471c0934fbb" />
<img width="1850" height="925" alt="services" src="https://github.com/user-attachments/assets/4d3e759b-738c-4a78-9e53-4dd126dc556a" />
<img width="1811" height="951" alt="Screenshot From 2026-11-24 05-07-18" src="https://github.com/user-attachments/assets/749d6139-f3f8-4ba0-9e28-dfa0bfeb6f07" />
<img width="1861" height="932" alt="recepits" src="https://github.com/user-attachments/assets/64c1d429-dcdd-4fc1-a2c8-cd731fb6a58f" />
<img width="1861" height="932" alt="receip_item" src="https://github.com/user-attachments/assets/1fb80520-96bc-4b0c-b275-7b2476c5f2f6" />
<img width="1850" height="925" alt="parts" src="https://github.com/user-attachments/assets/a7bf265a-0518-4401-b697-92348a91f918" />
<img width="1850" height="925" alt="part_issued" src="https://github.com/user-attachments/assets/d08e0699-0be5-4303-a134-1eb30bbbf26b" />
<img width="1850" height="925" alt="notification" src="https://github.com/user-attachments/assets/b4f6c735-a0ce-4842-b462-da80cf96747b" />
<img width="1850" height="925" alt="log_in" src="https://github.com/user-attachments/assets/11a5da6c-2c24-4653-80bc-3e64bcb24c19" />
<img width="1861" height="932" alt="job_cardss" src="https://github.com/user-attachments/assets/82758093-d16d-4e8a-b7b0-019648daa318" />
confirmation**

<img src="docs/screenshots/whatsapp.jpg" alt="WhatsApp booking confirmation" width="320">

## Demo accounts

| Role | Username | Password |
|---|---|---|
| Manager | `DEMO_ADMIN` | `1234` |
| Supervisor | `DEMO_SUPER` | `1234` |
| Reception | `DEMO_RECEPTION` | `1234` |
| Storekeeper | `DEMO_STORE` | `1234` |
| Customer | `01033921476` | `123456789` |

Demo accounts can try every screen; editing users and roles and deleting records are turned off for them.

## Roadmap

- [ ] REST API (ORDS) for car status by plate number
- [ ] WhatsApp message when a booking is confirmed
- [ ] WhatsApp message when a car is ready for pickup
- [ ] Booking → job card in one click
- [ ] Audit columns (`created_by`, `updated_by`, `updated_at`) on financial tables
- [ ] Reports: daily cash close, technician productivity, top services, stock movement

## Author

**Ahmed Mohamed Elsayed Abozeid** — Junior Oracle APEX Developer
Cairo, Egypt · ahmeddabozeidd8@gmail.com · [LinkedIn](https://www.linkedin.com/in/ahmed-abozeid-dev/) · [GitHub](https://github.com/Ahmedabozeid12) · [Portfolio](https://ahmedabozeid12.github.io)
