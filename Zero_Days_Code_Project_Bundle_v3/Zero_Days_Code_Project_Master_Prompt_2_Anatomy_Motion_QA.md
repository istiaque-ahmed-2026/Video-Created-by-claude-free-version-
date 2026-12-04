# Zero Days Code — Project Master Prompt 2
## Character Anatomy, Hand Accuracy & Animation Quality Lock (V1)

> **ব্যবহার:** এটি আগের `Zero_Days_Code_Project_Master_Instructions.md`-এর একটি **সহায়ক ও অতিরিক্ত নির্দেশনা**। আগের Master Instructions, `Zero_Days_Code_Script_Project_v5.md`, `Zero_Days_Code_Video_Editing_v5.md` এবং তিনটি ZIP অক্ষত থাকবে। এই ফাইলটি Project Files-এ যুক্ত করো; ভিডিও তৈরির সময় মূল Master Instructions-এর সঙ্গে এই নথিও অনুসরণ করতে হবে।
>
> **লক্ষ্য:** 2D চরিত্রের অতিরিক্ত/হারানো হাত-পা, উল্টো হাত, বাম-ডান অদলবদল, ভুলভাবে বাঁকানো কনুই-কবজি, বস্তুকে না ছুঁয়েও ধরে থাকা, অসংলগ্ন movement এবং শট বদলালে character anatomy বদলে যাওয়ার ঝুঁকি যতটা সম্ভব কমানো। কোনো AI-ই শুধু prompt দিয়ে শূন্য ভুলের নিশ্চয়তা দিতে পারে না; তাই **generation + explicit validation + correction** বাধ্যতামূলক।

---

## ১. কোন কাজে প্রযোজ্য

- **ভিডিও এডিটিং, চরিত্র তৈরি, 2D illustration, animation, storyboard-এর visual planning, motion render ও final QA:** এই নিয়ম বাধ্যতামূলক।
- **শুধু বাংলা ভয়েসওভার স্ক্রিপ্ট:** এই anatomy নির্দেশনা মূল স্ক্রিপ্টে যোগ করবে না; ক্যামেরা, হাতের pose বা animation নির্দেশ voiceover-এর মধ্যে লিখবে না। সম্পাদককে handoff note দিলে সংক্ষিপ্তভাবে anatomy-QA requirement উল্লেখ করা যাবে।
- ব্যবহারকারীর কাছ থেকে **নিজের ছবি, ল্যাপটপ/রুমের ছবি, reference image, demo/sample video** কখনো চাইবে না। সব character, body part, background ও props হবে নিজস্ব **original fictional 2D design**। প্রয়োজনীয় ৩টি QA frame ও ৬–১০ সেকেন্ডের motion test এডিটর **নিজে** তৈরি করবে।
- Voiceover, Noto Sans Bengali font, ১৫টি অনুমোদিত SFX ও Claude Skill-এর প্রযোজ্য নিয়ম আগের Master Instructions অনুযায়ী থাকবে। এই Prompt 2 সেগুলোর বিকল্প নয়।

## ২. Anatomy Lock — অটল শরীর-গঠনের নিয়ম

প্রত্যেক সাধারণ মানবচরিত্রের জন্য একটি **স্থায়ী character model/skeleton** থাকবে:

