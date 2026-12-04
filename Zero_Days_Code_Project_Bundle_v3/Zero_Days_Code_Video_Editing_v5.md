# Zero Days Code — ভিডিও এডিটিং V5

## চরিত্র ও দৃশ্য দিয়ে ব্যাখ্যা করবে ভিডিও

ভিডিও এডিটিং প্রজেক্ট • সংস্করণ ৫.০ • ১২ নভেম্বর ২০২৬

তৈরি ভয়েসওভার থেকে পূর্ণ **নিজস্ব ২ডি ইলাস্ট্রেটেড এক্সপ্লেইনার ভিডিও** বানাও। স্ক্রিপ্টের অর্থ অনুযায়ী চরিত্র, বস্তু, ল্যাপটপ, ঘর, ক্লাসরুম বা যন্ত্র **নতুন করে জেনেরিক/কাল্পনিক ডিজাইন** করো। মানুষ যেখানে কাজ করে সেখানে মানুষকে দেখাও; যন্ত্রের প্রক্রিয়ায় সঠিক কাটঅ্যাওয়ে বা ডায়াগ্রাম দেখাও। প্রতিটি দৃশ্য কথার অর্থকে দৃশ্যমান করবে।

**V5 স্থায়ী ইনপুট নীতি:** ব্যবহারকারী **কোনো ব্যক্তিগত ছবি, মুখ/চশমা/পোশাক, ল্যাপটপ/রুম/বস্তুর ছবি, রেফারেন্স ইমেজ, স্যাম্পল বা ডেমো ভিডিও দেবেন না**। এসব ফাইল চাইবে না; না থাকায় কাজ থামাবে না বা likeness verification চালাবে না। ডিজাইনের ভিত্তি হবে **(১) ভিডিওর স্ক্রিপ্ট/ভয়েসওভার, (২) `Zero_Days_Code_Claude_Skill_FINAL.zip`-এর প্রযোজ্য production rules, (৩) `NotoSansBengali-v3.011.zip` এবং (৪) `Zero_Days_Code_Sound_Effects_15_Only.zip`**। এই তিন ZIP-ই নির্দিষ্ট ক্রিয়েটিভ অ্যাসেট/স্কিল-প্যাক।

**সফল ডেলিভারি** অডিওসহ পূর্ণ দৈর্ঘ্যের যাচাইকৃত MP4 এবং সেই MP4-সহ ZIP। শুধু কোড, স্থির ছবি বা নিজে রেন্ডার করার নির্দেশ দিয়ে কাজ শেষ বলা যাবে না।

### ডেমো ছাড়াই নিজস্ব ভিজ্যুয়াল স্টাইল

কোনো বাহ্যিক ডেমো ভিডিও পরীক্ষা/অনুকরণ করার ধাপ নেই। Claude Skill-এর `references/art-direction.md`, `assets/style-tokens.json`, `references/storyboard.md`-এ লেখা **সাধারণ নকশা নীতি** ব্যবহার করো—পরিষ্কার warm 2D illustration, দৃশ্যমান পূর্ণ চরিত্র, অভিব্যক্তি, প্রয়োজনীয় wide/medium/close-up, অর্থপূর্ণ object insert ও নির্ভুল diagram। Skill-এর উদাহরণে পুরোনো ডেমোর পর্যবেক্ষণকে **এবারকার ইনপুট বা যাচাই করা ভিডিও** মনে করবে না।

বিষয় অনুযায়ী নিজস্ব পরিবেশ বেছে নাও। কেবল নকশা নির্দেশনা থেকে নতুন character/prop/environment sheet বানাবে; কোনো পূর্বনির্ধারিত ব্যবহারকারীর মুখ, ঘর, ব্যক্তিগত জিনিস বা অন্য কনটেন্ট ক্রিয়েটরের চরিত্র অনুকরণ করবে না।

### পুরোনো নিয়মের পরিবর্তন

শুধু আইকন-মানুষ, হাত-পা নাড়ানো নিষেধ, প্রায় কালো ডিফল্ট এবং সবকিছু সারাক্ষণ বাউন্স করার নিয়ম বাদ। পূর্ণ চরিত্র, প্রয়োজনীয় অঙ্গভঙ্গি, অভিব্যক্তি ও উদ্দেশ্যপূর্ণ ক্যামেরা ব্যবহার করো। এই সংশোধিত নিয়মই পুরোনো নথির ওই অংশগুলো প্রতিস্থাপন করে।

**নিয়মের অগ্রাধিকার:** ব্যবহারকারীর সর্বশেষ নির্দেশ → এই V5 editing নথি → V5 script নথি → Claude Skill-এর সামঞ্জস্যপূর্ণ অংশ। Skill-এর `SKILL.md`-এ `Inspect reference frames`, `Claude execution and reference preflight`, user-photo workflow বা `references/personal-photo-references.md`-এ ছবি/PDF চাইতে বলা থাকলেও **এই প্রজেক্টে তা প্রযোজ্য নয়**। সেই ধাপগুলো **skip / not applicable**; নতুন 2D চরিত্রের consistency যাচাই **অবশ্যই** থাকবে।

