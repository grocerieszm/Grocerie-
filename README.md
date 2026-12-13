# Grocerie store (customer website)

A standalone website. It contains nothing from the admin panel.

Without Firebase settings it runs in demo mode with sample products.

## Go live
1. Set up the Firebase project first by following the README in the **grocerie-admin** package (database, sign-in, security rules).
2. Paste the same Firebase web app settings into `firebase-config.js`.
3. Create a Hosting site for the store in the Firebase console, then in this folder run:

```
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy --only hosting
```

Customers can sign up and sign in from the store (Email/Password must be enabled in Firebase Authentication). In demo mode, accounts stay on the device and passwords are not checked.

Products you add in the admin site appear here straight away, and customers' likes are counted for the admin panel.