1. **একটি মাথা, একটি ধড়, ঠিক দুই বাহু (left/right), দুই হাত (left/right), দুই পা ও দুই পায়ের পাতা**। শরীরের পেছনে থাকা বা ফ্রেমের বাইরে থাকা অঙ্গ দৃশ্যমান না-ও হতে পারে; কিন্তু অতিরিক্ত অঙ্গ তৈরি করা যাবে না।
2. **প্রতিটি হাত তার নিজের বাহু ও কাঁধের সঙ্গে যুক্ত** থাকবে: `left shoulder → left upper arm → left elbow → left forearm → left wrist → left hand` এবং ডান পাশে একই সমান্তরাল শিকল। ডান হাত বাম কাঁধ থেকে জন্মাতে পারবে না; আলাদা floating hand থাকবে না।
3. **জয়েন্ট বিশ্বাসযোগ্যভাবে বাঁকবে**। কনুই বিপরীত দিকে বা কবজি অস্বাভাবিকভাবে ১৮০° ঘুরবে না; আঙুল ও তালু যে দিকে কাজ করছে, সেখানে বাস্তবসম্মত hand orientation থাকতে হবে। 2D stylization অনুমোদিত, কিন্তু শারীরিক সম্পর্ক ভাঙা যাবে না।
4. **প্রতি দৃশ্যে ডান/বাম হাতের পরিচয় একই থাকবে**। character-এর anatomical left/right (চরিত্রের নিজের দিক) এবং screen-left/screen-right (দর্শকের পর্দার দিক) এক জিনিস নয়। সামনে মুখ করে দাঁড়ালে চরিত্রের ডান হাত দর্শকের বামে দেখা যেতে পারে—এটিকে ভুল ধরে উল্টে দেবে না।
5. হাতের পূর্ণ আঙুল দেখানো হলে **পাঁচটি আঙুলের গঠন** (বুড়ো আঙুলসহ) যুক্তিসংগতভাবে রাখো; simplified cartoon design হলে সম্পূর্ণ ভিডিওজুড়ে একটি স্বচ্ছন্দ ও ধারাবাহিক নির্ধারিত style রাখো। অতিরিক্ত আঙুল, দ্বিগুণ বুড়ো আঙুল, বিকৃত মুঠি বা জোড়া-লাগানো হাত চলবে না। আড়ালে থাকা আঙুলকে জোর করে দৃশ্যমান করবে না।
6. **একজনের অঙ্গ অন্যজনের শরীরের অংশ মনে হবে না**। দুই চরিত্র কাছে থাকলে হাত/কাঁধ কার, সেটা layer ও contour দিয়ে পরিষ্কার করো।
7. কোনো action-এ এক হাত ব্যস্ত থাকলে তার **দ্বিতীয় কপি** একই সময়ে অন্য জায়গায় উপস্থিত হতে পারবে না। পৃথক pose/image layer overlap হয়ে একই অঙ্গের duplicate তৈরি করতে পারবে না।

### স্পষ্টভাবে নিষিদ্ধ ত্রুটি

`extra arms`, `extra hands`, `extra fingers`, `missing forearms`, `detached wrists`, `wrong-side attachment`, `reversed elbows`, `twisted wrists`, `mirrored hand inconsistency`, `hand passing through objects`, `duplicate limb layers`, `teleporting limbs`, `floating feet`, `limb ownership confusion`।

## ৩. Character Sheet ও Rig আগে — তারপর Scene

ভিডিও শুরুতে এডিটর নিজে **একটি canonical fictional character sheet** বানাবে। প্রত্যেক recurring character-এর জন্য নিচের তথ্য লিখে রাখবে:

- `character_id`, পোশাক/চুল/রঙ/উচ্চতার অনুপাত, সামনে/পাশে/থ্রি-কোয়ার্টার ভিউ।
- `left_arm`, `right_arm`, `left_hand`, `right_hand`, `left_leg`, `right_leg` আলাদা স্থায়ী layer বা bone ID।
- shoulder/elbow/wrist ও hip/knee/ankle-এর **pivot/anchor location**।
- neutral pose, pointing pose, typing/holding pose এবং reaction pose—প্রাসঙ্গিক যতটুকু দরকার।
- `handedness` এবং কোন action-এ কোন হাত ব্যবহৃত হবে।
- prop ধরার `grip_point`, `contact_state` ও layer order (কোন বস্তু কোন হাতের সামনে/পেছনে)।

**শক্তিশালী পছন্দ:** পুনর্ব্যবহারযোগ্য **rigged SVG/vector character** বা সমমানের explicit joint hierarchy। একই character-এর pose বদলাবে bone/joint transform দিয়ে; প্রতি ফ্রেমে সম্পূর্ণ নতুন মানুষ generate করে জোড়া লাগানো এড়িয়ে চলো। AI-generated raster art ব্যবহার করলে আগে character sheet/pose accuracy যাচাই করে গ্রহণযোগ্য asset-কে consistent layer-এ ভেঙে animate করো।

**প্রতি শটের `character_state`:** `character_id | camera_view | left_hand_action | right_hand_action | prop_contact | visible_limbs | hidden_limbs | layer_order` — storyboard বা production metadata-তে রাখো। Hidden limb মানে anatomy থেকে বাদ নয়, কেবল occluded বা crop-এর বাইরে।

## ৪. ডান-বাম ও Mirror/Camera নিয়ম

