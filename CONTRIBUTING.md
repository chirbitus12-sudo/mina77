# 🤝 دليل المساهمة | Contributing Guide

شكراً لاهتمامك بالمساهمة في **متجر الملف**! 🎉

هذا الدليل يشرح كيفية المساهمة في المشروع خطوة بخطوة.

## 📋 جدول المحتويات

- [كيفية المساهمة](#كيفية-المساهمة)
- [إعداد بيئة التطوير](#إعداد-بيئة-التطوير)
- [معايير الكود](#معايير-الكود)
- [عملية Pull Request](#عملية-pull-request)
- [الإبلاغ عن الأخطاء](#الإبلاغ-عن-الأخطاء)
- [اقتراح ميزات جديدة](#اقتراح-ميزات-جديدة)

## 🛠️ كيفية المساهمة

### 1. Fork المستودع

1. اذهب إلى [github.com/fartougarso/matjar-almailf](https://github.com/fartougarso/matjar-almailf)
2. اضغط على زر **Fork** في أعلى اليمين

### 2. استنساخ Fork محلياً

```bash
git clone https://github.com/USERNAME/matjar-almailf.git
cd matjar-almailf
```

### 3. إضافة الـ upstream الأصلي

```bash
git remote add upstream https://github.com/fartougarso/matjar-almailf.git
```

### 4. إنشاء فرع جديد للميزة

```bash
git checkout -b feature/amazing-feature
# أو
git checkout -b fix/bug-description
```

**قواعد تسمية الفروع:**
- `feature/` - لميزة جديدة
- `fix/` - لإصلاح خطأ
- `docs/` - لتعديل التوثيق
- `refactor/` - لإعادة هيكلة الكود
- `style/` - لتعديلات التصميم

## 💻 إعداد بيئة التطوير

### المتطلبات
- Node.js >= 18.17.0
- Bun >= 1.0.0 (يُفضّل)
- Git

### التثبيت

```bash
# تثبيت الحزم
bun install

# إعداد البيئة
cp .env.example .env
# عدّل القيم في .env

# تهيئة قاعدة البيانات
bun run db:push

# زرع البيانات الأولية
bun run seed

# تشغيل خادم التطوير
bun run dev
```

افتح [http://localhost:3000](http://localhost:3000)

## 📝 معايير الكود

### TypeScript
- استخدم TypeScript في جميع الملفات
- حدد الأنواع بوضوح (تجنب `any` قدر الإمكان)
- استخدم interfaces للكائنات المعقدة

### React/Next.js
- استخدم Server Components افتراضياً
- استخدم `"use client"` فقط عند الحاجة
- اتبع نمط App Router
- استخدم `async/await` للبيانات في Server Components

### التنسيق (Styling)
- استخدم Tailwind CSS classes
- تجنب الـ inline styles
- استخدم classes من `lib/utils.ts` (`cn()`)
- دعم RTL في جميع التصاميم

### الأمان
- لا تضع أسراراً في الكود (استخدم متغيرات البيئة)
- تحقق من جميع المدخلات بـ Zod
- استخدم `sanitizeText()` للنصوص من المستخدم
- لا تستخدم `dangerouslySetInnerHTML` بدون تنظيف

### التسمية
- **الملفات**: `kebab-case` (مثل: `site-header.tsx`)
- **المكونات**: `PascalCase` (مثل: `SiteHeader`)
- **الدوال**: `camelCase` (مثل: `formatPrice`)
- **الثوابت**: `UPPER_SNAKE_CASE` (مثل: `STORE_CONFIG`)
- **أنواع البيانات**: `PascalCase` (مثل: `OrderInfo`)

### الـ Commits
استخدم [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**الأنواع:**
- `feat:` ميزة جديدة
- `fix:` إصلاح خطأ
- `docs:` توثيق
- `style:` تنسيق
- `refactor:` إعادة هيكلة
- `test:` اختبارات
- `chore:` مهام عامة

**أمثلة:**
```
feat: إضافة فلترة المنتجات حسب التصنيف
fix: إصلاح خطأ في رفع صور المنتجات
docs: تحديث README بمعلومات المؤلف
style: تحسين ألوان العناوين لتكون هادئة
```

## 🔍 عملية Pull Request

### قبل الإرسال

1. **تأكد من نجاح الـ lint:**
   ```bash
   bun run lint
   ```

2. **تأكد من نجاح فحص الأنواع:**
   ```bash
   bun run type-check
   ```

3. **اختبر التغييرات محلياً:**
   ```bash
   bun run dev
   ```

4. **حدّث التوثيق إذا لزم الأمر**

### خطوات PR

1. **Commit تغييراتك:**
   ```bash
   git add .
   git commit -m "feat: وصف التغيير"
   ```

2. **Push إلى fork:**
   ```bash
   git push origin feature/amazing-feature
   ```

3. **افتح Pull Request:**
   - اذهب إلى GitHub
   - اضغط **Compare & pull request**
   - املأ القالب:
     - عنوان واضح
     - وصف التغييرات
     - رقم Issue المرتبط (إن وجد)
     - screenshots (إن وجدت)

4. **انتظر المراجعة:**
   - سنراجع الكود
   - قد نطلب تعديلات
   - بمجرد الموافقة، سيتم الدمج

## 🐛 الإبلاغ عن الأخطاء

### قبل الإبلاغ

1. ابحث في [Issues الموجودة](https://github.com/fartougarso/matjar-almailf/issues) للتأكد من عدم تكرارها
2. تأكد من استخدام أحدث إصدار

### قالب الإبلاغ

```markdown
**وصف الخطأ**
وصف واضح ومختصر للخطأ.

**خطوات إعادة الإنتاج**
1. اذهب إلى '...'
2. اضغط على '...'
3. انزل إلى '...'
4. شاهد الخطأ

**السلوك المتوقع**
وصف ما كنت تتوقع حدوثه.

**Screenshots**
إن وجدت، أضف screenshots.

**البيئة:**
- OS: [مثال: iOS, Windows 11]
- المتصفح: [مثال: Chrome, Safari]
- الإصدار: [مثال: 22]
- Node.js: [مثال: 20.10.0]
```

## 💡 اقتراح ميزات جديدة

### قالب الاقتراح

```markdown
**هل اقتراحك مرتبط بمشكلة؟**
وصف المشكلة.

**الحل المقترح**
وصف ما تريد حدوثه.

**البدائل المقترحة**
وصف البدائل التي فكرت فيها.

**معلومات إضافية**
أي سياق آخر حول الاقتراح.
```

## 🌟 أفضل الممارسات

### ✅ افعل
- اكتب كوداً نظيفاً ومقروءاً
- أضف تعليقات للكود المعقد
- اتبع نفس نمط الكود الموجود
- اختبر تغييراتك قبل PR
- كن محترماً في المناقشات

### ❌ لا تفعل
- لا تضف dependencies غير ضرورية
- لا تتجاهل الـ lint errors
- لا تضع أسراراً في الكود
- لا تعدل ملفات الإعداد بدون مناقشة
- لا ترسل PR بدون اختبار

## 📞 التواصل

- 📧 البريد: fartougarso@gmail.com
- 🐛 [Issues](https://github.com/fartougarso/matjar-almailf/issues)
- 💬 [Discussions](https://github.com/fartougarso/matjar-almailf/discussions)

---

<div align="center">

**شكراً لمساهمتك في متجر الملف! 🎉**

</div>
