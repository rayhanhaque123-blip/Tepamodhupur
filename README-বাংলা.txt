# Voter Information System (GitHub Pages / Android)

## চালু করার নিয়ম
1. ZIP extract করুন। `index.html`, `manifest.webmanifest`, `sw.js` GitHub repository-তে upload করুন।
2. Repository Settings → Pages → Deploy from branch → main/root নির্বাচন করুন।
3. Pages লিংক Chrome-এ খুলুন। JSON আপলোড বাটনে আপনার `.json` ফাইল নির্বাচন করুন।
4. Chrome menu → Add to Home screen/Install app দিয়ে Android-এ ইনস্টল করতে পারবেন।

## সুবিধা
- JSON ফাইল থেকে ডেটা লোড (array format; এই প্রকল্পের JSON field names সমর্থিত)
- টেবিল/শীট ভিউ, যেকোনো field দিয়ে সার্চ
- ওয়ার্ড ও পুরুষ/মহিলা ফিল্টার
- প্রতিটি রেকর্ডের ব্যক্তিগত মন্তব্য সংরক্ষণ ও পরে edit
- রেকর্ড কপি, plain-text share, PDF/print (Print dialog থেকে Save as PDF)
- PWA cache দিয়ে অফলাইনে অ্যাপ খোলা; JSON ফাইলটি প্রথমে ডিভাইস থেকে আপলোড করতে হবে

## গোপনীয়তা
JSON ডেটা কোনো সার্ভারে পাঠানো হয় না। মন্তব্য browser localStorage-এ থাকে। Browser data clear করলে মন্তব্য মুছে যেতে পারে। ব্যক্তিগত ভোটার তথ্য অন্য কারও সঙ্গে শেয়ার করার আগে অনুমতি ও প্রয়োজনীয়তা যাচাই করুন।

## নোট
একসাথে সর্বোচ্চ ১০০০ সারি দৃশ্যমান রাখা হয়েছে যাতে মোবাইল ব্রাউজার দ্রুত থাকে। ৩৪ হাজার+ ডেটা সার্চ ও ফিল্টার করে দেখুন; PDF-এ বর্তমানে ফিল্টার করা দৃশ্যমান ফল print হবে।
