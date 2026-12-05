# Ekjog — পুরো ব্যবসার app: কী কী করা যাবে আর কোন ধাপে

Dec 4, 2026 · @Md. Mizanur Rahman

Ekjog (একযোগ) — সবকিছু একযোগে, Everything. Connected. এক app-এ পুরো অনলাইন ব্যবসা: পণ্য, অর্ডার, দোকানে বিল, courier, website, বিজ্ঞাপনের আসল লাভ আর হিসাব। প্রথমে Niqabe নিজে ব্যবহার করবে, তারপর অন্য দোকানের কাছে subscription হিসেবে বিক্রি।

## এক নজরে

- **কার জন্য:** প্রথমে f-commerce ও retail দোকান; পরে wholesale, সেবা (lawyer, ডাক্তার), শিক্ষা।
- **কেন আমাদেরটা:** প্রতিটা বিজ্ঞাপনের আসল লাভ, Meta-তে শুধু আসল ক্রেতার সংকেত, ফেরতের ঝুঁকি বুঝে অগ্রিম, মডারেটরদের জন্য বানানো, বাংলায় AI।
- **কোথায়:** নতুন app শুরু থেকেই AWS-এ; এখনকার app.niqabe.com/ads যেমন আছে চলবে।
- **কীভাবে:** প্রতিটা ধাপের আগে spec → আপনার অনুমোদন → বানানো → পরীক্ষা।
- **কত দিন:** Niqabe-র রোজকার কাজ নতুন app-এ প্রায় ২-২.৫ মাসে; পুরো platform প্রায় ৬-৮ মাসে।

## আমাদের platform-গুলো

একজন মানুষের একটাই account চার জায়গায় চলবে: যে ক্রেতা, সে-ই চাইলে freelancer বা দোকানের মালিক হতে পারবেন। Marketplace বা website-এর অর্ডার সরাসরি দোকানের Desk-এ যাবে।

| Platform | কারা ব্যবহার করবে | কী করা যাবে | আমাদের আয় | কবে |
| --- | --- | --- | --- | --- |
| ১ · ব্যবসার app (Desk) | দোকানের মালিক ও টিম | অর্ডার, POS, স্টক, courier, হিসাব, বিজ্ঞাপনের আসল লাভ, inbox ও bot | deliver হওয়া অর্ডার প্রতি ফি বা মাসিক plan | ধাপ ০-৩, ৫ |
| ২ · Website ও landing page | দোকান আর তার customer | থিম বা নিজের মতো সাজানো, নিজের domain, checkout, tracking link, try-on | website ও domain-এর ফি, try-on credit | ধাপ ৪ |
| ৩ · Marketplace (Daraz-এর মতো) | সাধারণ ক্রেতা; যে দোকান publish চালু করবে | সব দোকানের পণ্য খোঁজা, এক cart থেকে অনেক দোকানে অর্ডার (দোকান ধরে ভাগ হয়ে), রিভিউ, tracking, ক্রেতার app | বিক্রিতে কমিশন, উপরে দেখানোর বিজ্ঞাপন | কয়েকশো দোকান হলে |
| ৪ · Freelance marketplace | যে কেউ (NID যাচাই করে), আর দোকান | কাজ পোস্ট, আবেদন, hire, rating; ভাড়াটে মডারেটর সরাসরি দোকানের inbox-এ; ছবি, ads, থিম ও template বিক্রি | কাজ ও বিক্রিতে কমিশন | ধাপ ৬-এর পর |

## কী কী থাকবে

