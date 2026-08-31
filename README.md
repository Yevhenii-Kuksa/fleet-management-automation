# Fleet Management & Financial Automation System

A real-world fleet management and financial automation system built with **n8n**, **Telegram**, **Google Sheets**, and **AI analytics**.

The system was created to simplify daily financial operations for a vehicle fleet and reduce manual work when recording income, expenses, cash movements, and operational data.

---

## Business Problem

The fleet needed a simple way to:

* record income and expenses without opening spreadsheets manually;
* assign every transaction to a specific vehicle;
* track payment methods and transaction categories;
* keep weekly and monthly financial reports updated automatically;
* analyze fleet profitability;
* search historical transactions quickly;
* allow employees to work through Telegram instead of editing financial tables directly.

---

## Solution

I designed and implemented an automation system where **Telegram acts as the main user interface** and **Google Sheets acts as the financial database and reporting layer**.

The workflow is orchestrated through **n8n**.

Users can add financial operations directly from Telegram, while the automation validates the input, identifies the vehicle, stores the transaction, updates reports, and makes the data available for AI-powered analysis.

---

## Architecture

```text
Telegram Bot
     |
     v
n8n Workflow
     |
     +---- User Access Control
     |
     +---- Session Management
     |
     +---- Income / Expense Processing
     |
     +---- Vehicle Search
     |
     +---- Payment Method Processing
     |
     +---- Transaction Validation
     |
     +---- AI Analytics
     |
     +---- Transaction Search
     |
     v
Google Sheets
     |
     +---- Operations Journal
     +---- Weekly Cash Report
     +---- Monthly Report
     +---- Vehicle Directory
     +---- Bot Sessions
     +---- Cash Management
     +---- Supporting Reference Tables
```

---

## Main Features

### Telegram Financial Operations

Users can create new transactions directly from Telegram.

Supported transaction types:

* Income
* Expense

Each operation can include:

* vehicle;
* category;
* amount;
* payment method;
* employee;
* comment;
* unique operation ID.

---

## Vehicle Search

Instead of scrolling through a large fleet list, the user can enter a full or partial registration number.

Example:

```text
5266
```

The bot finds the matching vehicle and continues the workflow with the selected vehicle.

The system supports a fleet with dozens of vehicles.

---

## Income Categories

Examples of supported income categories:

* Rent
* Deposit
* Other

For selected categories, the bot requests an additional comment before saving the operation.

---

## Expense Categories

Supported expense categories include:

* Fuel
* Repair
* Maintenance
* Insurance
* Car Wash
* Fine
* Spare Parts
* Office
* Other

For categories such as **Repair**, **Maintenance**, **Spare Parts**, and **Other**, an additional comment is required.

---

## Payment Methods

Supported payment methods:

* Cash
* Card
* Bank Transfer

The selected payment method is stored together with the transaction.

---

## Operation Validation

The workflow validates user input before saving data.

Examples:

* amount must contain valid numeric data;
* amount must be greater than zero;
* vehicle must exist in the fleet database;
* mandatory comments must be provided for selected categories;
* session state determines which user input is expected next.

---

## Session Management

The Telegram bot uses a dedicated session table in Google Sheets.

Each Telegram user has an independent workflow state.

Example states include:

```text
idle
search_car
amount
comment
payment_method
expense_amount
ai_search_date_input
ai_search_car_input
```

This allows the bot to support multi-step interactions without losing context between Telegram messages.

---

## Financial Reporting

### Weekly Report

The weekly cash report automatically calculates:

* total income;
* total expenses;
* profit;
* number of operations;
* results by vehicle.

### Monthly Report

The monthly report provides:

* monthly income;
* monthly expenses;
* monthly profit;
* number of operations;
* financial performance by vehicle;
* category-level expenses.

Reports are calculated automatically from the operations journal.

---

## AI Analytics

The Telegram bot includes an AI analytics section that allows fleet managers to analyze operational and financial data without manually reviewing spreadsheets.

Examples of available analytics:

* current week analysis;
* current month analysis;
* most profitable vehicle;
* most expensive vehicle;
* repair and maintenance analysis;
* financial comparison between periods.

The AI layer receives structured financial data prepared by the automation workflow and returns a readable business summary inside Telegram.

---

## Transaction Search

The bot includes a dedicated search module.

### Search by Date

The user enters a date:

```text
22.08.2026
```

The system returns:

* all operations for that date;
* income total;
* expense total;
* financial result.

### Search by Vehicle

The user enters the full or partial registration number.

The system finds the vehicle and returns its transaction history.

Results are prepared with pagination logic for larger histories.

The transaction view includes:

* date;
* operation type;
* category;
* amount;
* payment method;
* comment.

