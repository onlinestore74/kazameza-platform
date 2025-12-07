# ✅ قائمة التحقق النهائية للنشر

## قبل النشر

- [ ] تأكد من أن المشروع يعمل محلياً (`npm run dev`)
- [ ] تأكد من نجاح البناء (`npm run build`)
- [ ] راجع ملف `.env` وتأكد من عدم وجود بيانات حساسة

## الحسابات المطلوبة

- [ ] حساب GitHub (https://github.com/signup)
- [ ] حساب Vercel (https://vercel.com/signup)
- [ ] حساب Supabase (https://supabase.com/dashboard)
- [ ] (اختياري) حساب Cloudinary (https://cloudinary.com/users/register_free)

## خطوات النشر

### 1. GitHub
- [ ] `git init`
- [ ] `git add .`
- [ ] `git commit -m "Initial commit"`
- [ ] أنشئ repository على GitHub
- [ ] `git remote add origin URL`
- [ ] `git push -u origin main`

### 2. Supabase
- [ ] أنشئ مشروع جديد
- [ ] احفظ كلمة مرور قاعدة البيانات
- [ ] انسخ Connection String
- [ ] استبدل `schema.prisma` بـ `schema.supabase.prisma`
- [ ] حدّث `DATABASE_URL` في `.env`
- [ ] شغّل `npx prisma db push`

### 3. Vercel
- [ ] استورد المشروع من GitHub
- [ ] أضف `DATABASE_URL`
- [ ] أضف `NEXTAUTH_SECRET` (ولّد عشوائي)
- [ ] أضف `NEXTAUTH_URL` (رابط Vercel)
- [ ] (اختياري) أضف متغيرات Cloudinary
- [ ] اضغط Deploy

## بعد النشر

- [ ] افتح الموقع وتأكد من عمله
- [ ] سجل حساب Admin
- [ ] أضف منتج تجريبي
- [ ] اختبر سير عمل الطلبات
- [ ] تحقق من الإشعارات
- [ ] اختبر الدردشة

## الروابط المهمة

- **الموقع المحلي**: http://localhost:3000
- **الموقع المنشور**: https://your-app.vercel.app
- **Supabase Dashboard**: https://supabase.com/dashboard
- **Vercel Dashboard**: https://vercel.com/dashboard

## المساعدة

راجع:
- `DEPLOY-QUICK.md` - ملخص سريع (15 دقيقة)
- `DEPLOYMENT.md` - دليل شامل مفصل
- `README.md` - نظرة عامة على المشروع
- `QUICKSTART.md` - دليل الاستخدام

---

**جاهز للانطلاق! 🚀**
