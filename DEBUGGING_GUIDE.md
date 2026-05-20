# Tour Booking System - 422 Error Debugging Guide

## Understanding the 422 Error

A **422 Unprocessable Entity** error typically means the server understands the content type and syntax of the request, but the data fails validation. In Flask, this often comes from:
1. **Marshmallow/WTForms validation** (if used)
2. **Database constraint violations**
3. **Custom validation logic**

Looking at your `bookings.py` route, the code manually validates data and returns 400 errors, not 422. This suggests the 422 might be coming from:
- **Flask request parsing** (Content-Type issues)
- **Database-level constraints** (foreign key, enum, etc.)
- **SQLAlchemy validation**

---

## Step 1: Complete Pre-Flight Checklist

### ✅ 1.1 Folder Structure Verification
Your project structure should look like this:
```
tour-booking-system-master/
├── backend/
│   ├── .env (NEWLY CREATED)
│   ├── app.py
│   ├── config.py
│   ├── models.py
│   ├── init_demo_data.py
│   ├── simple_app.py
│   ├── instance/
│   │   └── tour_booking.db (SQLite database)
│   └── routes/
│       ├── __init__.py (NEWLY CREATED)
│       ├── auth.py
│       ├── tours.py
│       ├── bookings.py
│       ├── payments.py
│       ├── reviews.py
│       ├── wishlist.py
│       └── admin.py
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── tours.html
│   ├── tour-details.html
│   ├── bookings.html
│   ├── payment.html
│   ├── wishlist.html
│   ├── admin-dashboard.html
│   ├── agent-dashboard.html
│   ├── css/
│   └── js/
├── requirements.txt
├── run.py
└── start.bat
```

### ✅ 1.2 Python Environment Setup

```bash
# Navigate to project directory
cd "d:\MCA\SEM 2\tour-booking-system-master\tour-booking-system-master"

# Create virtual environment (if not already done)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### ✅ 1.3 Database Verification

The project uses **SQLite** by default (see `config.py`):
```python
SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL') or 'sqlite:///tour_booking.db'
```

The database file should be at: `backend/instance/tour_booking.db`

**If the database file is missing or corrupted:**
```bash
# Delete existing database to force recreation
del backend\instance\tour_booking.db

# Start the app - it will auto-create tables and demo data
cd backend
python app.py
```

---

## Step 2: .env File Setup

The `.env` file has been created at `backend/.env` with default values:
```env
SECRET_KEY=your-super-secret-key-change-this-in-production
JWT_SECRET_KEY=jwt-secret-key-change-this-too
DATABASE_URL=sqlite:///tour_booking.db
```

**For MySQL with XAMPP** (if you want to use MySQL instead of SQLite):
1. Start XAMPP MySQL
2. Open phpMyAdmin
3. Create a new database: `tour_booking`
4. Update `backend/.env`:
```env
DATABASE_URL=mysql://root:@localhost/tour_booking
```

---

## Step 3: SQL Queries for Database Verification

If using **MySQL** with XAMPP/phpMyAdmin, run these queries:

### Check if tables exist:
```sql
SHOW TABLES;
```

Expected tables: `users`, `tours`, `bookings`, `payments`, `reviews`, `wishlists`

### Check users table structure:
```sql
DESCRIBE users;
```

### Check tours table structure:
```sql
DESCRIBE tours;
```

### Check bookings table structure:
```sql
DESCRIBE bookings;
```

### Check for demo data:
```sql
-- Check users
SELECT id, uuid, email, first_name, last_name, role, is_active FROM users;

-- Check tours
SELECT id, uuid, title, location, price_per_person, available_slots, total_slots, is_active, tour_date FROM tours;

-- Check existing bookings
SELECT id, uuid, traveler_id, tour_id, seats_booked, total_amount, booking_status, booking_date FROM bookings;
```

### Reset database (if needed):
```sql
-- Drop all tables (CAREFUL - this deletes all data!)
SET FOREIGN_KEY_CHECKS = 0;
DROP TABLE IF EXISTS reviews;
DROP TABLE IF EXISTS payments;
DROP TABLE IF EXISTS wishlists;
DROP TABLE IF EXISTS bookings;
DROP TABLE IF EXISTS tours;
DROP TABLE IF EXISTS users;
SET FOREIGN_KEY_CHECKS = 1;
```

---

## Step 4: Debug Statements Added

I've added comprehensive debug statements to `backend/routes/bookings.py`. When you make a booking request, you'll see output like:

```
============================================================
DEBUG: Booking request received
============================================================
DEBUG: Current user ID: 1
DEBUG: Request data: {'tour_id': 'abc-123-def', 'seats': 2}
DEBUG: Content-Type: application/json
DEBUG: tour_id=abc-123-def, seats=2
DEBUG: Found tour: <Tour object>
DEBUG: Tour details - id=1, uuid=abc-123-def, title=Bali Adventure, is_active=True, available_slots=25
DEBUG: Total amount: 1799.98
DEBUG: Creating booking object...
DEBUG: Booking object created: traveler_id=1, tour_id=1
DEBUG: Updated available slots: 23
DEBUG: Adding to session...
DEBUG: Committing to database...
DEBUG: Booking created successfully with UUID: xyz-789-uvw
```

---

## Step 5: How to Run and Test

### 5.1 Start the Backend Server

```bash
# Navigate to backend directory
cd "d:\MCA\SEM 2\tour-booking-system-master\tour-booking-system-master\backend"

