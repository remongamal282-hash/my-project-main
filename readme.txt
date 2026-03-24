أنت مهندس برمجيات Senior. أريدك أن تبني مشروعًا كاملًا “مطابقًا سلوكيًا” لمشروع Laravel الحالي، لكن باستخدام Next.js + MySQL.

مهم جدًا:
- المطلوب تنفيذ فعلي للكود، وليس شرح نظري.
- لا تغيّر أسماء الكيانات/الحقول حتى لو كانت بها أخطاء إملائية.
- حافظ على نفس السلوك ونفس المسارات ونفس رسائل الأخطاء قدر الإمكان.

==================================
[الهدف]
==================================
إنشاء نظام:
1) REST API
2) Dashboard لإدارة البيانات (CRUD)
3) Login/Logout بسيط بالجلسات
4) رفع صور
5) MySQL

مطابقة 1:1 مع السلوك الحالي.

==================================
[التقنيات المطلوبة]
==================================
- Next.js (App Router) + TypeScript
- MySQL
- Prisma ORM
- إدارة جلسات عبر Cookie Session (HttpOnly) مع Middleware حماية
- رفع ملفات الصور وتخزينها محليًا داخل public/uploads/prodects
- Validation قوية على السيرفر (Zod أو ما يعادلها)
- Rate limiting على API

==================================
[قاعدة البيانات - مطابقة الأسماء]
==================================
أنشئ الجداول التالية:

جدول users:
- id (PK)
- name (string)
- email (string unique)
- email_verified_at (datetime nullable)
- password (string hashed)
- remember_token (string nullable)
- created_at
- updated_at

جدول prodects:
- id (PK)
- name (string, required)
- descripshin (text, required)   <-- حافظ على هذا الاسم كما هو
- price (decimal 10,2, required)
- image (string nullable)
- created_at
- updated_at

==================================
[المصادقة - Simple Session Auth]
==================================
نفّذ تسجيل دخول بسيط مثل المشروع الأصلي:
- صفحة GET /login
- POST /login
- POST /logout

منطق تسجيل الدخول:
- المدخلات: username + password
- ابحث عن المستخدم حيث:
  - name = username OR email = username
- تحقق كلمة المرور بالهاش
- عند النجاح:
  - regenerate session id
  - خزّن في الجلسة:
    - simple_auth = true
    - simple_auth_user = user.name
    - simple_auth_user_id = user.id
- عند الفشل:
  - أعد المستخدم لنفس الصفحة مع رسالة:
    "Invalid username or password."

الحماية:
- كل صفحات الداشبورد محمية (إذا غير مسجل دخول يتم redirect إلى /login)

==================================
[مسارات الويب - لازم كما هي]
==================================
- GET /login
- POST /login
- POST /logout
- GET /
- GET /ProdectWebController
- GET /prodects/create
- POST /prodects
- GET /prodects/:id/edit
- POST/PUT /prodects/:id (تحديث)
- POST/DELETE /prodects/:id (حذف)

نفّذ صفحات:
- صفحة Login
- صفحة index لعرض الجدول
- صفحة create
- صفحة edit

الواجهة تكون بسيطة جدًا مثل الأصل:
- Table فيه ID, Name, Descripshin, Price, Image, Actions
- أزرار Add / Edit / Delete / Logout
- رسائل success/error واضحة

==================================
[REST API - لازم كما هي]
==================================
المسارات:
- GET /api/prodects
- GET /api/prodects/:id
- POST /api/prodects
- PUT /api/prodects/:id
- DELETE /api/prodects/:id

سلوك GET /api/prodects:
- يدعم query: search أو name
- إذا search موجود والنتيجة فارغة -> 404 برسالة:
  "Prodect not found."
- غير ذلك أعد القائمة بترتيب الأحدث أولًا

الحماية:
- GET endpoints مفتوحة (مع rate limit read)
- POST/PUT/DELETE محمية بهيدر:
  x-api-key
- قارِن مع ADMIN_API_KEY من env
- عند الفشل:
  status 401
  {"message":"Unauthorized: invalid admin API key."}

Rate limit:
- read: 60 request/minute حسب IP
- write: 5 request/minute (على الأقل POST) حسب x-api-key أو IP

==================================
[Validation - مطابقة السلوك]
==================================
Store (web + api):
- name: required|string|max:255
- descripshin: required|string
- price: required|numeric
- image: required|image|mimes:jpg,jpeg,png,webp|max:2048

Update API:
- name: sometimes|required|string|max:255
- descripshin: sometimes|required|string
- price: sometimes|required|numeric
- (لا تفرض image في Update API)

Update Web:
- image اختيارية
- إذا رفع صورة جديدة:
  - احذف القديمة إن وُجدت
  - خزّن الجديدة
- إذا لم يرفع صورة:
  - احتفظ بالقديمة

==================================
[رفع الصور]
==================================
- التخزين في: public/uploads/prodects
- احفظ المسار النسبي في DB مثل: prodects/filename.ext
- عند حذف السجل احذف الصورة من التخزين
- عند فشل حفظ DB بعد رفع صورة، نفّذ cleanup واحذف الصورة المرفوعة

==================================
[معالجة الأخطاء API]
==================================
- Validation error:
  status 422
  {
    "message": "Validation failed.",
    "errors": { ... }
  }

- HTTP errors:
  أعد رسالة الخطأ المناسبة

- Unexpected error:
  status 500
  {"message":"Unexpected server error."}

==================================
[Seeding]
==================================
أنشئ Seeders مطابقة:
- Admin user:
  email: remon@example.com
  name: remon gamal
  password: 112233 (hashed)
- بيانات prodects تجريبية متعددة
- Seeder إضافي Backfill للصور الفارغة (توليد SVG placeholders)