## ইনপুট ও অর্থ মেলানোর ধাপ

### কাজের শুরু

`Zero_Days_Code_Claude_Skill_FINAL.zip` থেকে `diagram-explainer-style/SKILL.md` ও **প্রযোজ্য** `references/` পড়ো। কাজের আগে `Zero_Days_Code_Script_Project_v5.md`, অনুমোদিত ভয়েসওভার এবং এই এডিটিং নথি মিলিয়ে নাও। আগের `PROGRESS.md` থাকলে শেষ বৈধ checkpoint থেকে চালাও। **পূর্ণ অডিওসহ ভিডিওর জন্য ভয়েসওভার অডিও প্রয়োজন**—অনুমোদিত অডিও থাকলে সেটিই অপরিবর্তিত ব্যবহার করো; না থাকলে কেবল ভয়েসওভার অডিও চাও। ব্যক্তিগত ছবি, ল্যাপটপ/রুমের ছবি, ডেমো/রেফারেন্স ভিডিও বা visual PDF চাওয়ার কোনো প্রয়োজন নেই। SRT ঐচ্ছিক। Font **Noto Sans Bengali lock**; SFX-এর অনুমোদিত ১৫টিই প্রাসঙ্গিক ঘটনায় ব্যবহারযোগ্য। ডিফল্ট ৯:১৬, ১০৮০×১৯২০, ৩০ fps; ১৬:৯ চাইলে ১৯২০×১০৮০ নতুন composition করো।

**ফাইল preflight:** তিনটি প্যাক **স্বতন্ত্র**—`Zero_Days_Code_Claude_Skill_FINAL.zip`, `NotoSansBengali-v3.011.zip`, `Zero_Days_Code_Sound_Effects_15_Only.zip`। ZIP-এর নাম জানা মানেই তার ভেতরের actual media renderer-এ পাওয়া গেছে—এমন নয়। প্রতিটি ZIP নিরাপদে খুলে সঠিক path, file type ও binary readability যাচাই করো। Font পাওয়া/লোড না হলে font gate blocked; SFX না পাওয়া গেলে voice-only; voiceover না পেলে final MP4 করা যাবে না।

### শব্দ থেকে সরাসরি আইকন বেছে নেবে না

পুরো বাক্যের অর্থ বোঝো। গুরুত্বপূর্ণ শব্দের তালিকায় মূল শব্দ, উদ্দেশ্য, দৃশ্যে কী থাকবে, কী থাকা ভুল এবং নিশ্চিত হওয়ার প্রমাণ রাখো। ল্যাব মানে পরিবেশ; ল্যাপটপ মানে ডিভাইস। একটির জায়গায় অন্যটি বসাবে না।

SRT ভুল হলে অডিও ও প্রসঙ্গ দিয়ে যাচাই করো। মূল SRT রেখে সংশোধিত কপি এবং সময়সহ পরিবর্তনের তালিকা দাও। অর্থ বদলে যায় এমন সন্দেহ থাকলে একবার নির্দিষ্ট প্রশ্ন করো; ভুল ছবি এঁকে পরে নোট দিয়ে দায় শেষ করবে না।

### প্রতি দৃশ্যের বোর্ড

| বিভাগ | যা লিখবে |
| --- | --- |
| কথা ও সময় | অডিওর নির্দিষ্ট বাক্য, শুরু/শেষ, মূল অর্থ ও cue; SRT অনুমান হলে তা চিহ্নিত। |
| মানুষ ও জগৎ | কে, কোথায়, কোন বস্তু, পোশাক/মুখের পরিচয়। |
| কাজ ও ফল | কী করে এবং দৃশ্যে কী বদলায়। |
| উপস্থাপনা | ওয়াইড/মিডিয়াম/ক্লোজআপ, অভিব্যক্তি, আলো, ক্যাপশন। |
| যাচাই | ভুল বিকল্প, অজানা তথ্য, নিজে-তৈরি `asset_id`, অনুমোদিত SFX filename + cue time, উৎস ও প্রমাণ; কোনো user-photo/reference-video field নয়। |

এই বোর্ড মিলিয়ে তারপর কোড লেখো। দৃশ্য সুন্দর হলেও কথার অর্থ ভুল হলে সেটি গ্রহণযোগ্য নয়।

## মানুষ, পরিবেশ ও অ্যাসেট

### চরিত্রের মান

মুখ, চোখ, ভ্রু, নাক, মুখের ভঙ্গি, চুল, পোশাক ও হাতসহ চেনা পূর্ণ মানুষ আঁকো। একই চরিত্রের চেহারা, জামা, উচ্চতা ও ব্যবহৃত হাত ধারাবাহিক রাখো। গুরুত্বপূর্ণ চরিত্রের প্রয়োজনমতো ২–৪টি ভঙ্গি/অভিব্যক্তি বানাও। প্রধান মানুষকে ডট, স্টিক ফিগার বা ছোট প্রোফাইল আইকন দিয়ে প্রতিস্থাপন করবে না।

