# Holyprices Stock: User Manual

Holyprices Stock keeps track of how much of each product is in each of your stores. It runs on one office PC (the **server**). Staff can use it from:
- the PC's browser
- other computers on the same network
- the **Holyprices Stock** Android app

---

## Contents
1. [Getting started](#1-getting-started)
2. [Logging in](#2-logging-in)
3. [Screens at a glance](#3-screens-at-a-glance)
4. [Stores and products](#4-stores-and-products)
5. [Users, roles and store keepers](#5-users-roles-and-store-keepers)
6. [Viewing stock](#6-viewing-stock)
7. [Stock orders: add, remove, move](#7-stock-orders-add-remove-move)
8. [Approving orders](#8-approving-orders)
9. [Importing stock from CSV / Excel](#9-importing-stock-from-csv--excel)
10. [Editing and deleting](#10-editing-and-deleting)
11. [Stock Movement History](#11-stock-movement-history)
12. [Settings](#12-settings)
13. [Mobile app](#13-mobile-app)
14. [Updates](#14-updates)
15. [Problems and answers](#15-problems-and-answers)

---

## 1. Getting started

### Downloads (always the newest version)

| For | Download |
|---|---|
| 💻 Office PC (Windows) | [**HolypricesStock-Setup.exe**](https://github.com/tbwahacker/holyprices-stock-releases/releases/latest/download/HolypricesStock-Setup.exe) |
| 📱 Android phones | [**HolypricesStock.apk**](https://github.com/tbwahacker/holyprices-stock-releases/releases/latest/download/HolypricesStock.apk) |

All versions and their release notes: https://github.com/tbwahacker/holyprices-stock-releases/releases

### Install on the office PC

1. Click **HolypricesStock-Setup.exe** above to download it, then open it. If Windows shows "Windows protected your PC", click **More info → Run anyway**.
2. When Windows asks about the firewall, click **Allow**. This lets phones connect.
3. The app opens in the browser. Keep the PC on while people are working; everyone connects to it.
4. Do the first setup in this order (screenshots below):
   1. **Settings**: company name and logo.
   2. **Stores**: create your stores.
   3. **Products**: create products, or import them (section 9).
   4. **Roles**: decide what each kind of staff member may do.
   5. **Users**: create staff accounts, give them roles, and assign store keepers to their stores.

## 2. Logging in

![Login page](images/login.png)
*The login page. ① **Forgot password?** ② **User Manual** (this guide).*

- **First time:** log in as `admin` with password `admin123`.
  1. A 6-digit code is emailed to the owner's email (twaloadam@gmail.com). Type it in.
  2. Choose a new password. The default password then stops working.
- **Forgot password:** on the login page, click **Forgot password?**.
  1. Enter your username or email.
  2. Type the code sent to your email.
  3. Choose a new password.

  This only works if your profile has an email address; otherwise ask the admin to reset your password.
- **Show/hide password:** tap the eye icon (mobile).

![Forgot password](images/forgot.png)

## 3. Screens at a glance

![Home page](images/home.png)
*Home: the menu on the left; refresh, dark mode and your name at the top.*

| Menu | Who sees it | What it's for |
|---|---|---|
| Home | Everyone | Number of stores, products, pending orders and today's orders |
| Stock | View stock | How much of each product is in each store |
| Movement History | View history | Every change ever made, and who made it |
| Stock Orders | Create / approve orders | List of orders, with Pending / Approved / Rejected filters |
| New Order | Create orders | Add, remove or move stock |
| Stores, Products | Manage stores | Create and edit stores and products |
| Users, Roles | Manage users | Staff accounts and their permissions |
| Settings | Admin settings | Company, logo, updates, mobile connection, test mode, this manual |
| My Profile | Everyone | Your own name, email and password |

At the top of every page:
- **⟳** refreshes the page.
- **🌙** switches dark mode.
- **Your name** opens My Profile.

## 4. Stores and products

**Stores** (menu → Stores)
- Fill in the name and address, then click **Save**.
- Click **Edit** to change a store. Untick **Active** to hide a store without deleting it.
- The list shows how many products each store has, the total quantity, and its store keepers.

![Stores](images/stores.png)

**Products** (menu → Products)
- **Name** is required. **Code** is optional; if left empty, the system creates one, such as `P00001`.
- The **Stock per store** column shows where each product is, for example `Main: 50 · Branch: 5`. Click it to open that store's stock.

![Products](images/products.png)

## 5. Users, roles and store keepers

**Roles** (menu → Roles)

A role is a set of permissions. Create as many as you need:

| Permission | Allows |
|---|---|
| Can view current stock | See the Stock page |
| Can create stock orders | Make Add / Remove / Move orders |
| Can approve stock orders | Approve or reject pending orders |
| Can see orders from any day | Without it, only **today's** orders are shown |
| Can manage users and roles | Users and Roles pages |
| Can manage stores and products | Stores and Products pages |
| Can open admin settings | Settings page |
| Can clear all stock data in test mode | The red Clear button (Test Mode only) |
| Can import and export stock | Excel/CSV import and export |
| Can view stock movement history | Movement History page |
| Can edit stock quantities directly | Pencil button on Stock |
| Can delete … | Delete buttons everywhere |

Example roles:
- **Store keeper:** view stock and create stock orders.
- **Manager:** add approve orders, see orders from any day, and view history.
- **Admin:** everything. The `admin` user always has everything.

![Roles](images/roles.png)
*Editing the "Manager" role: tick the permissions on the left and click Save.*

**Users** (menu → Users)
- Fill in the username, name, email, password and roles.
- **Assigned stores:** tick the stores this person works in. They will **only** see and work on those stores, on both the PC and the phone.
- Leave all stores unticked to give access to **all** stores.
- When editing, leave the password empty to keep the current one.

![Users](images/users.png)
*Editing store keeper "juma": the highlighted **Assigned stores** boxes limit him to Branch A.*

## 6. Viewing stock

Menu → **Stock**.
- Pick a store, or type in **Search**, then click **Filter**.
- **Export Excel** downloads the current stock.
- **Import CSV/Excel**: see section 9.

![Stock](images/stock.png)
*① Export Excel ② Import CSV/Excel ③ Edit quantity (🗑 next to it deletes).*

## 7. Stock orders: add, remove, move

Menu → **New Order**:
1. Type the **Order No**. The same number can be used again.
2. Choose the **Type**:
   - **Add stock**: new stock arriving. Choose the **To Store**.
   - **Remove stock**: stock leaving (sold, damaged, used). Choose the **From Store**.
   - **Move stock**: from one store to another. Choose both stores.
3. Add the products and quantities. Use **Add item** for more lines.
4. Click **Save Order**.

![New order](images/order_new.png)
*A Move order from Warehouse to Main Store.*

The order is now **Pending**. Stock does **not** change until it is approved.

## 8. Approving orders

Menu → **Stock Orders** → **Pending** → **Approve** on an order:
1. Each item shows the requested quantity in a box. **Change it** if the real amount is different.
2. Click **Approve**. The stock changes immediately.
3. Or click **Reject**. Nothing changes, and the rejection is recorded.

![Approve an order](images/order_approve.png)
*① Change the quantity if needed ② Approve ③ Reject.*

![Orders list](images/orders.png)
*The orders list: Pending (yellow), Approved (green), Rejected (red).*

Remove and Move are refused if the store doesn't have enough stock.

## 9. Importing stock from CSV / Excel

Prepare a file (`.csv` or `.xlsx`) with this first row:

| Name | Unit | Store | Quantity |
|---|---|---|---|
| Rice | kg | Main | 50 |
| Sugar | kg | Branch | 20 |

- New products and stores are created automatically.
- Products are matched by **name**, ignoring capital letters.

Stock → **Import CSV/Excel** → choose the file. A **preview** opens, and **nothing is saved yet**:
- ❌ **Errors (red):** missing name or store, a wrong quantity, or a store you aren't assigned to. These rows are skipped.
- ⚠️ **Need approval (yellow):**
  - the product already has stock in that store, or
  - the same product and store appear twice in the file.

  Each row shows **Current + Import = New total**.

  > **Important:** importing **adds** to the stock; it does not replace it. Only accept a yellow row if that stock really arrived. Otherwise the count is doubled by mistake.

  Tick **Accept** per row, or **Accept all**. Rows you don't tick are skipped.
- ✅ **Ready (green):** these rows are imported.

![Import preview](images/import_preview.png)
*Preview of a file: 2 errors are skipped, 2 rows need approval (Rice is accepted here), and 2 rows are ready.*

Click **Confirm Import**.

## 10. Editing and deleting

These are for users with the edit/delete permissions. **Everything is recorded** in Movement History.

- **Stock:** ✏ changes the quantity (a **reason** is required). 🗑 removes that product from that store.

  ![Edit stock](images/stock_edit.png)
- **Orders:** 🗑 deletes Pending or Rejected orders. Approved orders can't be deleted, because the stock already changed; create an opposite order instead.
- **Products / Stores:** 🗑 deletes them. If they were used in orders, untick **Active** instead.
- **Users / Roles:** 🗑 deletes them. You can't delete yourself.

## 11. Stock Movement History

Menu → **Movement History**. Every change appears here:

| Type | Meaning |
|---|---|
| Stock added / removed | From an approved Add / Remove order |
| Moved out / Moved in | From an approved Move order (shows the other store) |
| Import | From a file (shows file name and row) |
| Stock edited | Quantity changed directly (shows the reason) |
| Stock deleted | A stock line was removed |
| Order rejected | Someone rejected an order |
| Record created / edited / deleted | Users, products, stores, roles, orders. Edits show what changed, e.g. `name: Rice -> Rice Grade A` |

- **Before / Change / After** show the stock just before and just after each change.
- Filter by store, product, type and dates.

![Movement history](images/movements.png)

## 12. Settings

- **App Update:** shows the installed version. **Check for update** looks for a new version (section 14).
- **User Manual:** opens this manual.
- **Mobile App Connection:** the address to type into the phone app, if it doesn't find the PC by itself.
- **Company Profile:** name (also shown as the app name), address, phone, email and **logo** (an image under 2 MB).
![Settings](images/settings.png)

- **Test Mode:** for practice only. When it's ON, the red **Clear All Stock Data** button appears. It deletes all stock, orders and history (products, stores and users are kept) after you confirm. **Turn Test Mode OFF for real work.**

**My Profile** (click your name at the top): change your name, email and password.

![My profile](images/profile.png)

**Dark mode:** click 🌙 at the top.

![Dark mode](images/dark.png)

## 13. Mobile app

1. On the phone, download [**HolypricesStock.apk**](https://github.com/tbwahacker/holyprices-stock-releases/releases/latest/download/HolypricesStock.apk) and open it to install. Android may ask to allow "Install unknown apps".
2. The phone must be on the **same Wi-Fi** as the office PC, and the PC app must be running.
3. Open the app. It finds the PC automatically. If it doesn't:
   1. Tap ⚙.
   2. Type the address from PC **Settings → Mobile App Connection**, e.g. `http://192.168.0.190:4455`.
   3. Tap **Test**, then **Save**.
4. Log in with your username and password.

On the phone:
- **☰ menu:** Stock, Stock Orders, New Order, Settings, Logout.
- **Stock:** pull down to refresh. The **⋮** menu has **Edit quantity** and **Delete** (if allowed).
- **Orders:** tap an order to see its items. Approvers can change quantities and tap **Approve** or **Reject**.
- **🌙** switches dark mode.

## 14. Updates

- **PC:** Settings → **Check for update** → **Download & Install**. The app closes, updates and opens again.
  - Your data is kept.
  - A backup of the database is made before any change, in `C:\Users\<you>\.holypricesStockOnly\backups`.
- **Phone:** ⚙ → **Check for update** → **Download & install update**, then confirm the install.

## 15. Problems and answers

| Problem | What to do |
|---|---|
| Phone says "Cannot reach server" | The PC app must be running, and the phone must be on the same Wi-Fi. Check the address in PC Settings. Allow port 4455 in the Windows firewall. |
| The OTP email doesn't arrive | The PC needs internet. Check spam. Use **Resend code**. |
| A user sees no stock | Give their role "Can view current stock", and check their **assigned stores**. |
| A user sees only today's orders | That is normal without the "orders from any day" permission. |
| Remove/Move approval fails | Not enough stock in the From store. Lower the quantity or add stock first. |
| Numbers look doubled after import | Check Movement History for the "Import" lines, then fix with ✏ (Edit stock) and a reason. |
| Check for update fails | The PC needs internet. |