==================================
[ملفات البيئة]
==================================
استخدم env variables:
- DATABASE_URL (MySQL)
- ADMIN_API_KEY
- SESSION_SECRET
- APP_URL

==================================
[معايير القبول]
==================================
- المشروع يعمل local بدون أخطاء
- login/logout يعمل
- dashboard CRUD يعمل كامل
- API يعمل كامل
- حماية x-api-key تعمل
- rate limit يعمل
- رفع/تعديل/حذف الصور يعمل
- MySQL migration + seed ناجحين

==================================
[المخرجات المطلوبة منك]
==================================
1) أنشئ المشروع كاملًا.
2) اعرض شجرة ملفات مختصرة.
3) اعرض محتوى الملفات الأساسية التي أنشأتها/عدلتها.
4) اعرض أوامر التشغيل خطوة بخطوة:
   - install
   - migrate
   - seed
   - run
5) أعطني بيانات الدخول النهائية + أمثلة curl جاهزة للاختبار.

لشات جبتى
أنت مهندس برمجيات Senior. أريدك أن تبني مشروعًا كاملًا “مطابقًا سلوكيًا” لمشروع Laravel الحالي، لكن باستخدام Next.js + MySQL.

مهم جدًا:
- نفّذ كود فعلي وليس شرحًا نظريًا.
- لا تغيّر أسماء الكيانات/الحقول حتى لو كانت بها أخطاء إملائية.
- حافظ على نفس السلوك ونفس المسارات ونفس رسائل الأخطاء قدر الإمكان.
- اعمل خطوة بخطوة واظهر كل ملف تنشئه أو تعدله.

[الهدف]
إنشاء:
1. REST API
2. Dashboard CRUD
3. Login/Logout بسيط بالجلسة
4. رفع صور
5. قاعدة بيانات MySQL

[التقنيات المطلوبة]
- Next.js (App Router) + TypeScript
- Prisma + MySQL
- Cookie Session (HttpOnly) + Middleware حماية
- Zod validation
- Rate limiting للـ API
- Upload صور داخل `public/uploads/prodects`

[قاعدة البيانات - مطابقة 1:1]
جدول users:
- id
- name
- email unique
- email_verified_at nullable
- password hashed
- remember_token nullable
- created_at
- updated_at

جدول prodects:
- id
- name (required)
- descripshin (required text)  <-- اترك الاسم كما هو
- price (decimal 10,2 required)
- image (nullable string)
- created_at
- updated_at

[المصادقة]
- GET /login
- POST /login
- POST /logout

منطق login:
- إدخال: username + password
- البحث: name=username OR email=username
- التحقق من password hash
- عند النجاح:
  - regenerate session id
  - session.simple_auth = true
  - session.simple_auth_user = user.name
  - session.simple_auth_user_id = user.id
- عند الفشل:
  - نفس الصفحة مع الرسالة: `Invalid username or password.`

[مسارات الويب - التزم بها حرفيًا]
- GET /login
- POST /login
- POST /logout
- GET /
- GET /ProdectWebController
- GET /prodects/create
- POST /prodects
- GET /prodects/:id/edit
- PUT /prodects/:id
- DELETE /prodects/:id

[REST API - التزم بها حرفيًا]
- GET /api/prodects
- GET /api/prodects/:id
- POST /api/prodects
- PUT /api/prodects/:id
- DELETE /api/prodects/:id

سلوك GET /api/prodects:
- يدعم `search` أو `name`
- لو search موجود والنتيجة فارغة:
  - 404 برسالة: `Prodect not found.`
- غير ذلك: إرجاع البيانات بالأحدث أولًا

[حماية API]
- GET مفتوح
- POST/PUT/DELETE تتطلب header:
  - `x-api-key`
- القيمة من `ADMIN_API_KEY` داخل env
- عند الفشل:
  - 401
  - `{"message":"Unauthorized: invalid admin API key."}`

[Rate limit]
- read: 60/min لكل IP
- write: 5/min (خصوصًا POST) حسب x-api-key أو IP

[Validation]
Store:
- name: required|string|max:255
- descripshin: required|string
- price: required|numeric
- image: required|image|mimes:jpg,jpeg,png,webp|max:2048

Update API:
- name: sometimes|required|string|max:255
- descripshin: sometimes|required|string
- price: sometimes|required|numeric

Update Web:
- image اختيارية
- لو صورة جديدة: احذف القديمة ثم خزّن الجديدة
- لو لا توجد صورة جديدة: احتفظ بالقديمة

[إدارة الصور]
- خزّن في `public/uploads/prodects`
- احفظ في DB مسار نسبي مثل: `prodects/xxx.jpg`
- عند حذف السجل احذف الصورة
- عند فشل DB بعد upload نفّذ cleanup للصورة

[صيغة أخطاء API]
- Validation:
  - 422
  - `{ "message": "Validation failed.", "errors": {...} }`
- Unexpected:
  - 500
  - `{ "message": "Unexpected server error." }`

[Seeders]
- Admin user:
  - email: remon@example.com
  - name: remon gamal
  - password: 112233 (hashed)
- Seeder لبيانات prodects
- Seeder Backfill للصور الفارغة (SVG placeholders)

[ENV]
- DATABASE_URL
- ADMIN_API_KEY
- SESSION_SECRET
- APP_URL

[المخرجات المطلوبة منك]
1. تنفيذ كامل للمشروع.
2. عرض شجرة ملفات مختصرة.
3. عرض الملفات الأساسية التي أنشأتها/عدلتها.
4. أوامر التشغيل:
   - install
   - migrate
   - seed
   - run
5. بيانات الدخول + أمثلة curl للاختبار.
6. قائمة تحقق نهائية تؤكد أن كل نقطة مطلوبة تم تنفيذها.
