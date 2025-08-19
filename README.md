# Comprehensive Guide to Odoo Online for KKBN Business Management

## Table of Contents

1. [Introduction](#introduction)
2. [Initial Configuration](#initial-configuration)
3. [Employee Management](#employee-management)
4. [Product Configuration](#product-configuration)
5. [Inventory Management](#inventory-management)
6. [Point of Sale Setup](#point-of-sale-setup)
7. [Sales Management](#sales-management)
8. [Purchase Management](#purchase-management)
9. [Accounting Setup](#accounting-setup)
10. [Employee Access Control](#employee-access-control)
11. [Day-to-Day Operations](#day-to-day-operations)

## Introduction

This guide will help you set up and manage your KKBN business using Odoo Online. We'll cover everything from adding employees and products to configuring your point of sale system and managing inventory.

## Initial Configuration

### Step 1: Access Your Odoo Online Account

1. Go to [Odoo.com](https://www.odoo.com/)
2. Log in with your credentials
3. You'll land on the Odoo dashboard

### Step 2: Confirm Installed Applications

Ensure the following apps are installed:
- Employees/HR
- Inventory
- Sales
- Point of Sale (POS)
- Purchase
- Accounting

If any are missing, go to **Apps** menu and install them.

## Employee Management

### Step 1: Set Up Employees

1. Navigate to **Employees** > **Employees**
2. Click **Create** button

### Step 2: Add Owner Information

1. Click **Create** to add the owner:
   - Name: Laila Belleza
   - Job Position: Owner
   - Work Contact Information: Add contact details
   - Work Location: Your business address
   - Department: Management
2. Click **Save**

### Step 3: Add Staff Information

Repeat the above process for each employee:

1. Airene Sirios
   - Address: San Nicolas, Iriga City
   - Phone: 09641003790
   - Email: airenesirios75@gmail.com

2. Ivy Marllo
   - Address: Sta. Cruz Sur, Iriga City
   - Phone: 09120227227
   - Email: ivyollam@gmail.com

3. Jacklyn Mercado
   - Add available information

4. Nicole Entivino
   - Add available information

5. Rochelle Vallera
   - Add available information

## Product Configuration

### Step 1: Set Up Product Categories

1. Go to **Inventory** > **Configuration** > **Product Categories**
2. Create categories:
   - Supplements
   - Herbal Products
   - Oils
   - Coffee
   - Foods
   - Soap
   - Massage Products

### Step 2: Create Product Attributes

1. Go to **Inventory** > **Configuration** > **Attributes**
2. Create attributes:
   - Size (Values: 15ml, 30ml, 60ml, 125ml, 250ml, 500ml, 1 liter)
   - Package Type (Values: Capsules, Sachets, Box, Piece)
   - Quantity (Values: 30 caps, 50 caps, 60 caps, 100 caps, 10 sachets, 15 sachets)

### Step 3: Add Products with Variants

1. Go to **Inventory** > **Products** > **Products**
2. Click **Create**

#### Example 1: Miramyn Qplus

1. Enter basic information:
   - Product Name: Miramyn Qplus
   - Product Type: Storable Product
   - Category: Supplements
2. Go to **Variants** tab and add attributes:
   - Size: 60 ml, 30 ml, 125 ml
3. Go to **Sales** tab:
   - Set Sales Price for each variant:
     - 60 ml: ₱1,290 (Discounted: ₱1,250)
     - 30 ml: ₱660 (Discounted: ₱630)
     - 125 ml: ₱400
4. Go to **Purchase** tab and set cost price
5. Click **Save**

#### Example 2: Intellifood Maxx

1. Enter basic information:
   - Product Name: Intellifood Maxx
   - Product Type: Storable Product
   - Category: Supplements
2. Go to **Variants** tab and add attributes:
   - Package Type: Box
   - Quantity: 30 caps
3. Go to **Sales** tab:
   - Set Sales Price for Box: ₱1,500
   - Set Sales Price for Piece: ₱50
4. Go to **Purchase** tab and set cost price
5. Click **Save**

Repeat this process for all products in your list, adding the appropriate variants and prices.

## Inventory Management

### Step 1: Initial Inventory Setup

1. Go to **Inventory** > **Operations** > **Inventory Adjustments**
2. Click **Create**
3. Set the inventory date
4. Add products and their quantities
5. Click **Validate Inventory**

### Step 2: Set Reordering Rules

1. Go to **Inventory** > **Configuration** > **Reordering Rules**
2. Click **Create**
3. Select a product
4. Set minimum and maximum quantities
5. Click **Save**
6. Repeat for all important products

## Point of Sale Setup

### Step 1: Configure POS Settings

1. Go to **Point of Sale** > **Configuration** > **Point of Sale**
2. Click **Create** or edit an existing POS
3. Enter basic information:
   - Name: KKBN Main POS
   - Operation: Select the option that allows you to integrate with inventory
4. Under **Payments** tab:
   - Add payment methods (Cash, Credit Card, etc.)
5. Under **Products** tab:
   - Select all the product categories you want available in POS
6. Under **IoT Box** tab (if applicable):
   - Configure receipt printer, customer display, barcode scanner
7. Click **Save**

### Step 2: Configure Discounts

1. Go to **Point of Sale** > **Configuration** > **Discount Programs**
2. Click **Create**
3. Set up discount rules:
   - Fixed percentage discounts for specific products
   - For example: Miramyn Qplus 60ml - 3% discount
4. Click **Save**

## Sales Management

### Step 1: Configure Sales Settings

1. Go to **Sales** > **Configuration** > **Settings**
2. Enable features as needed:
   - Quotations & Orders
   - Invoicing
   - Products
3. Click **Save**

### Step 2: Set Up Pricelists (for Discounts)

1. Go to **Sales** > **Configuration** > **Pricelists**
2. Click **Create**
3. Name it "KKBN Discounted Prices"
4. Add rules for products with discounts:
   - Miramyn Qplus 60ml: ₱1,250 (instead of ₱1,290)
   - Miramyn Qplus 30ml: ₱630 (instead of ₱660)
   - KKBN Wonder Oil 250ml: ₱850
5. Click **Save**

## Purchase Management

### Step 1: Configure Vendors

1. Go to **Purchase** > **Orders** > **Vendors**
2. Click **Create**
3. Enter vendor information:
   - Name
   - Address
   - Contact details
4. Click **Save**

### Step 2: Link Products to Vendors

1. Go to **Purchase** > **Products** > **Products**
2. Select a product
3. Go to the **Purchase** tab
4. Add vendor information:
   - Select vendor
   - Set minimum quantity
   - Set price
5. Click **Save**

## Accounting Setup

### Step 1: Configure Chart of Accounts

1. Go to **Accounting** > **Configuration** > **Chart of Accounts**
2. The default chart of accounts should be available
3. Make adjustments if needed

### Step 2: Set Up Taxes

1. Go to **Accounting** > **Configuration** > **Taxes**
2. Add or edit taxes as needed
3. Set the appropriate tax rates

### Step 3: Configure Payment Methods

1. Go to **Accounting** > **Configuration** > **Payment Methods**
2. Add your payment methods (Cash, Bank Transfer, etc.)

## Employee Access Control

### Step 1: Create User Accounts for Employees

1. Go to **Settings** > **Users & Companies** > **Users**
2. Click **Create**
3. Fill in employee details:
   - Name: (Employee's name)
   - Email: (Employee's email)
4. Under **Access Rights** tab:
   - Assign appropriate access levels

### Step 2: Set Up POS-Only Access for Cashiers

For cashier employees (like Airene, Ivy, etc.):

1. Go to **Settings** > **Users & Companies** > **Users**
2. Select the employee's user account
3. Under **Access Rights** tab:
   - Point of Sale: Set to "User: Use the Point of Sale"
   - Inventory: Set to "User: Own Documents Only"
   - Sales: No access or "See own documents only"
   - Purchase: No access
   - Accounting: No access
4. Click **Save**

## Day-to-Day Operations

### Using Point of Sale as a Cashier

1. Log in with your cashier credentials
2. Go to **Point of Sale** dashboard
3. Click on your assigned POS
4. The POS interface will open
5. To create a new order:
   - Search or browse for products
   - Add them to the order
   - Adjust quantities if needed
   - Apply discounts when applicable:
     - Select the product
     - Click the "Discount" button
     - Enter discount percentage
   - Click "Payment"
   - Select payment method
   - Process payment
   - Print receipt

### Applying Discounts

1. In the POS interface, select the product
2. Click the "Discount" button
3. Enter discount percentage (based on your pricing strategy)
4. The discount will be applied to the selected product line

### Checking Inventory

1. For cashiers with inventory access:
   - Go to **Inventory** > **Reporting** > **Inventory Report**
   - View stock levels
   - Filter by product, category, or location

### End of Day Procedures

1. Close the POS session:
   - Click "Close Session" button
   - Count cash and verify payments
   - Confirm session closing
2. The inventory is automatically updated based on sales


