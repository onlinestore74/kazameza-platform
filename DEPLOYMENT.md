# 🚀 دليل النشر - KAZAMEZA

## الخيار 1: GitHub + Vercel (الأسهل - موصى به)

### الخطوة 1: رفع المشروع على GitHub

#### 1.1 إنشاء Repository جديد
```bash
# في مجلد المشروع
git init
git add .
git commit -m "Initial commit - KAZAMEZA Platform"
```

#### 1.2 إنشاء Repository على GitHub
1. اذهب إلى https://github.com/new
2. اسم المشروع: `kazameza-platform`
3. اجعله Private أو Public حسب رغبتك
4. **لا تضف** README أو .gitignore (موجودين بالفعل)
5. اضغط "Create repository"

#### 1.3 ربط المشروع ورفعه
```bash
git remote add origin https://github.com/YOUR_USERNAME/kazameza-platform.git
git branch -M main
git push -u origin main
```

### الخطوة 2: النشر على Vercel (مجاني)

#### 2.1 إنشاء حساب Vercel
1. اذهب إلى https://vercel.com
2. سجل دخول باستخدام حساب GitHub

#### 2.2 استيراد المشروع
1. اضغط "Add New Project"
2. اختر `kazameza-platform` من قائمة المشاريع
3. اضغط "Import"

#### 2.3 إعداد المتغيرات البيئية
في صفحة الإعدادات، أضف:

```env
# Database (سنستخدم Supabase)
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?schema=public"

# NextAuth
NEXTAUTH_SECRET="your-random-secret-key-here"
NEXTAUTH_URL="https://your-app.vercel.app"

# Cloudinary (اختياري)
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
```

#### 2.4 النشر
اضغط "Deploy" وانتظر 2-3 دقائق

---

## الخيار 2: Supabase كقاعدة بيانات

### الخطوة 1: إنشاء مشروع Supabase

#### 1.1 إنشاء حساب
1. اذهب إلى https://supabase.com
2. سجل دخول بحساب GitHub
3. اضغط "New Project"

#### 1.2 إعدادات المشروع
- **Name**: kazameza-db
- **Database Password**: اختر كلمة مرور قوية (احفظها!)
- **Region**: اختر أقرب منطقة (مثل Frankfurt لأوروبا)
- اضغط "Create new project"

#### 1.3 الحصول على رابط الاتصال
1. من القائمة الجانبية، اختر "Settings" → "Database"
2. انسخ "Connection String" من قسم "Connection pooling"
3. استبدل `[YOUR-PASSWORD]` بكلمة المرور التي اخترتها

مثال:
```
postgresql://postgres.xxxxx:[YOUR-PASSWORD]@aws-0-eu-central-1.pooler.supabase.com:6543/postgres
```

### الخطوة 2: تحديث المشروع لـ Supabase

#### 2.1 تحديث schema.prisma
```bash
# افتح prisma/schema.prisma
# غيّر السطر 9 من:
provider = "sqlite"

# إلى:
provider = "postgresql"
```

#### 2.2 تحديث .env
```env
DATABASE_URL="postgresql://postgres.xxxxx:[YOUR-PASSWORD]@aws-0-eu-central-1.pooler.supabase.com:6543/postgres"
```

#### 2.3 رفع الجداول إلى Supabase
```bash
npx prisma db push
```

---

## الخطوة 3: إعداد Cloudinary (للصور)

### 3.1 إنشاء حساب مجاني
1. اذهب إلى https://cloudinary.com/users/register_free
2. سجل حساب جديد

### 3.2 الحصول على المفاتيح
1. من Dashboard، ستجد:
   - **Cloud Name**
   - **API Key**
   - **API Secret**

### 3.3 إضافتها للمتغيرات
```env
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="123456789012345"
CLOUDINARY_API_SECRET="abcdefghijklmnopqrstuvwxyz"
```

---

## الخطوة 4: توليد NEXTAUTH_SECRET

### طريقة سريعة
```bash
# في Terminal
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

انسخ النتيجة واستخدمها في:
```env
NEXTAUTH_SECRET="النتيجة_هنا"
```

---

## الخطوة 5: النشر النهائي

### على Vercel:
1. ارفع التغييرات على GitHub:
```bash
git add .
git commit -m "Update for production with Supabase"
git push
```

2. Vercel ستنشر تلقائياً!

### رابط الموقع:
سيكون على شكل: `https://kazameza-platform.vercel.app`

---

## ✅ قائمة التحقق النهائية

- [ ] رفع المشروع على GitHub
- [ ] إنشاء مشروع Supabase
- [ ] تحديث `schema.prisma` لـ PostgreSQL
- [ ] تحديث `DATABASE_URL` في Vercel
- [ ] إضافة `NEXTAUTH_SECRET`
- [ ] إضافة `NEXTAUTH_URL` (رابط Vercel)
- [ ] (اختياري) إعداد Cloudinary
- [ ] تشغيل `npx prisma db push`
- [ ] النشر على Vercel

---

## 🔧 أوامر مفيدة

```bash
# التحقق من الاتصال بقاعدة البيانات
npx prisma db push

# فتح Prisma Studio لإدارة البيانات
npx prisma studio

# عرض الجداول
npx prisma db pull
```

---

## 🆘 حل المشاكل الشائعة

### خطأ: "Can't reach database server"
- تأكد من رابط DATABASE_URL صحيح
- تأكد من استبدال `[YOUR-PASSWORD]` بكلمة المرور الفعلية

### خطأ: "Invalid NEXTAUTH_URL"
- تأكد من أن NEXTAUTH_URL يطابق رابط Vercel بالضبط
- يجب أن يبدأ بـ `https://`

### الصور لا تعمل
- تأكد من إضافة متغيرات Cloudinary الثلاثة
- أو استخدم روابط صور مباشرة مؤقتاً

---

## 📊 التكلفة

| الخدمة | الخطة المجانية | الحد |
|--------|----------------|------|
| **Vercel** | مجاني | 100 GB Bandwidth/شهر |
| **Supabase** | مجاني | 500 MB Database، 1 GB File Storage |
| **Cloudinary** | مجاني | 25 GB Storage، 25 GB Bandwidth/شهر |

**المجموع: 0$ شهرياً** للبداية! 🎉

---

## 🎯 الخطوات التالية بعد النشر

1. **اختبر الموقع** على الرابط المباشر
2. **أنشئ حساب مدير** أولاً
3. **أضف بعض المنتجات** للاختبار
4. **شارك الرابط** مع المستخدمين

---

**جاهز للانطلاق! 🚀**