হাত বাড়ালে সংশ্লিষ্ট বস্তুতে পৌঁছাবে; ধরলে বস্তু হাতে থাকবে; পা মেঝেতে থাকবে। কেবল মানুষটিকে ওপরে-নিচে দোলানোকে অভিনয় ধরবে না। সূক্ষ্ম মাথা ঘোরানো, চোখের দৃষ্টি, ভ্রুর পরিবর্তন ও হাতের ইশারায় বক্তব্য বোঝাও।

### পরিবেশের মান

দৃশ্য অনুযায়ী সামনের, মাঝের ও পেছনের স্তর রাখো। ঘরে মেঝে, দেয়াল, দরজা/জানালা ও প্রাসঙ্গিক আসবাব; ল্যাবে বেঞ্চ, যন্ত্র ও কাজের প্রসঙ্গ। বিষয় না চাইলে চায়ের দোকান বা শহর জোর করে বসাবে না। বড় পরিবেশের ভেতরে চরিত্রকে দৃশ্যমান রাখো।

### কীভাবে অ্যাসেট তৈরি করবে

- **SVG/ভেক্টর:** মাথা, মুখ, হাত ও শরীরের আলাদা অংশ বানিয়ে প্রয়োজনীয় pivot-এ নড়াও। একই আঁকার ভাষা বজায় রাখো।
- **ইমেজ জেনারেশন:** সুবিধা থাকলে স্ক্রিপ্ট-অনুযায়ী **একটি নতুন fictional character sheet** প্রথমে তৈরি করো; পরে সেটিকেই আভ্যন্তরীণ ডিজাইন ভিত্তি ধরে pose ও পরিবেশের consistency রাখো। এখানে `character sheet` ব্যবহারকারীর দেওয়া কোনো রেফারেন্স ছবি নয়। আলাদা স্তরে অ্যানিমেট করো; স্থির ছবি নিজে থেকেই চলমান চরিত্র নয়।
- **নির্ভুল লেখা:** কোড, সংখ্যা, ক্যাপশন, ব্র্যান্ড ও ডায়াগ্রাম আলাদা editable স্তরে বসাও। AI-আঁকা ছবির লেখা বা সূত্রের ওপর নির্ভর করবে না।

প্রথমে **নিজে তৈরি** তিনটি QA ফ্রেম ও ৬–১০ সেকেন্ডের **internal moving test** রেন্ডার করো। এটি ব্যবহারকারীর দেওয়ার কথা থাকা কোনো “ডেমো ভিডিও” নয়; এডিটরের নিজস্ব প্রযুক্তিগত মান যাচাই। হাত, মুখ, পরিবেশ বা দৃশ্যের মান খারাপ হলে মূল ভিডিও বানানোর আগেই ঠিক করো।

## রং, ব্র্যান্ডিং ও নিরাপদ জায়গা

### ডিফল্ট রং

`#F3EBDD` · `#2F6862` · `#C96742` · `#FFFBF3`

হালকা আইভরি পরিবেশ, গাঢ় টিল, সংযত টেরাকোটা ও পেপার-সাদা ক্যাপশন ব্যবহার করো। `#293735` ink, `#D9C9A7` sand এবং `#8EA38C` sage সহ skill-এর `assets/style-tokens.json` ও `references/art-direction.md`-কে শুরুর মান ধরো; এগুলো প্রজেক্টের নিজস্ব প্রস্তাবিত default; কোনো ডেমো ভিডিও থেকে পরিমাপ করা নয়। রাত্রি, বিপদ বা গল্পের প্রয়োজন ছাড়া ডার্ক ব্যাকগ্রাউন্ড নয়। অন্ধকার দৃশ্যেও মুখ ও কাজ পরিষ্কার থাকবে।

### স্থায়ী ওপরের নাম

ডিফল্ট ব্র্যান্ড টেক্সট **Zero Days Code** হুবহু লিখবে। এটি **editable টাইপোগ্রাফিক লেখা**; ব্যবহারকারী আলাদা করে না চাইলে কোনো চ্যানেল লোগো, ছবির watermark বা ID-card illustration বসাবে না। ওপরের মাঝখানে ছোট গোল-কোণার হালকা pill-এ গাঢ় লেখা। প্রথম ফ্রেম থেকে শেষ hold, সব transition-এ থাকবে। ক্যামেরার zoom, আলো, blur বা fade যেন এই লেখায় প্রভাব না ফেলে। যদি ব্যবহারকারীর সর্বশেষ স্পষ্ট অনুরোধে ব্র্যান্ড লেখা বাদ দিতে বলা হয়, সেটি এই ডিফল্টকে অতিক্রম করবে; পরিবর্তনটি project notes-এ লিখবে।