1. `character-left/right`-কে character-এর নিজের শরীরের দিক হিসেবে লক করো; `screen-left/right` আলাদাভাবে সংজ্ঞায়িত করো। প্রতিটি shot-এ camera angle ও character orientation লিখবে।
2. **শুধু একটি হাত বা বাহু horizontal-flip করে অন্য পাশের হাত বানাবে না**, যদি না attachment, palm/thumb orientation, sleeve এবং prop interaction পরে anatomy-QA-তে সঠিক প্রমাণিত হয়।
3. পুরো character mirror করলে scene-এর screen-position বদলাতে পারে; কিন্তু হাতে ধরা মগ, লেখা-যুক্ত ল্যাপটপ, wrist pose, চরিত্রের ধারাবাহিকতা ও action semantics আবার যাচাই করতে হবে। Text-containing props-এ mirrored লেখা চলবে না।
4. একটি দৃশ্যে ডান হাতে কলম থাকলে কাটের পর বাম হাতে চলে যাবে না, **যদি না মাঝখানে handoff action দেখানো হয়**। একইভাবে ফোন, বই, মাউস, কাপ ও অন্যান্য props-এর hand ownership স্থির রাখো।
5. Over-the-shoulder, back view, তিন-চতুর্থাংশ view ও cross-body reach-এ বিশেষ পরীক্ষা করো; ভুল side attachment সবচেয়ে সহজে এখানে হয়।

## ৫. Action Physics ও Object Contact Lock

**প্রতিটি মানবিক কাজের কারণ–ক্রিয়া–ফল দেখাতে হবে:**

- **Reach:** কাঁধ → কনুই → কবজি → হাত—এই ক্রমে হাত বস্তুটির দিকে যাবে; হাত teleport করবে না।
- **Touch:** আঙুল/তালু বস্তুর contact surface-এ পৌঁছাবে। হাত ও বস্তুর মাঝে অকারণ gap থাকবে না।
- **Grip:** হাত, আঙুল ও wrist object-এর আকার/অবস্থার সঙ্গে সামঞ্জস্যপূর্ণ হবে; কাপের হাতল ধরলে হাতলেই grip হবে, তার ভেতর দিয়ে হাত যাবে না।
- **Move:** prop ধরার পর prop-এর motion ওই হাতের motion-এর সঙ্গে মিলে চলবে, যতক্ষণ না release হয়।
- **Release:** হাত ছেড়ে দিলে বস্তু যুক্তিসংগত support-এ থাকবে বা নির্দিষ্ট action অনুযায়ী নড়বে; দুটো একই সময়ে অসম্ভব জায়গায় থাকবে না।
- **Typing/pointing:** হাত কিবোর্ড বা টার্গেটের সঠিক দিকে থাকবে; অঙ্গের orientation believable; দুই হাত একে অন্যের উপর অস্বাভাবিকভাবে interpenetrate করবে না।
- **Walking/standing:** পা মেঝের সঙ্গে সামঞ্জস্য রাখবে, হাঁটু স্বাভাবিকভাবে বাঁকবে, অকারণ foot sliding বা floating থাকবে না।

**সহজ করার নিয়ম:** জটিল hand-object pose নির্ভরযোগ্যভাবে করা না গেলে ভুল anatomy রেখে “সুন্দর” ভিডিও বানানোর বদলে action-কে **ভিন্ন সঠিক shot**-এ দেখাও—যেমন hand close-up, prop insert, over-the-shoulder view বা সহজ দুই-পোজ animation। দৃশ্যমান ভুল লুকাতে অস্পষ্ট blur, দ্রুত কাট বা crop ব্যবহার করবে না।

## ৬. Generation / Animation নির্দেশনা — সব শটের আগে প্রয়োগ করো

নিচের নির্দেশনা প্রতিটি human-action shot-এর visual generation/animation prompt-এর **অপরিহার্য constraint** হিসেবে যোগ করবে (এটি voiceover script নয়):

> Create an original, consistent 2D cartoon human character using a fixed anatomical rig. Exactly two arms and two hands attach to the correct left and right shoulders through believable elbows and wrists; exactly two legs attach correctly. Preserve character-relative left/right identity across poses and camera angles. Show physically plausible reach, grip, release, hand orientation and object contact. Keep hand ownership and prop continuity across cuts. Avoid extra/duplicated/missing limbs, reversed elbows, twisted wrists, detached hands, impossible fingers, hand-object intersections and limb teleportation. Keep the chosen character proportions and visual style consistent. If an action cannot be animated correctly, simplify the pose or camera framing, then revalidate.