---

## Google Sheets Structure

The project uses several interconnected sheets.

### Operations Journal

Main financial transaction database.

Typical fields:

```text
Date
Operation Type
Description
Vehicle
Category
Amount
Payment Method
Created By
Comment
Operation ID
```

### Bot Sessions

Stores temporary Telegram workflow state for each authorized user.

### Vehicle Directory

Stores the fleet vehicle list used by search and validation workflows.

### Weekly Cash Report

Automatically calculates weekly financial performance.

### Monthly Report

Automatically calculates monthly fleet performance.

---

## Access Control

The Telegram workflow contains an access validation layer.

Only approved Telegram users can interact with the financial automation.

This prevents unauthorized users from accessing internal fleet operations.

---

## Error Handling

The system includes validation and fallback flows for common user errors.

Examples:

* incorrect amount format;
* vehicle not found;
* invalid date format;
* no operations found;
* multiple vehicle matches;
* incomplete transaction data.

Instead of failing silently, the bot asks the user to correct the input.

---

## Technology Stack

* **n8n** — workflow orchestration and business logic
* **Telegram Bot API** — user interface
* **Google Sheets** — financial database and reporting
* **JavaScript** — custom validation, filtering, calculations, pagination, and data transformation
* **AI / LLM integration** — financial analytics and natural-language summaries
* **Google OAuth** — authenticated access to Google Sheets
* **VPS infrastructure** — self-hosted automation environment

---

## What I Implemented

I designed and implemented:

* workflow architecture;
* Telegram interaction flows;
* multi-step session management;
* vehicle search;
* income and expense workflows;
* financial validation;
* payment method processing;
* Google Sheets integration;
* weekly reporting;
* monthly reporting;
* transaction ID generation;
* user access control;
* AI analytics;
* transaction search;
* vehicle history search;
* pagination logic;
* error handling and workflow recovery.

---

## Skills Demonstrated

This project demonstrates practical experience with:

* business process automation;
* n8n workflow design;
* Telegram Bot API;
* Google Sheets automation;
* JavaScript inside automation workflows;
* state management;
* data validation;
* financial workflow design;
* AI integration;
* debugging complex multi-branch workflows;
* designing automation for real business use.

---

## Screenshots

### Operations Journal

Central transaction database with income, expenses, vehicles, categories, payment methods, comments, and automatically generated operation IDs.

![Operations Journal](screenshots/01-operations-journal.png)

---

### Weekly Financial Report

Automatic weekly calculation of fleet income, expenses, profit, number of operations, and financial results by vehicle.

![Weekly Financial Report](screenshots/02-weekly-financial-report.png)

---

### Monthly Financial Report

Monthly financial overview with income, expenses, profit, vehicle-level performance, and expense categories.

![Monthly Financial Report](screenshots/03-monthly-financial-report.png)

---

### n8n Workflow — Full System Overview

High-level view of the complete automation workflow, including Telegram interactions, financial operations, reporting, cash management, search, and AI analytics.

![n8n Workflow Overview](screenshots/04-n8n-workflow-overview.png)

---

### n8n Workflow — Architecture

Closer view of the multi-branch workflow architecture and business logic implemented in n8n.

![n8n Workflow Architecture](screenshots/05-n8n-workflow-architecture.png)

---

### Telegram AI Analytics

AI-powered financial analysis delivered directly inside Telegram, including profitability, expense categories, vehicle performance, period comparisons, and business insights.

<img src="screenshots/06-telegram-ai-analytics.png" width="550" alt="Telegram AI Analytics">

---

### Telegram Operation Workflow

Multi-step transaction entry directly from Telegram: vehicle selection, operation type, category, amount, payment method, validation, and confirmation.

<img src="screenshots/07-telegram-operation-workflow.png" width="550" alt="Telegram Operation Workflow">

---

### Telegram Cash Management

Cash management module for viewing employee balances, transferring money, reconciling cash, and reviewing cash history.

<img src="screenshots/08-telegram-cash-management.png" width="550" alt="Telegram Cash Management">

---

## Security

This repository is intended as a **portfolio case study**.

Sensitive production information is not published.

The repository does not include:

* Telegram bot tokens;
* OAuth credentials;
* API keys;
* client identifiers;
* private Telegram Chat IDs;
* confidential business data;
* production authentication secrets.

---

## Project Status

**Completed working MVP**

The current version includes all functionality required for day-to-day fleet financial management and is being treated as a stable portfolio version.

Future functionality can be developed as a separate commercial version.

---

## Author

**Yevhenii Kuksa**

AI Automation / n8n / Business Process Automation

GitHub: **Yevhenii-Kuksa**