# Run the Flask app
python app.py
```

The server should start on `http://localhost:5000`

### 5.2 Test the Booking Endpoint with curl

First, login to get a token:
```bash
curl -X POST http://localhost:5000/api/auth/login ^
  -H "Content-Type: application/json" ^
  -d "{\"email\":\"traveler@demo.com\",\"password\":\"traveler123\"}"
```

Save the `access_token` from the response.

Then, get a tour ID:
```bash
curl http://localhost:5000/api/tours
```

Finally, make a booking:
```bash
curl -X POST http://localhost:5000/api/bookings ^
  -H "Content-Type: application/json" ^
  -H "Authorization: Bearer YOUR_TOKEN_HERE" ^
  -d "{\"tour_id\":\"TOUR_UUID_HERE\",\"seats\":1}"
```

### 5.3 Test via Browser/Frontend

1. Open `http://localhost:5000` in your browser
2. Login as traveler: `traveler@demo.com` / `traveler123`
3. Browse tours and try to book one
4. Watch the terminal/console for debug output

---

## Step 6: Most Common Reasons for 422 Error

### 6.1 Missing or Corrupted Database
**Solution**: Delete `backend/instance/tour_booking.db` and restart the app.

### 6.2 Missing .env File
**Solution**: Created at `backend/.env` with default values.

### 6.3 Missing routes/__init__.py
**Solution**: Created empty `backend/routes/__init__.py`.

### 6.4 User Role Issue
The booking endpoint requires `role_required(['traveler'])`. If your user doesn't have the 'traveler' role, you'll get a 403 error (not 422).

**Check user role**:
```sql
SELECT id, email, role FROM users WHERE email = 'your@email.com';
```

### 6.5 Tour UUID Mismatch
The frontend sends `tour_id` which should be the tour's UUID (not the integer ID).

**Get tour UUIDs**:
```sql
SELECT id, uuid, title FROM tours;
```

### 6.6 Tour Not Active or No Available Slots
```sql
SELECT id, uuid, title, is_active, available_slots, total_slots FROM tours;
```

### 6.7 Database Enum Constraint
MySQL enum fields are strict. The `booking_status` must be one of: `'pending'`, `'confirmed'`, `'cancelled'`, `'completed'`.

### 6.8 Foreign Key Constraint
The `traveler_id` and `tour_id` must reference existing records.

---

## Step 7: Quick Fix Checklist

Run these commands in order:

```bash
# 1. Navigate to project
cd "d:\MCA\SEM 2\tour-booking-system-master\tour-booking-system-master"

# 2. Activate virtual environment
venv\Scripts\activate

# 3. Delete old database (if using SQLite)
del backend\instance\tour_booking.db

# 4. Start the backend
cd backend
python app.py
```

Then:
1. Login as `traveler@demo.com` / `traveler123`
2. Try booking a tour
3. Check the terminal for debug output

---

## Step 8: If Using MySQL with XAMPP

1. **Start XAMPP**: Apache and MySQL
2. **Create database in phpMyAdmin**:
   - Go to `http://localhost/phpmyadmin`
   - Click "New" → Database name: `tour_booking` → Create
3. **Update backend/.env**:
   ```env
   DATABASE_URL=mysql://root:@localhost/tour_booking
   ```
4. **Restart the Flask app**
5. **Tables will be auto-created**

---

## Troubleshooting Commands

### Check if Flask is running:
```bash
netstat -an | findstr :5000
```

### Test API directly:
```bash
# Test login
curl -X POST http://localhost:5000/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"traveler@demo.com\",\"password\":\"traveler123\"}"

# Test tours list
curl http://localhost:5000/api/tours

# Test booking (replace TOKEN and TOUR_UUID)
curl -X POST http://localhost:5000/api/bookings -H "Content-Type: application/json" -H "Authorization: Bearer TOKEN" -d "{\"tour_id\":\"TOUR_UUID\",\"seats\":1}"
```

### View database (SQLite):
```bash
# Install sqlite3 if not available
# Then:
sqlite3 backend\instance\tour_booking.db

# In sqlite3:
.tables
SELECT * FROM users;
SELECT * FROM tours;
```

---

## Summary

The 422 error is most likely caused by:
1. **Missing .env file** → Now created at `backend/.env`
2. **Missing routes/__init__.py** → Now created
3. **Corrupted/missing database** → Delete and restart
4. **Database schema mismatch** → Auto-recreated on startup

After following this guide, the booking should work. If you still see 422 errors, check the terminal output for the debug statements I added - they will show exactly where the request is failing.