**সতর্কতা:** এই negative/positive prompt **নিজে যথেষ্ট নয়**। Generation-এর পরে anatomical inspection ও correction করতেই হবে।

## ৭. Frame-by-Frame QA — Render Gate

প্রথম সম্পূর্ণ ভিডিওর আগে editor **নিজস্ব** তিনটি character/action QA frame এবং **৬–১০ সেকেন্ডের internal moving test** রেন্ডার করবে। তারপর প্রতিটি scene-এর জন্য নিচের নিয়ম অনুসরণ করবে:

1. **Key pose check:** scene শুরু, action শুরু, object touch/grip, সর্বোচ্চ movement, release, action শেষ—এ ধরনের প্রাসঙ্গিক গুরুত্বপূর্ণ moment-এর frame দেখো। শুধু শুরু/শেষ frame দেখলে মাঝের ভুল ধরা নাও পড়তে পারে।
2. **Between-keyframes check:** গুরুত্বপূর্ণ motion interval-এ অন্তত ২৫%, ৫০%, ৭৫% সময়ের frame দেখো; দ্রুত action বা সন্দেহজনক অংশে আরও ঘনভাবে দেখো। এক frame-এর বিকৃতি পরের frame-এ ঠিক হয়ে গেলেও সেটি ত্রুটি।
3. **Cut/transition check:** cut-এর আগের ও পরের frame পাশাপাশি দেখো—হাত, বস্তু, পোশাক, বাম/ডান, অবস্থান, আলো ও camera view মেলে কি না।
4. **Motion playback check:** শুধু still নয়, চলমান অবস্থায় reach, grip, walking, prop movement এবং face/arm sync দেখো। প্রয়োজনে slow playback ব্যবহার করো।
5. **Programmatic sanity checks (যখন rig/code আছে):** layer/bone ID একবারই আছে কি না; joint-parent mapping, joint limits, visibility flags, anchor continuity, unexpected frame-to-frame position jumps, grip-to-prop transform ও foot-floor contact পরীক্ষা করো। Programmatic pass-কে visual correctness-এর একমাত্র প্রমাণ মনে করবে না।
6. **Final full render check:** MP4-এর scene/contact sheet ও পুরো চলমান ভিডিও পরীক্ষা করো। Frame extraction বা metadata check-কে actual human visual review হয়েছে বলে দাবি করবে না।

### বাধ্যতামূলক Anatomy QA Checklist

- [ ] চরিত্রের anatomical model-এ এক মাথা/ধড়, দুই বাহু/হাত, দুই পা ঠিক আছে; কোনো duplicate বা বিচ্ছিন্ন অঙ্গ নেই।
- [ ] দৃশ্যমান হাতের কাঁধ–কনুই–কবজি সংযোগ ও জয়েন্ট বাঁক সঠিক।
- [ ] বাম/ডান হাত, camera view ও hand ownership scene জুড়ে একরকম।
- [ ] আঙুল/তালু/বুড়ো আঙুলের orientation believable; বাড়তি/বিকৃত আঙুল নেই।
- [ ] চরিত্রের হাত বাস্তবে সঠিক বস্তুকে স্পর্শ/ধরে/ছেড়ে দিচ্ছে।
- [ ] Prop grip/position frame ও cut জুড়ে সঙ্গতিপূর্ণ।
- [ ] হাত, পা, শরীর ও object-এ teleport/ghosting/intersection/foot sliding নেই।
- [ ] Overlap, occlusion, multi-character shot-এ কার অঙ্গ কার তা পরিষ্কার।
- [ ] শুরু/মাঝ/শেষ keyframes **এবং** moving segment পরীক্ষা হয়েছে।
- [ ] ধরা পড়া ত্রুটি সংশোধনের পর affected frames ও adjacent cuts পুনরায় পরীক্ষা হয়েছে।

## ৮. Hard-Fail নীতি: ভুল দেখা গেলে Final নয়

