# 🧪 PRANSETU Blood Bank - Testing Guide

Now that the system is fully running, here are the steps to verify key features.

## 🔗 Open Authorization Page
Go to: [http://localhost:5173/blood-bank/dashboard](http://localhost:5173/blood-bank/dashboard)

## 1. Verify Dashboard Stats
1. Check that the **Total Units** card shows a number (e.g., 200+).
2. Check that **Low Stock Types** shows a count if any stock is below 5 units.
3. The **Inventory Grid** should show all 8 blood types (A+, A-, B+, etc.).

## 2. Test Donor Management
1. Navigate to **"Donor Management"** (Sidebar).
2. Click **"+ Register New Donor"**.
3. Fill in:
   - Name: `Test Donor`
   - Blood Group: `AB+`
   - Phone: `9999999999`
4. Click **Save**.
5. Verify the new donor appears in the list.

## 3. Test Donation Logic
1. Navigate to **"Donation History"** (Sidebar).
2. Click **"+ Log New Donation"**.
3. Select `Test Donor` from the dropdown.
4. Enter `1` unit of `Whole Blood`.
5. Click **Confirm Donation**.
6. **VERIFICATION:**
   - Go to **Blood Inventory** page.
   - Check if `AB+` (Whole Blood) stock increased by 1.

## 4. Test Blood Requests
1. Navigate to **"Blood Requests"** (Sidebar).
2. You should see sample requests (from Supabase setup).
3. Click **"Approve"** on a pending request.
4. Status should change to **Approved**.

## ✅ Troubleshooting
- **Blank Screen?** Ensure you ran the SQL scripts in Supabase.
- **Stock not updating?** Check browser console (F12) for any red errors.

Your Blood Bank System is ready for use! 🚀
