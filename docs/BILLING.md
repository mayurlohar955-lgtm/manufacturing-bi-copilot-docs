# Billing & Subscription Payments

## Overview
The platform uses **Razorpay UPI AutoPay (e-Mandates)** to handle recurring subscriptions. This allows users to scan a QR code once and have their subscription auto-debited every 30 days.

## 1. Pricing Structure
*   **Base Starter Plan:** ₹3,999/month (Includes 1 Plant, 1 Admin User (add more anything)).
*   **Add-ons:** Extra User Seat (+₹499/mo each), Extra Plant (+₹1,499/mo each).

## 2. The Payment Flow

1. **Plan Builder:** The user goes to **Settings → Billing**. They select the number of extra seats and plants they need. The UI calculates the total dynamically.
2. **QR Generation:** The backend calls the Razorpay API to create a Subscription plan. The UI displays a dynamic QR code.
3. **Authorization:** The user scans the QR with any UPI app (GPay, PhonePe) and authorizes the monthly mandate. No credit card required.
4. **Webhook Activation:** Razorpay sends a `subscription.activated` webhook to `/api/payment/webhook`.
   *   The server verifies the cryptographic signature.
   *   Updates the `Company` table: `planType = "STARTER"`, `extraSeats = X`, `extraPlants = Y`, `planExpiresAt = +30 days`.
5. **Auto-Renewal:** Every month, Razorpay auto-charges the user and sends a `subscription.charged` webhook to extend the subscription.

## 3. Invoices
*   Users can download GST-compliant tax invoices from the Billing page. 
*   Invoices are generated on-the-fly as PDFs using `jsPDF`, breaking down the base amount and the 18% GST.