# SLA Reporting System

The Service Level Agreement (SLA) Reporting System is an advanced feature in Skydash.NET designed to track and quantify customer uptime. It transforms the dashboard from a simple monitoring tool into a professional-grade ISP management platform by providing concrete data on service reliability.

This system allows you to proactively manage customer expectations and prove the quality of your service with accurate, data-driven reports.

## How It Works

The SLA system is composed of three main parts: data collection, API calculation, and frontend visualization.

### 1. Data Collection (The Notary)

The backend continuously monitors active PPPoE user sessions and acts like a notary, recording every single downtime event.

* **Downtime Detection**: The main monitoring loop in `server.js` keeps a state of all active users. By comparing the list of active users every few seconds, it can instantly detect when a user disconnects or reconnects.
* **Event Logging**:
    * When a user disconnects, a new entry is created in the `downtime_events` database table with a `start_time`.
    * When that same user reconnects, the system finds the last open downtime event for that user and updates it with an `end_time` and calculates the total `duration_seconds`.
   

This process ensures that every second of downtime is accurately captured and stored for future analysis.

### 2. API Calculation (The Analyst)

Raw downtime data is processed by a dedicated API endpoint before being sent to the frontend.

* **API Endpoint**: `GET /api/pppoe/secrets/:name/sla`.
* **Calculation Logic**: When this endpoint is called, the `getSlaDetails` function in the controller does the following:
    1.  It sums up all `duration_seconds` for a specific user from the `downtime_events` table over the last 30 days.
    2.  It calculates the total uptime percentage using the formula: `((Total Seconds in 30 Days - Total Downtime Seconds) / Total Seconds in 30 Days) * 100`.
    3.  It also fetches the 5 most recent downtime events to provide a historical log.
   

### 3. Frontend Visualization (The Report Card)

The final, calculated data is displayed in a dedicated card on the PPPoE User Detail Page.

* **Location**: `PppoeUserDetailPage.jsx`.
* **Key Visuals**:
    * An **SLA Percentage** with a color-coded progress bar (green for high uptime, yellow/red for lower uptime).
    * The **Total Downtime** over the last 30 days, formatted in a human-readable format (e.g., "1 hour 15 minutes").
    * A **Log of Recent Downtime Events**, showing the exact date and duration of the last 5 disconnections.