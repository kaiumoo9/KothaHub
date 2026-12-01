# KothaHub Android App

## গিটহাব থেকে সরাসরি ফোনে ইনস্টল করার নিয়ম (Direct Phone Install from GitHub)

1. প্রজেক্টটি **GitHub**-এ পুশ করুন (AI Studio-এর **Push to GitHub** বাটন থেকে সরাসরি পুশ করতে পারেন)।
2. পুশ করার পর GitHub রিপোজিটরির **Actions** ট্যাবে গেলে **Build KothaHub APK** অটোমেটিক চলতে দেখবেন (২–৩ মিনিট সময় লাগবে)।
3. বিল্ড শেষ হলে আপনার GitHub রিপোজিটরির **Releases** সেকশনে (ডানদিকে **Releases → Latest**) যান, অথবা ফোনের ব্রাউজার থেকে এই লিংকে যান:
   `https://github.com/<YOUR_USERNAME>/<YOUR_REPO>/releases/latest/download/KothaHub.apk`
4. **`KothaHub.apk`** ডাউনলোড করে ফাইলটিতে ট্যাপ করুন এবং **Install** দিন (প্রথমবার চাইলে **Allow from this source** অন করুন)।

### ম্যানুয়ালি নতুন বিল্ড চালাতে চাইলে
GitHub-এ **Actions → Build KothaHub APK → Run workflow** চাপলে সাথে সাথেই নতুন APK তৈরি হয়ে **Releases**-এ আপডেট হয়ে যাবে।
