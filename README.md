# سقسي - منصة المساعدة المجانية

منصة مجانية ومفتوحة المصدر للمساعدة وحل المشاكل، مبنية بـ PHP و Tailwind CSS.

## ✨ المميزات

- 🔐 نظام تسجيل دخول آمن
- 💬 طرح الأسئلة والإجابة عليها
- 🏷️ تصنيفات منظمة للأسئلة
- 🖼️ دعم الصور التوضيحية
- � نظام تصويت للإجابات
- 🌙 وضع داكن/فاتح
- 📱 تصميم متجاوب مع جميع الأجهزة
- 🔍 بحث متقدم في الأسئلة
- 👤 ملفات شخصية للمستخدمين
- 🛡️ حماية CSRF

## 🚀 التثبيت

### المتطلبات
- PHP 7.4 أو أحدث
- MySQL 5.7 أو أحدث
- خادم ويب (Apache/Nginx)

### خطوات التثبيت

1. **استنساخ المشروع**
```bash
git clone https://github.com/yourusername/saqsi.git
cd saqsi
```

2. **إنشاء قاعدة البيانات**
```bash
mysql -u root -p
CREATE DATABASE saqsi_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

3. **تكوين قاعدة البيانات**
```bash
# تعديل app/config.php
const DB_HOST = 'localhost';
const DB_NAME = 'saqsi_db';
const DB_USER = 'your_username';
const DB_PASS = 'your_password';
```

4. **استيراد قاعدة البيانات**
```bash
mysql -u root -p saqsi_db < app/schema.sql
```

5. **إنشاء مجلد التحميلات**
```bash
mkdir -p storage/uploads
chmod 755 storage/uploads
```

6. **تكوين الخادم**
```bash
# Apache (.htaccess)
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ public/$1 [L]
```

## 📁 هيكل المشروع

```
saqsi/
├── app/                    # منطق التطبيق
│   ├── config.php         # إعدادات قاعدة البيانات
│   ├── auth.php           # وظائف المصادقة
│   ├── helpers.php        # وظائف مساعدة
│   ├── QuestionModel.php  # نموذج الأسئلة
│   ├── AnswerModel.php    # نموذج الإجابات
│   └── schema.sql         # هيكل قاعدة البيانات
├── public/                 # الملفات العامة
│   ├── assets/            # الأصول (صور، خطوط، وغيرها)
│   ├── partials/          # أجزاء مشتركة
│   ├── index.php          # الصفحة الرئيسية
│   ├── ask.php            # صفحة طرح السؤال
│   ├── question.php       # عرض السؤال
│   ├── category.php       # عرض التصنيف
│   ├── login.php          # تسجيل الدخول
│   ├── register.php       # إنشاء حساب
│   ├── profile.php        # الملف الشخصي
│   ├── about.php          # حول الموقع
│   ├── contact.php        # اتصل بنا
│   └── privacy.php        # سياسة الخصوصية
└── storage/               # ملفات التحميل
    └── uploads/           # الصور المرفقة
```

## 🎨 التخصيص

### الألوان والتصميم (Tailwind CSS)
المشروع يستخدم Tailwind CSS عبر الـ CDN مع الإضافات Typography و Line Clamp.

- تفعيل Tailwind والإضافات موجود في: `public/partials/header.php`
  ```html
  <script src="https://cdn.tailwindcss.com?plugins=typography,line-clamp"></script>
  ```
  هذا يتيح لك استخدام:
  - تنسيق النصوص عبر `prose`
  - قص السطور عبر `line-clamp-2`, `line-clamp-3`, ...

- لتعديل الألوان والفراغات والظلال، استخدم Utilities مباشرة في القوالب
  مثل: `bg-white dark:bg-gray-800`, `text-gray-600 dark:text-gray-300`,
  `shadow hover:shadow-lg`, `border dark:border-gray-700`.

- إذا أردت تخصيص لوحة الألوان على مستوى المشروع، يمكنك التحول لإعداد محلي لـ Tailwind (`tailwind.config.js`) بدل CDN.

### التصنيفات
يمكنك تعديل التصنيفات من خلال تحديث جدول `categories` في قاعدة البيانات.

### اللغة
الموقع يدعم اللغة العربية بالكامل مع اتجاه RTL.

## 🔧 التطوير

### إضافة ميزات جديدة
1. أنشئ ملف PHP جديد في مجلد `public/`
2. أضف النماذج المطلوبة في مجلد `app/`
3. حدث قاعدة البيانات إذا لزم الأمر
4. أضف الروابط في القوائم

### قاعدة البيانات
```sql
-- إضافة تصنيف جديد
INSERT INTO categories (name, slug) VALUES ('تصنيف جديد', 'new-category');

-- إضافة حقل جديد للجدول
ALTER TABLE questions ADD COLUMN new_field VARCHAR(255);
```

## 📱 التصميم المتجاوب

الموقع مصمم ليعمل بشكل مثالي على:
- 📱 الهواتف الذكية
- 📱 الأجهزة اللوحية
- 💻 أجهزة الكمبيوتر
- 🖥️ الشاشات الكبيرة

## 🌙 الوضع الداكن

يدعم الموقع الوضع الداكن تلقائياً مع حفظ التفضيل في المتصفح. يتم التبديل عبر إضافة/إزالة كلاس `dark` إلى عنصر `<html>`، ويجري ذلك تلقائياً وفق تفضيل النظام أو تفضيل المستخدم المخزن في `localStorage`. راجع `public/partials/header.php`.

## 🔒 الأمان

- حماية CSRF
- تنظيف المدخلات
- تشفير كلمات المرور
- التحقق من الملفات المرفقة

## 📊 الإحصائيات

- عدد الأسئلة
- عدد الإجابات
- عدد المستخدمين
- السمعة الإجمالية

## 🤝 المساهمة

نرحب بمساهماتكم! يمكنكم:
- الإبلاغ عن الأخطاء
- اقتراح ميزات جديدة
- إرسال طلبات السحب
- تحسين التوثيق

## 📄 الترخيص

هذا المشروع مرخص تحت رخصة MIT.

## 👨‍💻 المطور

**Hakim Bouzourdaz**
- البريد الإلكتروني: hakim@example.com
- GitHub: [@hakimbouzourdaz](https://github.com/hakimbouzourdaz)

## 🙏 الشكر

شكر خاص لجميع المساهمين والمستخدمين الذين ساعدوا في تطوير هذه المنصة.

---

**سقسي** - منصة مجانية للمساعدة وحل المشاكل 🚀

