# Travelarii Calendar 2026

A **one-page HTML calendar** for Travelarii, ready to host online via **Firebase Hosting**.  
Visitors can view the calendar directly at:

https://travelarii-calendar.web.app

yaml
Copy code

---

## 📦 Project Structure

Calender-2026BIOZED/
├─ index.html # Main HTML calendar page
├─ firebase.json # Firebase Hosting configuration
└─ README.md # This file

yaml
Copy code

---

## ⚡ Quick Deploy

1. **Login to Firebase CLI**:

```bash
firebase login
Create firebase.json in your project folder:

json
Copy code
```
{
  "hosting": {
    "public": ".",
    "ignore": ["firebase.json","**/.*","**/node_modules/**"]
  }
}
```
Deploy your page:

bash
Copy code
```
firebase deploy --only hosting --project travelarii-calendar
```
Replace travelarii-calendar with your Firebase project ID.

After deployment, your calendar will be live at:

arduino
Copy code
```
https://travelarii-calendar.web.app
```
🔄 Updating Your Page
Whenever you make changes to index.html, deploy again:

bash
Copy code

```
firebase deploy --only hosting --travelarii-calendar

```
The live page will update automatically.

ℹ️ Notes
Perfect for a single HTML page.

You don’t need Firebase SDK unless you plan to use database, storage, or authentication.

Firebase Hosting provides HTTPS and fast global delivery automatically.

Made with ❤️ for Travelarii

yaml
Copy code

---

This is **all-in-one**: project info, folder structure, live URL, deploy instructions, update steps, and notes.  

If you want, I can also make a **super-minimal single-page version** that’s **just 20–25 lines**, perfect for GitHub main view.  

Do you want me to do that too?