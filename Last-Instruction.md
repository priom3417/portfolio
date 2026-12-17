# যেভাবে শুরু করবেন

বিস্তারিত ধাপ `START-HERE.md` ফাইলে আছে।

## শুরুর ধাপগুলো

1. **Template কপি করুন।** Template কপি করে নতুন প্রজেক্ট বানান, তারপর GitHub-এ push করুন।
2. **আইডিয়া লিখুন।** `docs/00-product/idea_template.md` কপি করে `idea.md` বানান। তাতে আপনার SaaS আইডিয়া লিখুন। এলোমেলো নোট হলেও চলবে, বাংলা, Banglish বা ইংরেজি, যেকোনো ভাষায়।
3. **`/write-overview` চালান।** Claude ছোট ছোট অংশে আপনাকে প্রশ্ন করবে, রাউন্ডে রাউন্ডে, যতক্ষণ না সব পরিষ্কার হয়। প্রতিটা অংশ আলাদা session-এ করুন। সব অংশ শেষ হলে `docs/00-product/overview.md` তৈরি হবে। সেটা review করুন।
4. **`/start-project` চালান।** Claude নিচের ৮টা ধাপে বাকি ডকগুলো লিখবে। প্রতি ধাপে আগে সব প্রশ্ন শেষ করবে, তারপর লিখবে। আপনি approve করলে তবেই commit করবে।
5. **ফিচার বানান।** `/new-feature` → `/new-plan` → `/next-task`, Uddom-এর মতোই।

## `/start-project`-এর ৮টা ধাপ

| ধাপ | নাম | কী তৈরি হয় |
|---|---|---|
| S1 | Product overview | `overview.md` যাচাই ও approve |
| S2 | Project guide ও terms | `open-questions.md`, `glossary.md`, `CLAUDE.md`। কোন ঐচ্ছিক ডক লাগবে, সেটাও ঠিক হয় |
| S3 | Technology | প্রতিটা technology-র সিদ্ধান্ত (ADR) ও architecture overview |
| S4 | Data, access ও নিয়ম | `data-model.md`, `security-privacy.md` ও বাছাই করা ঐচ্ছিক architecture ডক |
| S5 | Guides | coding standards, testing strategy, review checklist |
| S6 | Reference data ও design | reference ডেটার খসড়া, information architecture, visual design |
| S7a | Roadmap | ফিচারের তালিকা, নম্বর, সাইজ ও নির্ভরতা সহ `roadmap.md` |
| S7b | Final check | সব ডকের শেষ যাচাই, শুধু সংশোধন |

প্রতি ধাপের শেষে Claude থামে। আপনি দেখে approve করলে commit হয়, তারপর পরের ধাপ। ধাপগুলো আলাদা session-এ করা যায়, অগ্রগতি `docs/project-start.md`-তে থাকে।

## কী আছে

- **Workflow:** নিয়ম Uddom-এর মতোই আছে। শুধু শুরুতে একবার চালানোর জন্য `/write-overview` আর `/start-project` যোগ হয়েছে।
- **Template ফাইল:** প্রজেক্টভেদে যা বদলায়, তার জন্য `_template.md` আছে, যেমন `glossary_template.md`। Wireframe-এর জন্য আছে `_template.html`।
- **সরাসরি ব্যবহারের ফাইল:** `workflow.md` আর index `README.md`-গুলো সব প্রজেক্টে একই, তাই এগুলোর আলাদা template নেই।
- **কোন ডক লাগবে:** AI, plan/credit, API, settings-এর মতো ডক সব প্রজেক্টে লাগে না। Claude পরামর্শ দেবে, সিদ্ধান্ত আপনার। সেটা `docs/project-start.md`-এ লেখা থাকবে।

## জেনে রাখুন

- **Technology ঠিক করা নেই:** Laravel, React বা MySQL ধরে নিইনি। `/start-project`-এর S3 ধাপে প্রতিটা বেছে নেবেন। সব SaaS-এ একই stack চাইলে বলবেন, সেটা default করে দেব।
- **Claude নিজে কিছু বানায় না:** আপনি যা বলেননি, তা Claude ধরে নেয় না। জিজ্ঞেস করে, নয়তো "পরে ঠিক হবে" তালিকায় রাখে।
- **আপনার পছন্দের নিয়ম যোগ করেছি:** চ্যাটে সবসময় বাংলা অক্ষরে উত্তর (আপনি Banglish-এ লিখলেও), ডক বদলানোর আগে দেখানো, আর প্রতি task নতুন context-এ করা। এগুলো `CLAUDE_template.md`-এ লিখে দিয়েছি, তাই নতুন প্রজেক্টেও আসবে।
- **নতুন command না দেখা গেলে:** Claude Code নতুন করে খুলুন, তাহলে `/write-overview` তালিকায় আসবে।