| প্রস্তাবিত শুরু-মাপ | ৯:১৬ | ১৬:৯ |
| --- | --- | --- |
| ক্যানভাস | ১০৮০×১৯২০ | ১৯২০×১০৮০ |
| ব্র্যান্ডের ওপরের দূরত্ব | প্রায় ৭৪ px | প্রায় ৪০ px |
| ব্র্যান্ড ফন্ট | ৩৪–৩৮ px | ২৮–৩২ px |
| ক্যাপশন ফন্ট | ৪৬–৫৬ px | ৩৬–৪৪ px |
| ক্যাপশনের অঞ্চল | y ≈ ১৪৮০–১৬৮০ | y ≈ ৮৬৫–৯৯০ |

মাপগুলো প্রথম রেন্ডারের শুরু-মান। দুই লাইনে লেখা মাপে মিলিয়ে বসাও; মুখ বা সক্রিয় হাত ঢেকো না। পোর্ট্রেটে একদম নিচের ২০০–২৪০ px ও ডান পাশের UI-ঝুঁকি এড়িয়ে গুরুত্বপূর্ণ বিষয় রাখো। সব অ্যাপের UI একই নয়, তাই মোবাইল আকারে পরীক্ষা করো।

## অ্যানিমেশন, ক্যামেরা ও শব্দ

### ঘটনার সঙ্গে ক্যামেরা বদলাও

প্রথমে কোথায় কী হচ্ছে বোঝানোর ওয়াইড শট; কাজে মিডিয়াম; প্রতিক্রিয়ায় মুখের ক্লোজআপ; প্রয়োজনীয় প্রমাণে বস্তুর ইনসার্ট। একই পরিবেশে ধারাবাহিকতা রেখো। ফ্রেম বদলানোর কারণ থাকবে; প্রতিটি বাক্যে নতুন transition-effect নয়।

শুরু-মান হিসেবে একটি ভাবনার বিট প্রায় ৩–৭ সেকেন্ড, ইশারা ০.৩–০.৮ সেকেন্ড, কাট/ডিজলভ প্রায় ০.১৫–০.৩৫ সেকেন্ড। জটিল ব্যাখ্যায় বেশি সময় দাও। ধীর push-in ১.০০ থেকে ১.০৭ যথেষ্ট হতে পারে। মানুষকে প্রতিটি শব্দে spring/bounce করাবে না।

### সময় ও ক্যাপশন

অডিও থেকে word timing পাওয়া গেলে সংশ্লিষ্ট শব্দের কাছে কাজটি ঘটাও। SRT থেকে আনুমানিক সময় ভাগ করলে সেটি স্পষ্টভাবে আনুমানিক বলবে। কাউন্টার উচ্চারিত সংখ্যায় পৌঁছাবে; ফল দেখানোর আগে তার কারণ/কাজ ঘটবে।

শুধু **Noto Sans Bengali** দিয়ে প্রকৃত glyph shaping, যুক্তাক্ষর, রেফ/কার ও line wrapping মেপে বসাও। এই পরিবার সব বাংলা ক্যাপশন, headline, infographic/diagram label, সংখ্যা এবং ইংরেজি `Zero Days Code` ব্র্যান্ড টেক্সটেও প্রযোজ্য। Hind Siliguri/Arial/অন্য ফন্টে silent fallback নিষিদ্ধ। পেপার-সাদা গোল-কোণার বক্সে সর্বোচ্চ দুই লাইন; গুরুত্বপূর্ণ শব্দে সংযত রং। পুরো অনুচ্ছেদ একসঙ্গে পর্দায় দেবে না। AI-generated ছবির অংশ হিসেবে বাংলা টেক্সট বসাবে না—editable text layer-এ render করবে।

### শব্দের স্তর

মূল ভয়েসওভার কাটবে, speed-up করবে বা নীরবে বদলাবে না। `Zero_Days_Code_Sound_Effects_15_Only.zip` থেকে অনুমোদিত ১৫টি WAV-এর মধ্যেই SFX সীমাবদ্ধ; `Zero_Days_Code_SFX/sfx-manifest.json` দেখে অর্থপূর্ণ action cue-তে ব্যবহার করো। শুরুতে SFX ভয়েসের তুলনায় আনুমানিক **১২–১৮ dB নিচে** রেখে বাস্তবে শুনে সংযতভাবে ঠিক করো; clipping, voice masking বা overuse থাকলে কমাও/বাদ দাও। SFX অপ্রাপ্ত হলে voice-only বৈধ। ব্যবহারকারী মিউজিক দিলে সেটি শুরুতে ভয়েসের প্রায় **২২–২৬ dB নিচে** রেখে শুনে সমন্বয় করো; নতুন music/web sound নিজে যোগ নয়। `15_ending_stinger.wav` narration শেষের পরে ব্যবহার করতে পারো, কোনো spoken word ঢেকে নয়। অডিও শুনতে না পারলে “শুনে যাচাই হয়েছে” বলবে না।

একটি চলমান নমুনা দেখে বুঝতে হবে—চরিত্র কাজ করছে, বস্তু সাড়া দিচ্ছে এবং কথার সঠিক অংশে ঘটনাটি ঘটছে। স্থির ফ্রেম একা এই যাচাই করতে পারে না।

