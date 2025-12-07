# 🎯 خطوات الإعداد لمشروعك على Supabase

## مشروعك: ljzdpwoznjjfznjxurcl.supabase.co

### الخطوة 1: الحصول على رابط الاتصال

1. اذهب إلى: https://supabase.com/dashboard/project/ljzdpwoznjjfznjxurcl/settings/database
2. ابحث عن قسم **"Connection string"**
3. اختر **"Connection pooling"** (الأفضل للإنتاج)
4. انسخ الرابط - سيكون بهذا الشكل:

```
postgresql://postgres.ljzdpwoznjjfznjxurcl:[YOUR-PASSWORD]@aws-0-eu-central-1.pooler.supabase.com:6543/postgres
```

⚠️ **مهم**: استبدل `[YOUR-PASSWORD]` بكلمة المرور التي اخترتها عند إنشاء المشروع

---

### الخطوة 1.5: مفاتيح Supabase API (للمستقبل)

لديك أيضاً هذه المفاتيح (قد تحتاجها لاحقاً):

**Supabase URL**: `https://ljzdpwoznjjfznjxurcl.supabase.co`

**Anon Key** (المفتاح العام):
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImxqemRwd296bmpqZnpuanh1cmNsIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjUxMDU5OTksImV4cCI6MjA4MDY4MTk5OX0.gt5aUSSEWhBzkLObsmp6U5uNAz7defOGh4TrhxuUw6c
```

💡 **ملاحظة**: لا تحتاج هذه المفاتيح الآن لأننا نستخدم Prisma مباشرة، لكن احتفظ بها للمستقبل إذا أردت استخدام Supabase Client.

---

### الخطوة 2: تحديث ملف .env

افتح ملف `.env` في مجلد المشروع وحدّث السطر التالي:

```env
DATABASE_URL="postgresql://postgres.ljzdpwoznjjfznjxurcl:YOUR_PASSWORD_HERE@aws-0-eu-central-1.pooler.supabase.com:6543/postgres"
```

---

### الخطوة 3: تحديث Schema لـ PostgreSQL

شغّل الأمر التالي لنسخ schema الجاهز:

```bash
# في Windows PowerShell
copy prisma\schema.supabase.prisma prisma\schema.prisma

# أو يدوياً: افتح schema.supabase.prisma وانسخ محتواه إلى schema.prisma
```

---

### الخطوة 4: رفع الجداول إلى Supabase

```bash
npx prisma db push
```

إذا نجحت، ستشاهد رسالة:
```
✔ Your database is now in sync with your Prisma schema
```

---

### الخطوة 5: التحقق من الجداول

1. اذهب إلى: https://supabase.com/dashboard/project/ljzdpwoznjjfznjxurcl/editor
2. ستشاهد جميع الجداول:
   - User
   - Wallet
   - Product
   - Order
   - OrderItem
   - Transaction
   - Ticket
   - Message
   - Notification
   - VerificationDoc

---

### الخطوة 6: اختبار الاتصال محلياً

```bash
npm run dev
```

افتح http://localhost:3000 وسجل حساب جديد - إذا نجح، قاعدة البيانات تعمل! ✅

---

## 🚀 الخطوة التالية: النشر على Vercel

بعد التأكد من عمل قاعدة البيانات محلياً:

1. ارفع المشروع على GitHub
2. استورده في Vercel
3. أضف المتغيرات البيئية (نفس `.env` لكن مع رابط Vercel)

---

## 🆘 حل المشاكل

### خطأ: "Can't reach database server"
- تأكد من كلمة المرور صحيحة
- تأكد من عدم وجود مسافات في الرابط

### خطأ: "SSL connection required"
أضف `?sslmode=require` في نهاية الرابط:
```
DATABASE_URL="postgresql://...postgres?sslmode=require"
```

---

**جاهز للمتابعة؟** 🎉
