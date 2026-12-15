# csharp_api

A small Windows desktop app (C# WinForms) that talks to a PHP + MySQL REST API. It manages **accounts**, **products** and **transactions**.

- **Frontend:** C# WinForms, .NET Framework 4.8 (`HttpClient` + Newtonsoft.Json)
- **Backend:** plain PHP scripts using PDO, returning JSON
- **Database:** MySQL/MariaDB, database `lara` (dump in `lara.sql`)

## How it works

```
WinForms app  --HTTP/JSON-->  PHP scripts (API/*.php)  --PDO-->  MySQL `lara`
```

| Screen | Endpoint | GET | POST body |
|---|---|---|---|
| Accounts (`Form1`) | `api.php` | list accounts | `{"username","pass","email"}` |
| Products (`products`) | `prod.php` | list products (image as base64) | `{"product_name","product_price","product_stock","prod_img"}` (`prod_img` base64) |
| Transactions (`transactions`) | `transaction.php` | list transactions | `{"category","cost"}` (date set by server) |

The app opens on the **dashboard**, which has buttons to the Accounts, Products and Transactions screens.

## Requirements

- Windows
- Visual Studio 2019/2022 with the **.NET desktop development** workload (.NET Framework 4.8)
- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP 8 + MySQL/MariaDB stack)

## Setup and run

### 1. Database
1. Start **Apache** and **MySQL** in XAMPP.
2. Open phpMyAdmin (`http://localhost/phpmyadmin`), create a database named `lara`.
3. Import `lara.sql` into `lara`.

### 2. API
1. Copy the `API/` folder to `C:\xampp\htdocs\myapi\phpapi\` so the files end up at:
   - `C:\xampp\htdocs\myapi\phpapi\api.php`
   - `C:\xampp\htdocs\myapi\phpapi\prod.php`
   - `C:\xampp\htdocs\myapi\phpapi\transaction.php`
2. Check it works: open `http://localhost/myapi/phpapi/api.php` in a browser. You should see JSON.

DB credentials are hardcoded at the top of each PHP file (`localhost`, db `lara`, user `root`, empty password). Edit them if your setup differs.

### 3. Desktop app
1. Open `CsharpApi.sln` in Visual Studio.
2. Restore NuGet packages (automatic on build).
3. Press **F5** to build and run.

The API URLs are hardcoded as `http://localhost/myapi/phpapi/...` in `Form1.cs`, `products.cs` and `transactions.cs`. If you host the API elsewhere, change them there.

## Usage

1. **Dashboard:** pick Accounts, Products or Transactions.
2. **Accounts:** click *Get* to load users into the grid. Fill in username, password and email, then *Post* to add one.
3. **Products:** view products with images. Add a product with name, price, stock and an image.
4. **Transactions:** view past transactions. Add one with a category and cost; the date is recorded automatically.

Quick API test without the app:

```bash
curl http://localhost/myapi/phpapi/transaction.php
curl -X POST http://localhost/myapi/phpapi/transaction.php \
  -H "Content-Type: application/json" \
  -d '{"category":"Food","cost":120}'
```

## Project structure

```
API/                 PHP endpoints (api.php, prod.php, transaction.php)
Form1.cs             Accounts screen
products.cs          Products screen
transactions.cs      Transactions screen
dashboard.cs         Main menu (startup form)
Program.cs           Entry point
lara.sql             Database dump (schema + sample data)
CsharpApi.sln        Visual Studio solution
```

## Known limitations

This is a learning/demo project, not production-ready:

- Passwords are stored and returned in **plain text**.
- No authentication or authorization on the API.
- DB credentials and API URLs are hardcoded.
- No update/delete operations; only list and add.
