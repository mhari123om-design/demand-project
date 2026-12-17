# Demand Project - DV Manager

A global, secure Disbursement Voucher (DV) Manager web/desktop app.

## Project for
**Neyla Mae Dagante**  
Bookkeeper / Finance Officer  
Davao, Davao Region, Philippines

**LinkedIn:** https://www.linkedin.com/in/neylamaendagante  
**Email:** neylanagayo18@gmail.com

### Profile (from LinkedIn)
- **Current/Relevant Role:** Finance Officer — Prepared and processed disbursement vouchers for company expenses and payments; monitored issued and outstanding checks; assisted in month-end financial and operational reports; recorded journal entries; managed petty cash.
- **Experience:** Far West Lending Investor & Development Inc. (Finance Officer), Amicorp Group (Financial Analyst), ACDI Multipurpose Cooperative (Bookkeeper / Marketing Specialist / Loan Assistant)
- **Education:** University of Mindanao — BS Accounting Technology/Technician and Bookkeeping
- **Top Skills:** High Level of Accuracy, Strength Training, Cash Reconciliation

## Live Global App (Web/PWA)
https://mhari123om-design.github.io/dv-manager/

## What the app does
- Auto-makes Disbursement Vouchers (DV number, total, amount in words)
- Auto-marks DV status (Prepared → For Approval → Approved → Check Issued → Released/Deposited → Cleared/Paid)
- Outstanding checks monitoring (days outstanding)
- DV register with search/filter, CSV export, backup/restore
- Secure login (Local mode + Secure Cloud Email/Password multi-user via Supabase)
- Works on Windows/Mac desktop and mobile (PWA: Add to Home Screen)

## Download Desktop App (Windows)
See GitHub Releases for the Windows desktop zip:
https://github.com/mhari123om-design/dv-manager/releases/tag/v1.0.0

## Folders
- `docs/` — Global web app (GitHub Pages / PWA)
- `DV-Manager-App/` — Desktop-style no-install version (Windows/Mac)
- `DV-Manager-Desktop/` — Electron desktop source

## Secure Cloud Setup (optional, free)
1. Create a free Supabase project
2. Run `DV-Manager-App/app/supabase-setup.sql` in Supabase SQL Editor
3. Enable Email auth in Supabase
4. In app Settings, paste Supabase URL + anon key
5. Use "Secure Cloud Login (Email + Password)" for multi-user global access

## Default Local Login
- Username: `admin`
- Password: `admin123` (change in Settings)