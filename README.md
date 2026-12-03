# CabsWay — Outstation Cab Booking Platform

**Live Site:** [cabsway.in](https://cabsway.in)

A lightweight, zero-cost outstation cab booking web application built with vanilla HTML, CSS, and JavaScript, hosted on GitHub Pages, and powered by Google Sheets via Google Apps Script.

## Features
* **Three Booking Modes:**
  * **Fixed Routes:** Pre-configured intercity corridors (Nashik–Pune, Nashik–Mumbai, Nashik–Chhatrapati Sambhaji Nagar, Mumbai–Pune).
  * **Custom Destinations:** Pickup from 4 core Maharashtra cities to any destination in India.
  * **Share a Cab:** Per-seat booking on Nashik ⇄ Pune (Ertiga, ₹600/seat with live fare calculation).
* **WhatsApp Confirmation Flow:** Prevents phantom bookings by saving records only after the customer confirms sending their pre-filled WhatsApp request.
* **Real-Time Fleet & Seat Validation:** Enforces vehicle seating limits and hides vehicles marked under maintenance on both frontend and backend.
* **Operator Admin Panel:** Manage trips, bookings, fleet availability, daily/monthly reports, and business settings.

## Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6)
* **Hosting:** GitHub Pages with custom domain 
* **Backend & Database:** Google Apps Script Web App + Google Sheets (with 2-minute read caching)

## Project Structure
*(Keep your aligned directory tree here)*

## Setup & Deployment
*(Keep Sections 2 & 3 here, fixing the bullet indentation)*

## Configuration
To adjust shared-cab pricing, vehicle model, or route, edit the constants at the top of `js/booking.js`:
* `CW_SHARE_RATE_PER_SEAT`
* `CW_SHARE_MODEL`
* `CW_SHARE_ROUTE`

## Troubleshooting
Most issues trace back to one of:

`js/api.js` — is `API_URL` the real deployed `/exec` link, not the
placeholder?

2. Did you **redeploy** (new version) after last editing `Code.js`?

3. Hard-refresh (Ctrl+Shift+R) — browsers cache JS aggressively.

4. Check the Apps Script **Executions** log (left sidebar in the Apps

Script editor) for the exact error if a save/booking silently fails. this is read me of my project on github is this good