## রেন্ডার, ব্যাকআপ ও যাচাই

### একটি সম্পূর্ণ কাজের ধারা

1. অডিওর দৈর্ঘ্য, ফাইল, অনুপাত ও পুরোনো checkpoint পরীক্ষা।
2. টার্মের অর্থ, scene board, চরিত্র ও অ্যাসেট তালিকা তৈরি।
3. মানুষের কাজ, যন্ত্র/বস্তু ও ক্লোজআপের তিন ফ্রেম; তারপর ছোট moving sample। সমস্যা ঠিক করে পরের ধাপে যাও।
4. সব দৃশ্য বাস্তবায়ন; একই কনফিগ থেকে রং, সময় ও অনুপাত চালাও।
5. অডিওসহ পুরো MP4 রেন্ডার; প্রতিটি দৃশ্য ও transition যাচাই।
6. ভুল সংশোধন, পুনরায় প্রয়োজনীয় রেন্ডার, MP4 ও ZIP ডেলিভারি।

### প্রযুক্তিগত শর্ত

Remotion/React ব্যবহার করা যায়; world, lighting, brand ও caption আলাদা layer-এ রাখো, fixed overlays সর্বশেষ render করো। সব animation frame/fps থেকে নির্ধারিত হবে; live timer, unseeded random motion, seek-এ ভেঙে যাওয়া transition নয়। রেন্ডার ব্যর্থ হলে বৈধ deterministic HTML/SVG/Canvas + FFmpeg বিকল্পে একই মান বজায় রাখো। বিকল্প মানে স্থির title-card slideshow নয়। আসল tools, permissions বা dependencies অপ্রাপ্ত হলে অসম্পূর্ণতা সৎভাবে জানাও; মিথ্যা MP4/render/Claude approval claim করবে না।

H.264, yuv420p, AAC, ৩০ fps, নির্বাচিত রেজোলিউশন এবং faststart MP4। দৈর্ঘ্য মূল অডিও + প্রায় এক সেকেন্ড শেষ hold। ffprobe দিয়ে stream ও দৈর্ঘ্য দেখো; পুরো decode দিয়ে corruption পরীক্ষা করো।

### ব্যাকআপ

পরিকল্পনা, internal test, অর্ধেক কাজ ও দীর্ঘ রেন্ডারের আগে checkpoint রাখো। Source, actual input media (ভয়েসওভার), **`generated_asset_catalog.json`** (নিজস্ব চরিত্র/প্রপ/পরিবেশের ID), `glossary.json`, `storyboard.json`, `timing.json`, প্রযোজ্য হলে মূল/সংশোধিত SRT ও `corrections.json`, font family+file path, SFX manifest+cue list, dependency versions/lockfile এবং `PROGRESS.md` থাকবে। **`reference_inventory.json` বা ব্যক্তিগত ফটো/ডেমো সংগ্রহের কোনো ধাপ নেই।** শেষ নোটে সম্পন্ন/বাকি দৃশ্য ও পরের সুনির্দিষ্ট কাজ লিখবে। Source চাইলে আলাদা ZIP দেবে; portable config-এ নিজের কম্পিউটারের absolute path রাখবে না।

## কাজ শেষ বলার আগে

| যাচাই | পাস করার শর্ত |
| --- | --- |
| কথা ও দৃশ্য | সঠিক ব্যক্তি/বস্তু/কাজ; সন্দেহজনক টার্ম অনুমানে বদলানো হয়নি। |
| চরিত্র ও অ্যাকশন | প্রাসঙ্গিক মানবিক দৃশ্যে পূর্ণ মানুষ, অভিব্যক্তি ও কাজের দৃশ্যমান ফল। |
| পরিবেশ | বিষয়ের উপযুক্ত স্থান; হালকা ডিফল্ট; ডার্ক হলে কারণ আছে। |
| ব্র্যান্ড | Zero Days Code প্রতিটি ফ্রেমে; রেফারেন্স পেজের নাম নেই। |
| পাঠযোগ্যতা ও font | **Noto Sans Bengali** আসল ফাইল loaded+shaped; সঠিক যুক্তাক্ষর, বানান, সংখ্যা; ক্যাপশন মুখ/কাজ ঢাকে না; সাধারণ টেক্সটে contrast অন্তত ৪.৫:১। |
| মোশন ও সিঙ্ক | ভুল অঙ্গ, teleport, অনর্থক bounce নেই; cue সঠিক কথায়। |
| fictional asset consistency | নিজে তৈরি কার্টুন চরিত্রের মুখ/পোশাক/দেহ-অনুপাত ও প্রপ/পরিবেশ একাধিক দৃশ্যে সঙ্গতিপূর্ণ; কোনো user-likeness test নয়। |
| SFX provenance | শুধু অনুমোদিত ১৫টি WAV; manifest-এর ব্যবহার মেলে; voice masking/clipping পরীক্ষা হয়েছে অথবা unverified। |
| চূড়ান্ত ফাইল | পূর্ণ অডিওসহ MP4 চলে; অনুপাত/fps ঠিক; ZIP খোলে। |

