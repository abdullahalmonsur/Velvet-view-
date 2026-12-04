# VelvetView — Manual Google AdSense সেটআপ (বাংলা)

এই প্রজেক্টে Public Website-এ দুটি Manual Responsive Display Ad placement রাখা হয়েছে:

1. **Homepage Banner:** ভিডিও তালিকার উপরে।
2. **Below Videos:** ভিডিও তালিকার নিচে।

Admin Panel-এ AdSense script বা বিজ্ঞাপনের জায়গা নেই। ভিডিও Player-এর ভেতরে বা Play button-এর পাশে কোনো বিজ্ঞাপন দেওয়া হয়নি।

## শুরু করার আগে

- Google AdSense-এ সাইট যোগ করে Google-এর review/approval সম্পন্ন করুন।
- AdSense account-এ site status `Ready` না হওয়া পর্যন্ত বিজ্ঞাপন নাও দেখাতে পারে।
- AdSense-এর নিয়ম অনুযায়ী নিজে বিজ্ঞাপনে ক্লিক করবেন না, কাউকে ক্লিক করতে বলবেন না এবং বিজ্ঞাপনকে ভিডিও/নেভিগেশন বাটনের মতো দেখাবেন না।

## দুটি Display Ad unit তৈরি করুন

1. https://www.google.com/adsense/ এ লগইন করুন।
2. **Ads → By ad unit → Display ads** খুলুন।
3. প্রথমটির নাম দিন `VelvetView Homepage` এবং **Responsive** নির্বাচন করে তৈরি করুন।
4. দ্বিতীয়টির নাম দিন `VelvetView Below Videos` এবং একইভাবে Responsive Display ad unit তৈরি করুন।
5. প্রতিটি Ad unit-এর `Get code` থেকে নিজের Publisher ID (`ca-pub-...`) এবং Ad slot-এর সংখ্যাটি কপি করুন।

## config.js আপডেট করুন

GitHub Repository-এর root-এ `config.js` খুলে `ads` অংশে নিজের ID বসান:

```js
ads: {
  enabled: true,
  publisherId: "ca-pub-তোমার-আসল-publisher-id",
  slots: {
    homepage: "প্রথম-ad-unit-এর-সংখ্যা",
    belowVideos: "দ্বিতীয়-ad-unit-এর-সংখ্যা"
  }
}
```

এখানে উদাহরণ বা বাংলা লেখা রেখে দেবেন না। নিজের আসল ID বসাবেন। বাকি Supabase URL ও Publishable Key মুছবেন বা পরিবর্তন করবেন না। ফাইল Save/Commit করলে GitHub Pages নতুন কোড প্রকাশ করবে।

## ads.txt (AdSense চাইলে)

AdSense-এর Sites পেজে ads.txt নির্দেশনা দেখালে Repository-এর root-এ `ads.txt` নামে নতুন ফাইল তৈরি করুন এবং AdSense অ্যাকাউন্টে দেওয়া সঠিক লাইনটি বসান। সাধারণ উদাহরণ:

```text
google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0
```

উদাহরণের Publisher ID নিজেরটি দিয়ে বদলাবেন। `ads.txt.example` ফাইলটি শুধু নমুনা; সেটিকে সরাসরি `ads.txt` নামে প্রকাশ করবেন না।

## বিজ্ঞাপন না দেখালে

- AdSense account ও Site status `Ready` কিনা দেখুন।
- `publisherId` অবশ্যই `ca-pub-` দিয়ে শুরু এবং নিজের আসল ID হতে হবে।
- `homepage` ও `belowVideos`-এ AdSense-এর আসল numeric slot ID দিন।
- Browser ad blocker বন্ধ করে পরীক্ষা করুন; বিজ্ঞাপন সব সময়/সব ভিজিটরে দেখাবে এমন নিশ্চয়তা নেই।
- AdSense review/ads.txt update হতে সময় লাগতে পারে।

Google-এর নির্দেশনা:
- Display ad unit: https://support.google.com/adsense/answer/9274025
- Manual ad setup: https://support.google.com/adsense/answer/7037624
- Ad placement policy: https://support.google.com/adsense/answer/1346295
- ads.txt: https://support.google.com/adsense/answer/12171612
