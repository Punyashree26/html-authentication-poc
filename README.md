# HTML Authentication System POC

This project is a simple HTML-based authentication system created as a Proof of Concept (POC).

## Pages Included

### 1. Login Page
The Login Page allows existing users to enter their username and password.

Features:
- Login button redirects to the Dashboard page
- **Forgot Password?** link for password recovery
- **Create a New Account** link for new users

---

### 2. Registration Page
The Registration Page allows new users to create an account.

Users can enter:
- Name
- Email ID
- Phone Number
- Password
- Confirm Password

After clicking **Register**, the user is redirected to the Login page.

Includes:
- **I already have an account** link to return to Login

---

### 3. Forgot Password Page
This page helps users recover their account.

Users can:
- Enter their registered email ID
- Click **Send Password Reset Link**

After submission, the user is redirected to the Login page.

---

### 4. Reset Password Page
This page allows users to set a new password.

Fields included:
- New Password
- Confirm Password

After clicking **Update Password**, the user is redirected to the Login page.

---

### 5. Dashboard Page
The Dashboard is displayed after successful login.

It shows:
- **"Welcome to My Dashboard"** message
- Logout option that redirects back to the Login page

---

## Technology Used
- HTML only

---

## Notes
- No CSS used
- No JavaScript used
- Navigation is implemented using anchor links (`href`) and form actions

---

## Project Purpose
This project demonstrates the basic flow of an authentication system using static HTML pages.

---

## Author
Punya Shree