| অংশ | মূল কাজ | ধাপ |
| --- | --- | --- |
| টিম ও branch | আলাদা login, ভূমিকা (মালিক, ম্যানেজার, মডারেটর, প্যাকার, ক্যাশিয়ার), একাধিক branch, কাজের লগ | ০ |
| পণ্য ও স্টক | catalog, সাইজ-রং, branch ধরে স্টক, supplier ও কেনা, barcode sticker | ১ |
| অর্ডার তোলা | মডারেটরের সহজ ঘর (ধরনের পাশে পিস ও টাকা), দরকারে পুরো ফর্ম, বাংলায় বলে বা chat paste করে অর্ডার | ২ |
| অর্ডার নিশ্চিতকরণ | অর্ডারের পর SMS বা WhatsApp; website-এর COD অর্ডারে ফোন OTP; call তালিকা (মডারেটর ফোন করে "নিশ্চিত" চাপবেন) বা স্বয়ংক্রিয় voice call (১ চাপলে নিশ্চিত); দোকান কোনটা চালু রাখবে বেছে নেবে | ২ |
| দোকানে বিল (POS) | scan করে বিল, নগদ-bKash-card মিলিয়ে, ইন্টারনেট ছাড়াও চলে | ২ |
| ফেরত ঠেকানো | fraud check, ফেরতের ঝুঁকি, ঝুঁকিপূর্ণ অর্ডারে অগ্রিম | ২ |
| Print ও packing | যার যে printer (A4, thermal, label), না থাকলে PDF; scan করে packing ও ফেরত | ২ |
| Courier | এক চাপে Pathao, Steadfast, RedX, Paperfly; অবস্থা নিজে থেকে; COD মেলানো | ২ |
| Customer-এর tracking link | অর্ডারের SMS-এ একটা লিংক; চাপলেই parcel কোথায় আছে (নিশ্চিত, packed, courier-এ, পথে, deliver), সাথে দোকানের ফোন ও WhatsApp | ২ |
| হিসাব | ক্যাশবুক, বাকি খাতা, খরচ-বেতন-কমিশন, VAT চালান, বিজ্ঞাপন ধরে আসল লাভ, সকালের WhatsApp সারাংশ | ৩ |
| Website ও landing page | থিম বা নিজের মতো সাজানো, নিজের domain, checkout popup, SEO-GEO; Innerly-র section (dynamic island, floating video, Watch & Buy, review carousel) | ৪ |
| Tracking | Pixel + server-এর Conversions API, ভালো Event Match Quality, GTM, GA4, Google Ads, TikTok; হাতে বসানোর ব্যবস্থাও | ৪ |
| Inbox ও bot | Messenger-WhatsApp-Instagram এক জায়গায়, chat-এর পাশে অর্ডার, ad ধরে পণ্য দেখানো bot, দরদাম হলে মডারেটরের কাছে | ৫ |
| Subscription | sign up, ট্রায়াল, বিল, white-label, API, সব ডেটা Excel-এ | ৬ |

## কোন ধাপে কী

প্রতিটা ধাপ শেষ হলেই Niqabe সেটা ব্যবহার শুরু করবে।

## যা আমাদের আলাদা করবে