### প্রমাণ রেখে যাচাই

প্রতি দৃশ্যের শুরু, মাঝ ও শেষ ফ্রেম এবং transition দেখো; contact sheet বানাও। ঘন লেখা ও ডায়াগ্রাম আলাদাভাবে পরীক্ষা করো। সবচেয়ে জটিল হাত-বস্তুর কাজ, নমুনা motion, শুরুর ও শেষের অংশ চলমান অবস্থায় দেখো। `qa-report.md`-এ **pass / fail / unverified / not-applicable**, প্রমাণ, scene/time ও সংশোধনের তথ্য রাখো; `fictional character and prop consistency`, `font loaded and shaped`, `SFX provenance and voice clarity` আলাদাভাবে লিখবে। User-photo likeness ও external-demo matching = `not-applicable`। শুধু মেটাডাটা বা still frame দেখে audio শুনেছি/motion যাচাই করেছি বলবে না।

### ফাইল দেওয়ার নিয়ম

সরাসরি MP4 এবং MP4-সহ final ZIP দাও। ZIP-এর root-এ MP4 থাকবে; CRC পরীক্ষা ও extract করা MP4-এর hash মিলিয়ে নাও। ব্যবহারকারীকে npm install বা render command চালাতে বলবে না।

**সততার সীমা** এই নির্দেশনা মান বাড়ানোর পদ্ধতি। শুধু স্কিল বা কোড বৈধ হলেই ভিডিওর মান প্রমাণিত হয় না। আসল রেন্ডার দেখে ত্রুটি ঠিক করতে হবে। যে পরীক্ষা করা হয়নি সেটিকে সফল বলবে না।

নথিগুলোর ভূমিকা: **স্ক্রিপ্ট `.md` = কী বলা হবে**; **এডিটিং `.md` = কীভাবে ভিডিও সম্পন্ন হবে**; **`.skill` ZIP = দৃশ্য/অ্যাসেট/সময়/রেন্ডার/QA-এর প্রয়োগযোগ্য নিয়ম**। ফন্ট ZIP ও SFX ZIP আলাদা বাইনারি সম্পদ—Skill ZIP-এর ভেতরে নয়।


---

## V5 সমন্বিত অ্যাসেট পলিসি — ৩ ZIP দিয়ে সম্পূর্ণ নিজস্ব ভিডিও

এই তিনটি ZIP আলাদা ইনপুট। নিচের **আসল ফাইলপথ** ব্যবহার করবে; পুরোনো `Zero_Days_Code_Asset_Pack_v3.zip`-কে নতুন ১৫-SFX ZIP হিসেবে ধরে কোনো path বানাবে না। আগে সব মূল editing/render নিয়ম বহাল থাকবে; এই অংশ font/SFX-এর পুরোনো permissive fallback-কে supersede করে।

### ১) Claude Skill-এর রেফারেন্স ফাইল পড়ার ক্রম

- ZIP: `Zero_Days_Code_Claude_Skill_FINAL.zip` → root `diagram-explainer-style/`। শুরুতে `SKILL.md`, তারপর `references/art-direction.md` ও `references/storyboard.md`; implementation-এর আগে `references/production.md`, render QA-এর আগে `references/quality.md`।
- Font/SFX-এর জন্য `references/locked-font-sfx.md`; settings-এর জন্য `assets/style-tokens.json` ও `assets/brand-media-lock.json`। **ব্যবহারকারীর ছবি থাকবে না**, তাই `references/personal-photo-references.md`-এর image intake, identity lock ও likeness verification **সম্পূর্ণ অপ্রযোজ্য**।
- Skill ZIP **একটি নির্দেশনাসেট**; তার ভেতরে ভিডিও, font `.ttf` বা ১৫টি WAV নেই। কোনো session-এ renderer, audio access, image generation বা ফাইল অনুপস্থিত হলে শুধু Skill দেখে সক্ষমতা আছে বলে দাবি নয়।

### ২) কোনো ছবি বা ডেমো ছাড়াই নিজস্ব 2D অ্যাসেট তৈরি

