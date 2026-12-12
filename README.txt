LIFE RESET ANDROID TRACKER

এই প্যাকেজটি একটি Offline-first Progressive Web App (PWA)।

Android-এ ইনস্টল করার নিয়ম:
1. ZIP ফাইল Extract করো।
2. index.html, manifest.webmanifest এবং sw.js একই ফোল্ডারে রাখো।
3. PWA install করার জন্য HTTPS-সহ একটি static host-এ ফাইলগুলো প্রকাশ করতে হবে (যেমন GitHub Pages)।
4. Android Chrome দিয়ে প্রকাশিত ওয়েব ঠিকানা খোলো।
5. Chrome menu (⋮) > Install app / Add to Home screen নির্বাচন করো।

গুরুত্বপূর্ণ:
- শুধু index.html ফাইল সরাসরি খুললে ট্র্যাকার চলবে, কিন্তু PWA install/offline service worker সুবিধা নাও পাওয়া যেতে পারে।
- তথ্য একই ফোনের একই browser/site storage-এ থাকে।
- নিয়মিত Settings > Backup ডাউনলোড করো।
- ফোন বদলালে নতুন ফোনে অ্যাপ খুলে Restore করো।
- এটি APK নয়; এটি ইনস্টলযোগ্য PWA প্যাকেজ। Android APK-তে রূপান্তরের জন্য আলাদা build/signing ধাপ দরকার।