Website, courier আর bKash এখন সবার আছে ([Pathao Commerce](https://futurestartup.com/?p=49007), [SeloraX](https://selorax.io/compare/selorax-vs-shopify), [DeshiCommerce](https://futurestartup.com/?p=45542), [Bitcommerz](https://bitcommerz.com/llms.txt)), তাই আমরা জিতব এগুলো দিয়ে:

1. **বিজ্ঞাপন ধরে আসল লাভ:** খরচ → অর্ডার → deliver → ফেরত → ঘরে আসা টাকা।
2. **Meta-তে শুধু আসল ক্রেতা:** deliver হলে Purchase, ফেরত বাদ; ad সত্যিকারের ক্রেতা খোঁজে।
3. **ফেরতের ঝুঁকি বুঝে অগ্রিম:** শুধু ঝুঁকির অর্ডারে bKash-এ delivery charge।
4. **মডারেটরদের জন্য বানানো:** নিজে থেকে কমিশন, কার অর্ডার কত deliver হলো।
5. **বাংলায় AI:** বলে বা chat paste করে অর্ডার, সকালের সারাংশ।
6. **Website না বদলেই শুরু:** এখনকার site বা Page রেখে হিসাব, courier আর tracking।

## দাম ও আয়

- **মূল ব্যবহার:** deliver হওয়া অর্ডার প্রতি ছোট ফি (ফেরত-বাতিলে টাকা নেই, মাসে সর্বোচ্চ সীমা), অথবা মাসিক plan; দোকান বাছবে। ১৪ দিন ফ্রি।
- **বাড়তি:** নিজের domain-সহ website, SMS-AI-try-on-এর credit, বেশি জায়গা।
- **সেবা:** website সাজিয়ে দেওয়া, app চালু করে দেওয়া, Meta ads চালানো (মাসিক ফি বা খরচের শতাংশ)।
- **কমিশন:** Partner marketplace-এর কাজ আর থিম বিক্রি থেকে।
- আসল দাম ঠিক হবে ধাপ ৬-এর আগে, খরচ আর প্রথম দোকানগুলোর মত দেখে।

## প্রযুক্তি ও নিরাপত্তা

- **ভাষা:** Laravel (PHP 8.4) + React ও TypeScript; ফোনে install করা যায়; পরে AI-এর ভারী কাজে Python।
- **Server:** AWS (প্রথমে Lightsail, পরে RDS, S3, ECS), Docker-এ সাজানো; code private GitHub-এ, Claude Code-এ বানানো।
- **ডেটা আলাদা:** প্রতিটা query-তে দোকানের পরিচয়, অন্য দোকানের ডেটা দেখা যায় না, তার স্বয়ংক্রিয় পরীক্ষা।
- **সুরক্ষা:** শক্ত password ও 2-step login, token encrypt, HTTPS, প্রতিদিন encrypted backup, কাজের লগ, customer-এর ফোন-ঠিকানা log-এ নয়।
- অন্য দোকান নেওয়ার আগে নিরাপত্তা পরীক্ষা বাধ্যতামূলক।

## পরে আসবে

- **অন্য ব্যবসা:** wholesale → appointment (lawyer, ডাক্তার) → শিক্ষা।
- **Try-on:** customer নিজের ছবি বা avatar-এ পোশাক পরিয়ে দেখবেন; ছবি encrypt, এক চাপে মোছা।
- **Marketplace ও Freelance marketplace:** উপরের "আমাদের platform-গুলো" অংশে বিস্তারিত।

## বানানোর সময় যে নিয়ম মানব

- **OTP বুঝে পাঠানো:** শুধু নতুন বা ঝুঁকির customer-কে; পুরনো ভালো customer সরাসরি অর্ডার করবেন। (ধাপ ২)
- **নিরাপদ tracking link:** আন্দাজ করা যায় না এমন link, পুরো ফোন-ঠিকানা দেখায় না, দোকানের লোগো ও রঙ, "আবার কিনুন" বোতাম। (ধাপ ২)
- **সাধারণ ফোন ও ধীর নেট:** কম দামি Android আর দুর্বল নেটেও দ্রুত চলবে; প্রতিটা ধাপের পরীক্ষায় মাপা হবে। (সব ধাপ)
- **সহজ শুরু:** প্রথমবারে ধাপে ধাপে সাজানো, Excel-Shopify-WooCommerce থেকে এক চাপে পণ্য আনা, বাংলায় ছোট ভিডিও গাইড। (ধাপ ১ ও ৬)
- **সবসময় চালু:** ২৪ ঘণ্টা নজরদারি ও error-এর খবর; নতুন কিছু আগে পরীক্ষার server-এ, তারপর আসল app-এ। (ধাপ ০ থেকে)
- **Notification:** স্টক কমলে, parcel আটকালে বা বড় অর্ডার এলে মালিক ও মডারেটরের ফোনে সাথে সাথে। (ধাপ ২)
- **Referral:** এক দোকান আরেকটাকে আনলে দুজনই এক মাস ফ্রি। (ধাপ ৬)
- **ব্যবসার কাগজপত্র:** কোম্পানি বা trade license, terms, privacy policy, refund-এর নিয়ম, subscription-এর merchant account। (ধাপ ৬-এর আগে)

## খোলা বিষয়

- [ ] App-এর নাম: Ekjog ঠিক হয়েছে; ekjog.com, .app, .online, .store কেনা হয়েছে। বাকি: social media-র নাম আর trademark
- [ ] AWS ও GitHub account খোলা, Claude Code চালু
- [ ] Meta app review, courier API, SMS gateway, bKash merchant-এ আগেভাগে আবেদন
- [ ] ধাপ ০-এর spec রিভিউ ও অনুমোদন

* [ ] কোম্পানি বা trade license, terms, privacy policy (ধাপ ৬-এর আগে)
