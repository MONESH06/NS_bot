# NS_bot
# 🚗 Driver Operations Telegram Bot

A lightweight, serverless Telegram bot built with **Google Apps Script** designed to automate driver logging, cumulative mileage tracking, and operational readiness checks. It features a custom multi-step session state machine and automates complex regulatory computations like **HA (High Alert) Status** cycles and **JIT (Just-In-Time)** currency expirations.

---

## 🌟 Key Features

* **Multi-Step Context Tracking:** Utilizes Google Apps Script `PropertiesService` as a fast session cache to handle multi-step user onboarding and data ingestion.
* **Dynamic Logging Schemas:** Adapts data collection fields dynamically based on the drive type:
  * `DCP` (Detail/Routine Drive)
  * `POL` (Petrol, Oil, and Lubricants refuel logging)
  * `OTHERS` (Custom operational adjustments or swaps)
* **Automated HA Engine:** Tracks 50 km milestone cycles to dynamically compute and update a driver's 3-month HA Expiry status.
* **JIT Currency Warnings:** Automatically evaluates if a driver has gone > 10 days without driving a specific vehicle class and flags a JIT requirement.
* **Fault-Tolerant State Handling:** Includes individual log rollbacks (`/delelast`) that dynamically update cumulative totals and spreadsheet safety layers.

---

## 🛠️ Commands Structure

| Command | Action | Description |
| :--- | :--- | :--- |
| `/start` \| `/help` | Menu System | Displays all available commands. |
| `/register` | Onboarding | Registers a new driver with Name and the last 4 digits of their IC. |
| `/log` | Data Logging | Initiates the multi-step logging wizard (`Drive Type` ➡️ `Schema Check` ➡️ `Ingestion`). |
| `/status` | Fleet Readiness | Fetches current calculated HA Expiry and remaining distance to complete the next cycle. |
| `/delelast` | Rollback | Deletes the driver's most recent log entry and cleanly recalculates cumulative mileage. |

---

## 📊 Google Sheets Database Design

The bot expects a Google Spreadsheet bound to the script containing two main sheets setup as follows:

### 1. `Users` Sheet
Stores driver profiles, cumulative mileage records, and active tracking values.
* **Column A:** Chat ID
* **Column B:** Name
* **Column C:** IC Last 4 Digits
* **Column D:** Cumulative Mileage
* **Column E:** HA Expiry
* **Column F:** Remaining KM

### 2. `Logs` Sheet
Acts as the immutable log ledger for all driver operations.
* **Column A:** Chat ID
* **Column B:** Timestamp
* **Column C:** Date
* **Column D:** Drive/Reason Type
* **Column E:** Odo Start
* **Column F:** Odo Mid
* **Column G:** Odo End
* **Column H:** Vehicle No
* **Column I:** Vehicle Class
* **Column J:** Fuel Filled
* **Column K:** Mileage
* **Column L:** Driver Name

---

## 🚀 Setup & Deployment Guide

### 1. Telegram Bot Creation
1. Message `@BotFather` on Telegram and create a new bot via `/newbot`.
2. Secure your **HTTP API Token**.

### 2. Google Sheets & Apps Script Setup
1. Create a new Google Sheet and rename your tabs to `Users` and `Logs`.
2. Go to **Extensions** ➡️ **Apps Script**.
3. Clear any default code and paste the project source code.
4. Replace the `TELEGRAM_TOKEN` variable value with your API Token:
```javascript
   var TELEGRAM_TOKEN = "YOUR_TELEGRAM_BOT_TOKEN_HERE";

