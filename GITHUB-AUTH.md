# 🔐 إعداد GitHub - دليل سريع

## ⚠️ مهم: GitHub لا يقبل كلمات المرور العادية!

تحتاج إلى **Personal Access Token** بدلاً من كلمة المرور.

---

## 📝 الخطوة 1: إنشاء Personal Access Token

### افتح المتصفح واتبع هذه الخطوات:

**1. اذهب إلى:**
```
https://github.com/settings/tokens/new
```

**2. املأ البيانات:**
- **Note**: `KAZAMEZA Platform`
- **Expiration**: `No expiration` (أو 90 days)
- **Select scopes**: ضع علامة ✓ على:
  - ✅ `repo` (كل الخيارات تحتها)

**3. اضغط** "Generate token" في الأسفل

**4. انسخ الـ Token** (يظهر مرة واحدة فقط!)
- سيكون شكله: `ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxx`

---

## 📝 الخطوة 2: إنشاء Repository

**1. اذهب إلى:**
```
https://github.com/new
```

**2. املأ البيانات:**
- **Repository name**: `kazameza-platform`
- **Description**: `منصة KAZAMEZA`
- اختر: **Public** أو **Private**
- ⚠️ **لا تضف** README أو .gitignore

**3. اضغط** "Create repository"

---

## 📝 الخطوة 3: رفع المشروع

بعد إنشاء الـ Token والـ Repository، شغّل:

```bash
git push -u origin main
```

**عندما يطلب منك:**
- **Username**: `onlinestore74`
- **Password**: الصق الـ **Personal Access Token** (ليس كلمة المرور!)

---

## ✅ إعدادات Git (تم بالفعل):

- ✅ Email: windowch8@gmail.com
- ✅ Username: onlinestore74
- ✅ Remote: https://github.com/onlinestore74/kazameza-platform.git

---

## 🎯 ملخص الخطوات:

1. [ ] إنشاء Personal Access Token
2. [ ] إنشاء Repository على GitHub
3. [ ] تشغيل `git push -u origin main`
4. [ ] لصق الـ Token عند طلب Password

---

## 🆘 بدائل أسهل:

### استخدام GitHub Desktop (موصى به للمبتدئين):

**1. حمّل GitHub Desktop:**
```
https://desktop.github.com
```

**2. سجل دخول** بحسابك

**3. اضغط** "Add Existing Repository"

**4. اختر** مجلد المشروع

**5. اضغط** "Publish repository"

**انتهى!** 🎉

---

**أيهما تفضل؟**
- Personal Access Token (أسرع)
- GitHub Desktop (أسهل)