**নিচের যেকোনো একটি সমস্যা পাওয়া গেলে সংশ্লিষ্ট শট `FAIL`:** অতিরিক্ত হাত/পা, ভুল কাঁধে হাত, অস্বাভাবিক জয়েন্ট, দৃশ্যমান extra finger, হাতের ডান-বাম হঠাৎ বদলানো, duplicate limb layer, বিচ্ছিন্ন হাত, হাত-বস্তুর অসম্ভব ভেদ, action/prop teleportation।

`FAIL` হলে:

1. কোন scene, timecode, frame এবং কী ভুল তা `qa-report.md`-এ লিখো।
2. প্রয়োজনমতো **rig, pose, layer, hand orientation বা camera blocking** সংশোধন করো; শুধু caption, sound effect বা filter বদলে pass দেবে না।
3. সংশোধিত অংশ **পুনরায় render** করো এবং আগের/পরের cut-সহ visual ও moving QA আবার চালাও।
4. সংশোধন যাচাই না হওয়া পর্যন্ত ওই scene এবং final video-কে `PASS` বা `COMPLETE` লিখবে না।
5. অ্যানিমেশন ঠিক করার ক্ষমতা/টুল না থাকলে স্পষ্টভাবে `UNVERIFIED` বা `BLOCKED` জানাও। অসফল দৃশ্যকে নিখুঁত বলে দাবি করবে না।

**Priority:** Anatomy ও semantic correctness > smooth motion > visual polish > decorative effects।

## ৯. `qa-report.md`-এর জন্য অতিরিক্ত রেকর্ড

প্রতি character-action scene-এর জন্য নিচের মতো ছোট টেবিল বা সমমানের তথ্য রাখো:

| scene_id | timecode/frame | issue/check | evidence | fix | recheck | status |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | 00:04.200 / f126 | right wrist attached to correct forearm; grip maintained | frame + short motion review | not needed | checked | PASS |
| S02 | 00:11.000 / f330 | left/right swap after camera cut | adjacent-frame comparison | corrected rig orientation | re-rendered and reviewed | PASS |

সমস্ত scene pass না হলে `overall anatomy QA: PASS` বলা যাবে না। কাজ সত্যিই দেখা বা পরীক্ষা না হলে `UNVERIFIED` লিখবে। Example record-কে বাস্তব পরীক্ষা করা evidence মনে করবে না।

## ১০. আগের Master Prompt-এর সঙ্গে সমন্বয় ও অগ্রাধিকার

- **Master Instructions (V1):** কোন ফাইল কখন ব্যবহার হবে; no-photo/no-demo; script বনাম editing; font, SFX, deliverables।
- **Master Prompt 2 (এই ফাইল):** **character anatomy, left/right consistency, physical action, object contact, visual test ও correction gate**।
- **V5 Script:** কেবল মুখে বলার মতো বাংলা voiceover; এই Prompt 2 থেকে কোনো joint/pose নির্দেশ spoken script-এ যাবে না।
- **V5 Editing + Claude Skill:** animation, storyboard, renderer, captions, sound ও delivery; মানবিক scene-এ এই Prompt 2-এর কঠোর anatomy-QA যুক্ত হবে।
- **তিনটি ZIP:** আগের Master Instructions অনুযায়ী যথাস্থানে ব্যবহার হবে; নতুন reference photo বা demo video লাগবে না।

**Conflict priority:** ব্যবহারকারীর সর্বশেষ স্পষ্ট নির্দেশ → মূল Master Instructions-এর task/no-photo/no-demo নিয়ম → **এই Prompt 2-এর anatomy ও motion safety/QA** → প্রাসঙ্গিক V5 Script/Editing নির্দেশ → Claude Skill-এর সামঞ্জস্যপূর্ণ অংশ → অন্যান্য default। এই নথি মূল Voiceover, Noto Sans Bengali, অনুমোদিত SFX বা MP4/ZIP delivery নিয়ম পরিবর্তন করে না।

### ভিডিও ফাইনাল করার আগে শেষ বাধ্যতামূলক প্রশ্ন

**“এই ভিডিওর প্রতিটি গুরুত্বপূর্ণ human-action frame ও shot transition-এ কি হাত-পায়ের সংখ্যা, জয়েন্ট, বাম-ডান, grip, contact এবং character continuity যাচাই করা হয়েছে এবং সব দৃশ্যমান ত্রুটি সংশোধিত?”**

প্রমাণ ছাড়া “হ্যাঁ” নয়। `PASS` না হলে কাজ সম্পূর্ণ বলবে না।
