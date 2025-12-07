# 📝 ملخص سريع للنشر

## ✅ ما تحتاجه:

### 1. حساب GitHub (مجاني)
- رابط التسجيل: https://github.com/signup
- **الوقت**: دقيقتان

### 2. حساب Vercel (مجاني)
- رابط التسجيل: https://vercel.com/signup
- سجل دخول بحساب GitHub
- **الوقت**: دقيقة واحدة

### 3. حساب Supabase (مجاني)
- رابط التسجيل: https://supabase.com/dashboard
- سجل دخول بحساب GitHub
- **الوقت**: 3 دقائق

### 4. (اختياري) حساب Cloudinary
- رابط التسجيل: https://cloudinary.com/users/register_free
- **الوقت**: دقيقتان

---

## 🚀 خطوات النشر السريعة (15 دقيقة)

### الخطوة 1: رفع على GitHub (5 دقائق)
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/kazameza.git
git push -u origin main
```

### الخطوة 2: إعداد Supabase (5 دقائق)
1. أنشئ مشروع جديد
2. انسخ رابط الاتصال (Connection String)
3. في مجلد المشروع:
```bash
# انسخ schema.supabase.prisma فوق schema.prisma
copy prisma\schema.supabase.prisma prisma\schema.prisma

# حدّث .env بالرابط من Supabase
# DATABASE_URL="postgresql://..."

# ارفع الجداول
npx prisma db push
```

### الخطوة 3: النشر على Vercel (5 دقائق)
1. استورد المشروع من GitHub
2. أضف المتغيرات البيئية:
   - `DATABASE_URL` (من Supabase)
   - `NEXTAUTH_SECRET` (ولّد واحد عشوائي)
   - `NEXTAUTH_URL` (سيكون https://your-app.vercel.app)
3. اضغط Deploy

---

## 🎯 المتغيرات المطلوبة في Vercel

```env
# مطلوب
DATABASE_URL="postgresql://postgres.xxx:PASSWORD@xxx.supabase.com:6543/postgres"
NEXTAUTH_SECRET="توليد_عشوائي_32_حرف"
NEXTAUTH_URL="https://your-app.vercel.app"

# اختياري (للصور)
CLOUDINARY_CLOUD_NAME="your-name"
CLOUDINARY_API_KEY="123456"
CLOUDINARY_API_SECRET="secret"
```

---

## 🔑 توليد NEXTAUTH_SECRET

افتح Terminal واكتب:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## ✨ بعد النشر

1. افتح رابط Vercel الخاص بك
2. سجل حساب جديد (اختر دور ADMIN)
3. ابدأ الاستخدام!

---

## 📞 للمساعدة

راجع ملف `DEPLOYMENT.md` للتفاصيل الكاملة