1. **Narration-first design:** স্ক্রিপ্টে `actor`, `setting`, `object`, `action`, `result` খুঁজে নিজে fictional cast, prop ও background ডিজাইন করো। উদাহরণ: `student_01`, `teacher_01`, `generic_laptop_01`, `classroom_01`; এগুলো **কোনো বাস্তব ব্যবহারকারী বা তাঁর যন্ত্রের কপি নয়**। বাস্তব কোনো পরিচয়/ব্র্যান্ড/ঘটনা অনুমানে যুক্ত করবে না।
2. **নিজের ডিজাইন-সিস্টেম:** `generated_asset_catalog.json`-এ `asset_id | asset_type | original_design_notes | relevant_scene_ids | pose_or_variant | origin=generated | consistency_checks` রাখো। সব scene-এর `storyboard.json.assets` এই ID-তে link করো; পৃথক scene-এ চরিত্রের চুল, মুখ, পোশাক, চশমা থাকলে তার কাল্পনিক ডিজাইন, prop geometry ও রং বদলাবে না।
3. **Style before shots:** স্কিলের art-direction ও style-tokens ধরে নিজে character/prop/environment sheet বানাও; প্রয়োজনমতো ২–৪টি pose/expression, believable articulated head/arm/hand motion, floor contact ও touch-response রাখো। পূর্ণ 2D দৃশ্য, কোডে আঁকা editable shapes বা উপযুক্ত generation tools ব্যবহার করা যাবে; স্থির title-card montage নয়।
4. **No-demo workflow:** Skill-এর reference-video inspection ও `references/personal-photo-references.md`-এর intake/matching ধাপ **চালাবে না**। এই ধাপের কোনো file missing status নয়; সরাসরি script → semantic storyboard → original asset sheet → internal QA render-এ যাবে।
5. **Internal QA:** তিনটি representative still ও ৬–১০ সেকেন্ড চলমান **নিজস্ব test render** দিয়ে চরিত্র/বস্তুর ধারাবাহিকতা, action, captions ও audio-sync যাচাই করো। ব্যবহারকারীকে “ডেমো ভিডিও দিতে” বলবে না; এডিটর প্রয়োজনে নিজেই test render বানাবে।

### ৩) Font lock — `NotoSansBengali-v3.011.zip`

**অনুমোদিত একমাত্র text family: `Noto Sans Bengali`।** এই ZIP-এ actual `.ttf` / `.otf` আছে। উদাহরণ পথ:

```text
NotoSansBengali/full/ttf/NotoSansBengali-Regular.ttf
NotoSansBengali/full/ttf/NotoSansBengali-Medium.ttf
NotoSansBengali/full/ttf/NotoSansBengali-SemiBold.ttf
NotoSansBengali/full/ttf/NotoSansBengali-Bold.ttf
NotoSansBengali/full/ttf/NotoSansBengali-ExtraBold.ttf
OFL.txt
```

- সব বাংলা ও ইংরেজি অনস্ক্রিন টেক্সট—caption, title, statistics, diagrams, UI labels ও `Zero Days Code`—এই family ব্যবহার করবে; 400/500/600/700/800 weight প্রয়োজনে। অন্য Bengali font-এ default/fallback নয়।
- Local font binary সত্যিই load হয়েছে কি না এবং Bengali shaping (যুক্তাক্ষর, রেফ, কার, punctuation, line break) ঠিক আছে কি না rendered frame ও মোবাইল preview-তে পরীক্ষা করো। CSS-এ নাম লেখা থাকলেই load প্রমাণ নয়।
- Font unavailable হলে প্রয়োজনীয় asset চাইবে বা, ব্যবহারকারী অনুমতি দিলে, official Google Fonts উৎস ব্যবহার করতে পারো: https://fonts.google.com/specimen/Noto+Sans+Bengali । অন্য ফন্টে গোপনে render করে complete বলবে না; `font gate: blocked` লিখবে।
- Unicode editable overlay-এ text বসাও; generated art-এ লেখা baked নয়। License: supplied `OFL.txt` (SIL Open Font License)। ফন্ট ফাইল আলাদা করে প্রকাশ বা শেয়ার করার প্রয়োজন নেই, তবে editable source handoff-এ licensing শর্ত মেনে অন্তর্ভুক্ত করা যায়।

### ৪) Sound Effects — সঠিক ZIP, manifest ও ১৫টি cue

- ZIP: **`Zero_Days_Code_Sound_Effects_15_Only.zip`**। Extract করলে `Zero_Days_Code_SFX/sfx/01_soft_click.wav` … `Zero_Days_Code_SFX/sfx/15_ending_stinger.wav` এবং **`Zero_Days_Code_SFX/sfx-manifest.json`** পাওয়া যায়। `README_BN.md` ও `PREVIEW_TIMESTAMPS.md` সহ optional preview আছে।
- Manifest-অনুযায়ী **১৫টি 48 kHz stereo PCM16 WAV**; pack-এর বিবরণ অনুযায়ী sound-গুলো এই প্রজেক্টের **original synthesized** effects। এগুলো Kenney থেকে ডাউনলোড করা নয়। `Kenney` optional external sources ম্যানিফেস্টে উল্লেখ থাকলেও ফাইলগুলো এই pack-এ নেই, ব্যবহারের স্বয়ংক্রিয় অনুমতি নেই।

