KING STORE — FIREBASE INTEGRATION BUILD (পর্যায় ১)

চালানোর আগে:
1) Firebase Console > Project settings > Your apps থেকে Web App config নিন।
2) firebase-config.js ফাইলে apiKey, authDomain, projectId, messagingSenderId, appId বসান। Placeholder রেখে দিলে Firebase সংযুক্ত হবে না।
3) Authentication > Sign-in method-এ Email/Password Enabled থাকতে হবে।
4) Authentication > Users-এ তৈরি Admin account-এর Email/Password দিয়ে Admin panel-এ login করুন।
5) Cloud Firestore Rules-এ Firebase_Backend_Setup/firestore.rules-এর নিরাপদ নিয়ম Deploy করুন। Rules-এর Admin UID অবশ্যই নিজের Admin user UID-এর সঙ্গে মিলতে হবে।
6) index.html সরাসরি file:// দিয়ে না খুলে HTTPS hosting বা localhost server দিয়ে চালান; Firebase ES modules-এর জন্য এটি প্রয়োজন।

এই পর্যায়ে:
- Products Firestore `products` collection থেকে real-time load হয়।
- Admin login Firebase Authentication দিয়ে হয়; demo PIN সরানো হয়েছে।
- Admin product add/edit/delete Firestore-এ কাজ করে।
- Customer order Firestore `orders` collection-এ save হয় এবং WhatsApp-এ order details খোলে।
- Admin orders real-time দেখতে ও status pending/completed করতে পারে।
- Product image এখন external image URL; Firebase Storage ব্যবহার করা হয়নি।
- Cart স্থানীয় browser-এ থাকে।

Free plan:
- Firebase Storage enable/Blaze upgrade করা হয়নি।
- Firestore ও Authentication Spark free quota-এর মধ্যে ব্যবহার করুন। Quota অতিক্রম করলে service সীমিত/বন্ধ হতে পারে; খরচ এড়াতে Blaze-এ upgrade করবেন না।
- Hosting হিসেবে GitHub Pages-এর মতো static HTTPS hosting ব্যবহার করা যেতে পারে।

নিরাপত্তা:
- Firebase web config frontend-এ থাকা স্বাভাবিক; Firestore Rules access control করে।
- Admin password, OTP, service-account JSON/private key কখনো source code বা chat-এ দেবেন না।
- Public order create rule spam ঠেকায় না; public launch-এর আগে App Check/abuse protection বিবেচনা করুন।
