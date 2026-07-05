# 🛍️ متجر الملف | Matjar AlMailf

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Next.js](https://img.shields.io/badge/Next.js-16-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748)

**متجر منتجات رقمية احترافي بالعربية مع دفع CCP ولوحة تحكم متكاملة**

[المميزات](#-المميزات) •
[التقنيات](#-التقنيات) •
[التثبيت](#-التثبيت) •
[الاستخدام](#-الاستخدام) •
[النشر](#-النشر) •
[الترخيص](#-الترخيص)

</div>

---

## 📖 نبذة عن المشروع

**متجر الملف** هو متجر إلكتروني متخصص في بيع المنتجات الرقمية (كتب إلكترونية، قوالب تصميم، ملفات PDF، وملفات مضغوطة) باللغة العربية مع دعم كامل لاتجاه RTL. يستخدم نظام دفع آمن عبر بريدي موب (CCP) الجزائري، مع إشعارات بريدية تلقالية ولوحة تحكم متكاملة لإدارة المنتجات والطلبات.

## ✨ المميزات

### 🛒 للعملاء
- 🏠 صفحة رئيسية أنيقة بتصميم عصري وألوان زاهية
- 📦 صفحة تفاصيل المنتج مع معرض صور ووصف كامل
- 🎯 فلترة المنتجات حسب التصنيفات (كتب إلكترونية، قوالب تصميم، ملفات PDF، ملفات مضغوطة)
- 💳 صفحة دفع احترافية مع معلومات CCP ورفع وصل الدفع
- 📧 تأكيد فوري للطلب عبر البريد الإلكتروني (مع وصل الدفع مرفقاً)
- ⬇️ استلام رابط تحميل آمن بعد تأكيد الدفع
- 📱 تصميم متجاوب بالكامل (Mobile-first)

### 🔐 للإدارة
- 🛡️ لوحة تحكم محمية بكلمة مرور (JWT + bcrypt)
- 📊 لوحة قيادة بإحصائيات (طلبات، إيرادات، تحويلات)
- 📋 إدارة الطلبات: بحث، فلترة، تغيير الحالة، **حذف**
- 📦 إدارة المنتجات: إضافة/تعديل/حذف + رفع صور وملفات رقمية
- 📧 إرسال تلقائي لرابط التحميل عند تأكيد الدفع
- 🗂️ تصنيف المنتجات في 4 فئات رئيسية

### 🎨 التصميم
- ألوان زاهية ومريحة للعين (برتقالي، وردي، فيروزي، أخضر)
- خطوط عربية احترافية (Cairo, Tajawal)
- عناوين هادئة وواضحة للقراءة المريحة
- تأثيرات حركية لطيفة (animations)
- دعم كامل لـ Dark Mode

## 🛠️ التقنيات

| الفئة | التقنية | الإصدار |
|------|---------|---------|
| **Frontend** | Next.js (App Router) | 16 |
| **Language** | TypeScript | 5 |
| **UI Library** | React | 19 |
| **Styling** | Tailwind CSS | 4 |
| **Components** | shadcn/ui + Radix UI | - |
| **Icons** | Lucide React | 0.525 |
| **Backend** | Next.js API Routes | - |
| **ORM** | Prisma | 6 |
| **Database** | SQLite (افتراضي) - يمكن التبديل إلى PostgreSQL/MySQL | - |
| **Auth** | JWT + bcrypt + HTTP-only cookies | - |
| **Email** | Nodemailer + SMTP | 9 |
| **Validation** | Zod | 4 |

## 📦 التثبيت

### المتطلبات الأساسية
- [Node.js](https://nodejs.org/) >= 18.17.0
- [Bun](https://bun.sh/) >= 1.0.0 (يُفضّل)
- [Git](https://git-scm.com/)

### خطوات التثبيت

1. **استنساخ المستودع**
   ```bash
   git clone https://github.com/fartougarso/matjar-almailf.git
   cd matjar-almailf
   ```

2. **تثبيت الحزم**
   ```bash
   bun install
   # أو
   npm install
   ```

3. **إعداد متغيرات البيئة**
   ```bash
   cp .env.example .env
   ```
   عدّل القيم في ملف `.env` حسب احتياجك (راجع [متغيرات البيئة](#-متغيرات-البيئة)).

4. **تهيئة قاعدة البيانات**
   ```bash
   bun run db:push
   ```

5. **زرع البيانات الأولية** (اختياري - ينشئ حساب مدير و6 منتجات تجريبية)
   ```bash
   bun run seed
   ```

6. **تشغيل المشروع**
   ```bash
   bun run dev
   ```
   افتح: http://localhost:3000

## 🚀 الاستخدام

### بنية المشروع

```
matjar-almailf/
├── 📁 prisma/
│   └── schema.prisma              # مخطط قاعدة البيانات
├── 📁 public/
│   ├── uploads/                   # الملفات المرفوعة
│   └── logo.svg                   # شعار المتجر
├── 📁 scripts/
│   └── seed.ts                    # سكربت زرع البيانات
├── 📁 src/
│   ├── 📁 app/
│   │   ├── page.tsx               # 🏠 صفحة المدير (/)
│   │   ├── 📁 shop/               # 🛍️ صفحات العميل (/shop/*)
│   │   │   ├── page.tsx
│   │   │   ├── product/[id]/
│   │   │   ├── checkout/[id]/
│   │   │   └── order/success/
│   │   ├── 📁 admin/              # 🔐 لوحة الإدارة (/admin/*)
│   │   │   ├── login/
│   │   │   └── (dashboard)/
│   │   └── 📁 api/                # 🛠️ APIs
│   ├── 📁 components/
│   │   ├── ui/                    # مكونات shadcn/ui
│   │   ├── site-header.tsx
│   │   ├── site-footer.tsx
│   │   ├── product-card.tsx
│   │   ├── products-section.tsx
│   │   └── admin-sidebar.tsx
│   └── 📁 lib/
│       ├── auth.ts                # المصادقة JWT
│       ├── email.ts               # إرسال البريد
│       ├── upload.ts              # رفع الملفات
│       ├── validation.ts          # التحقق بـ Zod
│       ├── config.ts              # إعدادات المتجر
│       └── utils-store.ts         # دوال مساعدة
├── .env.example                   # قالب متغيرات البيئة
├── .gitignore
├── LICENSE                        # ترخيص MIT
├── README.md
├── CONTRIBUTING.md                # دليل المساهمة
├── CHANGELOG.md                   # سجل التغييرات
└── package.json
```

### بيانات الدخول الافتراضية

بعد تشغيل `bun run seed`:
- **البريد**: `fartougarso@gmail.com`
- **كلمة المرور**: `QaqdHyTY6GF4hss`

⚠️ **غيّر كلمة المرور فوراً في الإنتاج** عبر تحديث `ADMIN_PASSWORD` في `.env` وإعادة تشغيل `bun run seed`.

### الأوامر المتاحة

| الأمر | الوصف |
|------|-------|
| `bun run dev` | تشغيل خادم التطوير |
| `bun run build` | بناء نسخة الإنتاج |
| `bun run start` | تشغيل نسخة الإنتاج |
| `bun run lint` | فحص الكود بـ ESLint |
| `bun run seed` | زرع البيانات الأولية |
| `bun run db:push` | تحديث قاعدة البيانات |
| `bun run db:generate` | توليد عميل Prisma |
| `bun run db:studio` | فتح Prisma Studio (واجهة رسومية) |
| `bun run format` | تنسيق الكود تلقائياً |
| `bun run clean` | تنظيف ملفات البناء |
| `bun run type-check` | فحص أنواع TypeScript |

## ⚙️ متغيرات البيئة

انسخ `.env.example` إلى `.env` وعدّل القيم:

```env
# قاعدة البيانات
DATABASE_URL="file:./db/custom.db"

# المصادقة (سر JWT - غيّره في الإنتاج!)
JWT_SECRET="your-super-secret-jwt-key-change-me"

# حساب المدير
ADMIN_EMAIL="fartougarso@gmail.com"
ADMIN_PASSWORD="change-this-password"

# رابط الموقع
NEXT_PUBLIC_SITE_URL="http://localhost:3000"

# معلومات CCP (بريدي موب)
CCP_ACCOUNT_NUMBER="11833185"
CCP_KEY="04"
NEXT_PUBLIC_CCP_ACCOUNT_NUMBER="11833185"
NEXT_PUBLIC_CCP_KEY="04"

# البريد الإلكتروني (SMTP)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"
SMTP_FROM="متجر الملف <no-reply@yourdomain.com>"
```

### الحصول على كلمة مرور تطبيق Gmail
1. اذهب إلى [Google Account Settings](https://myaccount.google.com/)
2. الأمان → التحقق بخطوتين → تفعيل
3. **كلمات مرور التطبيقات** → إنشاء كلمة مرور جديدة
4. استخدم هذه الكلمة في `SMTP_PASS`

## 🗄️ قاعدة البيانات

### الجداول الرئيسية

| الجدول | الوصف |
|--------|-------|
| `User` | المستخدمون (مديرون/عملاء) |
| `Product` | المنتجات الرقمية مع ملفاتها |
| `Order` | الطلبات مع حالة الدفع |
| `Payment` | سجلات الدفع لكل طلب |

### التبديل إلى PostgreSQL (للإنتاج)

1. عدّل `prisma/schema.prisma`:
   ```prisma
   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }
   ```

2. حدّث `DATABASE_URL` في `.env`:
   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/matjar_almailf?schema=public"
   ```

3. أعد التهيئة:
   ```bash
   bun run db:push
   bun run seed
   ```

## 💳 نظام الدفع (بريدي موب - CCP)

### تدفق الدفع
1. العميل يختار منتجاً ويملأ النموذج
2. العميل يحوّل المبلغ عبر بريدي موب إلى حساب CCP
3. العميل يدخل رقم العملية ويرفع صورة الوصل (اختياري)
4. يصل إشعار للإدارة وتأكيد للعميل (مع وصل الدفع مرفقاً)
5. تتم مراجعة الدفع من لوحة الإدارة
6. عند التأكيد، يُرسل رابط التحميل تلقائياً

### إعداد معلومات CCP
عدّل القيم في `.env`:
```env
CCP_ACCOUNT_NUMBER="رقم حسابك"
CCP_KEY="المفتاح"
```

## 📧 إعداد البريد الإلكتروني

### وضع التطوير (افتراضي)
إذا لم تُضبط إعدادات SMTP، تُطبع رسائل البريد إلى الكونسول فقط.

### وضع الإنتاج
أضف إعدادات SMTP في `.env` (راجع [متغيرات البيئة](#-متغيرات-البيئة)).

## 🔒 الأمان

- ✅ كلمات المرور مشفّرة بـ bcrypt (10 rounds)
- ✅ JWT في HTTP-only cookies (منع XSS)
- ✅ التحقق من جميع المدخلات بـ Zod
- ✅ حماية من XSS (تنظيف النصوص)
- ✅ حماية من SQL Injection (Prisma parameterized queries)
- ✅ حماية مسارات الإدارة بالمصادقة
- ✅ روابط تحميل بـ token فريد وآمن
- ✅ صلاحية رابط التحميل 7 أيام + 5 محاولات تحميل كحد أقصى

## 🌐 النشر

### Vercel (موصى به)

1. ارفع المشروع إلى GitHub
2. اذهب إلى [vercel.com](https://vercel.com) واربط المستودع
3. أضف متغيرات البيئة في إعدادات Vercel
4. للإنتاج، استخدم PostgreSQL (Neon, Supabase, أو Vercel Postgres)
5. انشر! 🚀

### خوادم أخرى (VPS)

1. `bun run build`
2. شغّل بـ `bun run start`
3. استخدم reverse proxy (Nginx/Caddy) مع شهادة SSL
4. أعد توجيه `/uploads/*` إلى مجلد التخزين الدائم

## 🤝 المساهمة

راجع [CONTRIBUTING.md](CONTRIBUTING.md) للتفاصيل حول كيفية المساهمة في المشروع.

### الخطوات الأساسية:
1. Fork المشروع
2. أنشئ فرعاً جديداً (`git checkout -b feature/amazing-feature`)
3. ا-commit تغييراتك (`git commit -m 'Add amazing feature'`)
4. Push إلى الفرع (`git push origin feature/amazing-feature`)
5. افتح Pull Request

## 📝 سجل التغييرات

راجع [CHANGELOG.md](CHANGELOG.md) لمعرفة آخر التحديثات والإصدارات.

## 📊 إحصائيات المشروع

- 📦 **+50** ملف كود
- 🎨 **+30** مكون UI
- 🔌 **+15** API endpoint
- 🌍 **100%** عربي مع دعم RTL
- 📱 **100%** متجاوب

## 👥 المؤلف

**fartougarso**
- 📧 البريد: fartougarso@gmail.com
- 🐙 GitHub: [@fartougarso](https://github.com/fartougarso)

## 📄 الترخيص

هذا المشروع مرخّص تحت رخصة MIT - راجع [LICENSE](LICENSE) للتفاصيل.

## 🙏 شكر خاص

- [Next.js](https://nextjs.org/) - إطار العمل
- [Tailwind CSS](https://tailwindcss.com/) - التنسيق
- [shadcn/ui](https://ui.shadcn.com/) - مكونات UI
- [Prisma](https://www.prisma.io/) - ORM
- [Lucide](https://lucide.dev/) - الأيقونات
- جميع المساهمين في المصدر المفتوح 💜

---

<div align="center">

**صُمّم بـ ❤️ في الجزائر 🇩🇿**

إذا أعجبك المشروع، لا تنسَ إعطاؤه ⭐ على GitHub!

</div>