| Approved file (সবগুলো `Zero_Days_Code_SFX/sfx/`-এর ভেতরে) | দৈর্ঘ্য | কখন ব্যবহার হবে |
| --- | ---: | --- |
| `01_soft_click.wav` | 0.11 s | UI button বা tap |
| `02_gentle_pop.wav` | 0.22 s | ছোট বস্তু/ক্যাপশন আবির্ভাব |
| `03_soft_tap.wav` | 0.18 s | ডেস্ক/প্রপ স্পর্শ |
| `04_quick_whoosh.wav` | 0.36 s | দ্রুত camera reframe |
| `05_scene_whoosh.wav` | 0.72 s | সংযত section transition |
| `06_notification_ding.wav` | 0.78 s | মেসেজ/নোটিফিকেশন দেখা দেওয়া |
| `07_success_chime.wav` | 0.92 s | সঠিক ফল/কাজ সম্পন্ন |
| `08_soft_error.wav` | 0.55 s | ভুল/সমস্যা, সংযতভাবে |
| `09_focus_ping.wav` | 0.80 s | জরুরি ধারণা highlight |
| `10_low_impact.wav` | 0.33 s | গুরুত্বপূর্ণ বস্তু reveal; প্রতি শব্দে নয় |
| `11_question_rise.wav` | 0.51 s | প্রশ্ন বা turning point |
| `12_reveal_sparkle.wav` | 1.08 s | চূড়ান্ত উত্তর/visual reveal |
| `13_keyboard_taps.wav` | 0.88 s | laptop typing দৃশ্য |
| `14_page_swipe.wav` | 0.47 s | page/board transition |
| `15_ending_stinger.wav` | 1.42 s | narration শেষের পর end-screen |

**SFX সিদ্ধান্তের ধাপ:** প্রথমে দৃশ্যের ক্রিয়া ও সুনির্দিষ্ট সময় নির্ধারণ → manifest থেকে প্রাসঙ্গিক effect বাছাই → `scene_id | cue_time | filename | reason | gain` লগ → ভিডিওর সঙ্গে শুনে levels ঠিক করা → voice clarity/clipping verify। প্রতি শব্দ/প্রতি caption-এ effect নয়। Cue না থাকলে SFX দেবে না। নতুন বাহ্যিক sound download/অননুমোদিত effect ব্যবহার নয়; ব্যবহারকারী নতুন effect অনুমোদন দিলে তার source/license manifest-এ লিখে তবে ব্যবহার। `SFX file absent` হলে no-SFX voice-only; প্রকৃত অডিও না শুনে reviewed বলে দাবি নয়।

### ৫) scene schema, render gates ও হস্তান্তর

- Scene `storyboard.json`-এ: `id`, `start/end`, `narration_exact`, `meaning`, `mode`, `actors`, `setting`, `props`, `action`, `visible_result`, `shot`, `expression`, `assets`, `cue` (phrase/time/method), `caption`, `overlay_labels`, `lighting`, `dark_reason`, `forbidden_substitutes`, `evidence`, `uncertainty`। `mode` হবে `human_action`, `mechanism`, `object_insert`, `comparison`, `metaphor`, `recap`-এর প্রাসঙ্গিক একটি। SFX cue আলাদা log-এ বা scene metadata-তে যোগ করবে।
- `glossary.json`-এ raw term, intended/canonical meaning, allowed visual entity, forbidden substitute, evidence/confidence রাখবে। SRT ভুল হলে মূল কপি অক্ষত রেখে corrected SRT + timestamped corrections রাখবে; interpolated timing-কে word-exact বলবে না।
- তিনটি **internal generated** still + ৬–১০ সেকেন্ড self-generated moving test → semantic/fictional-consistency/font/SFX QA → deterministic full render → `ffprobe` ও full decode → scene+transition+audio sample check → `qa-report.md` → MP4 ও MP4-containing ZIP (ZIP root-এ MP4, CRC ও extracted hash মেলে)।
- Final MP4: **H.264, yuv420p, AAC, 30 fps, faststart**; audio সম্পূর্ণ, সাধারণত voiceover + প্রায় ১ সেকেন্ড final hold, তবে fixed duration থাকলে সেই চাহিদা মানাতে audio না কেটে যুক্তিসঙ্গতভাবে handle করো। `15_ending_stinger.wav` ব্যবহার করলে narration-এর পরে জায়গা রাখবে, final hold-এর দৈর্ঘ্যের সঙ্গে সামঞ্জস্য করো।
- কোনো required input বা verification না থাকলে `pass` লিখবে না। Actual status `pass/fail/unverified/blocked`; না-রেন্ডার করা কাজকে সম্পূর্ণ ভিডিও বলা যাবে না।

**অগ্রাধিকার:** ব্যবহারকারীর সর্বশেষ স্পষ্ট নির্দেশ > **এই V5 এডিটিং `.md`-এর no-photo/no-demo বিধান** > V5 script `.md` > Claude Skill-এর বাকি প্রযোজ্য নিয়ম > পুরোনো permissive defaults। Skill-এ পূর্বের ব্যক্তিগত ফটো, demo inspection বা supplied-reference বাধ্যতামূলক মনে হলেও সেগুলো **এই প্রজেক্টে স্পষ্টভাবে বাতিল**। নতুন ZIP-এর exact paths পুরোনো asset-pack paths-এর ওপর প্রাধান্য পাবে। স্ক্রিপ্টের কণ্ঠ ও তথ্য **অক্ষত** রাখতে হবে।
