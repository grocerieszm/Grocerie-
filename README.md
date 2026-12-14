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

## Update: cart, service fee, orders

- Remove goods from the cart: tap Cart in the header (or use the − / + on each card).
- Service fee: 1–3 items K5, 4–8 K10, 9–10 K15, 11+ K20. Any good above 1 kg or 1 litre makes it at least K15.
- When an order is placed it is saved to the `orders` collection (shows in the admin Orders tab) and the customer gets a "Send your order on WhatsApp" button for 0958167213. WhatsApp needs the customer to tap Send.
- To update GitHub: upload only `index.html`. Keep your own `firebase-config.js`.
- Publish the new `firestore.rules` in Firebase (Firestore > Rules > Publish).
