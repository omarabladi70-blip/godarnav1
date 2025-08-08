# 🏠 GoDarna - دارنا في جيبك

> **منصة تأجير العقارات المغربية الأولى مع الدفع عند التسليم نقداً**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org)

---

## 📖 نظرة عامة

**GoDarna** هي منصة رقمية مغربية 100% مصممة لربط مالكي العقارات بالمستأجرين، مع التركيز على:

- 💰 **الدفع عند التسليم نقداً** كطريقة أساسية
- 🔒 **أمان مضمون** مع تحقق من الهوية والعقارات
- 🌍 **دعم اللغتين** العربية والفرنسية
- 📱 **تجربة مستخدم سلسة** على الأجهزة المحمولة

---

## ✨ الميزات الرئيسية

### 🎯 للمستأجرين
- 🔍 **بحث ذكي** في آلاف العقارات
- 💳 **دفع آمن عند التسليم** - لا حاجة لبطاقة ائتمان
- 🗺️ **خرائط تفاعلية** لمواقع العقارات
- ⭐ **تقييمات موثوقة** من مستأجرين سابقين
- 📞 **دعم عملاء 24/7** بالعربية والفرنسية

### 🏡 لمالكي العقارات
- 📊 **لوحة تحكم متقدمة** لإدارة العقارات
- 📈 **تقارير مالية مفصلة** ومؤشرات الأداء
- 🔔 **إشعارات فورية** للحجوزات الجديدة
- 💰 **إدارة مرنة للأسعار** حسب الموسم
- 📱 **تطبيق سهل الاستخدام** لإدارة الحجوزات

### 👨‍💼 للمديرين
- 🎛️ **لوحة تحكم شاملة** لمراقبة المنصة
- 👥 **إدارة المستخدمين** والتحقق من الهوية
- 📊 **تحليلات متقدمة** لأداء المنصة
- 🛡️ **أدوات الأمان** ومراقبة النشاط

---

## 🏗️ البنية التقنية

### 📱 التطبيق المحمول
- **Framework**: Flutter 3.16+
- **اللغة**: Dart
- **المنصات**: iOS & Android

### 🗄️ قاعدة البيانات
- **قاعدة البيانات**: PostgreSQL مع Supabase
- **المصادقة**: Supabase Auth مع OTP
- **التخزين**: Supabase Storage للصور
- **الموقع الجغرافي**: PostGIS

### 🔐 الأمان
- **تشفير**: HTTPS و AES-256
- **حماية البيانات**: Row Level Security (RLS)
- **المصادقة**: OTP بدون كلمة مرور
- **مراقبة**: تسجيل الأحداث الأمنية

---

## 📁 هيكل المشروع

```
GoDarna/
├── 📊 database/
│   └── schema.sql              # نموذج قاعدة البيانات الكامل
├── 📱 flutter_app/
│   ├── lib/
│   │   ├── screens/
│   │   │   └── auth/
│   │   │       └── login_screen.dart  # واجهة تسجيل الدخول OTP
│   │   └── ...
│   └── pubspec.yaml           # التبعيات والإعدادات
├── 📚 docs/
│   ├── user_experience.md     # تجربة المستخدم لكل دور
│   ├── cash_on_delivery_plan.md  # خطة الدفع عند التسليم
│   ├── marketing_content.md   # المحتوى التسويقي
│   └── security_guidelines.md # دليل الأمان والحماية
└── README.md                  # هذا الملف
```

---

## 🚀 البدء السريع

### 1️⃣ متطلبات النظام
- Flutter SDK 3.16+
- Dart 3.2+
- PostgreSQL 14+
- حساب Supabase

### 2️⃣ إعداد قاعدة البيانات
```sql
-- تشغيل سكريبت إنشاء قاعدة البيانات
psql -U postgres -d godarna -f database/schema.sql
```

### 3️⃣ إعداد التطبيق
```bash
# استنساخ المشروع
git clone https://github.com/your-username/godarna.git
cd godarna/flutter_app

# تثبيت التبعيات
flutter pub get

# إعداد متغيرات البيئة
cp .env.example .env
# قم بتعديل ملف .env بمعلوماتك

# تشغيل التطبيق
flutter run
```

### 4️⃣ إعداد Supabase
1. إنشاء مشروع جديد في [Supabase](https://supabase.com)
2. تشغيل سكريبت قاعدة البيانات
3. إعداد مصادقة البريد الإلكتروني
4. تكوين تخزين الصور

---

## 🎨 لقطات الشاشة

### 📱 تسجيل الدخول
![Login Screen](assets/screenshots/login_screen.png)

### 🏠 الشاشة الرئيسية
![Home Screen](assets/screenshots/home_screen.png)

### 🔍 البحث والفلترة
![Search Screen](assets/screenshots/search_screen.png)

### 💰 الدفع عند التسليم
![Payment Screen](assets/screenshots/payment_screen.png)

---

## 🤝 المساهمة

نرحب بمساهماتكم! يرجى قراءة [دليل المساهمة](CONTRIBUTING.md) قبل البدء.

### 📋 خطوات المساهمة
1. Fork المشروع
2. إنشاء فرع للميزة الجديدة (`git checkout -b feature/AmazingFeature`)
3. Commit التغييرات (`git commit -m 'Add some AmazingFeature'`)
4. Push للفرع (`git push origin feature/AmazingFeature`)
5. فتح Pull Request

---

## 📄 الرخصة

هذا المشروع مرخص تحت رخصة MIT - راجع ملف [LICENSE](LICENSE) للتفاصيل.

---

## 📞 التواصل

- **الموقع الرسمي**: [godarna.ma](https://godarna.ma)
- **البريد الإلكتروني**: info@godarna.ma
- **الدعم الفني**: support@godarna.ma
- **الأمان**: security@godarna.ma

### 🌐 وسائل التواصل الاجتماعي
- **Facebook**: [@GodarnaApp](https://facebook.com/GodarnaApp)
- **Instagram**: [@godarna_ma](https://instagram.com/godarna_ma)
- **Twitter**: [@GoDarnaApp](https://twitter.com/GoDarnaApp)
- **LinkedIn**: [GoDarna](https://linkedin.com/company/godarna)

---

## 🙏 شكر وتقدير

- **فريق Flutter** لإطار العمل الرائع
- **فريق Supabase** للبنية التحتية الممتازة
- **المجتمع المغربي** للإلهام والدعم
- **جميع المساهمين** في تطوير هذا المشروع

---

## 📊 إحصائيات المشروع

![GitHub stars](https://img.shields.io/github/stars/your-username/godarna?style=social)
![GitHub forks](https://img.shields.io/github/forks/your-username/godarna?style=social)
![GitHub issues](https://img.shields.io/github/issues/your-username/godarna)
![GitHub license](https://img.shields.io/github/license/your-username/godarna)

---

## 🗺️ خارطة الطريق

### 📅 الإصدار 1.0 (الحالي)
- ✅ تسجيل دخول OTP
- ✅ إدارة العقارات الأساسية
- ✅ الدفع عند التسليم نقداً
- ✅ دعم اللغتين العربية والفرنسية

### 📅 الإصدار 1.1 (قريباً)
- 🔄 جولات افتراضية للعقارات
- 🔄 تكامل مع خرائط Google
- 🔄 إشعارات push متقدمة
- 🔄 نظام تقييم محسن

### 📅 الإصدار 2.0 (مستقبلي)
- 🔮 ذكاء اصطناعي للتوصيات
- 🔮 دفع إلكتروني متقدم
- 🔮 تطبيق ويب
- 🔮 API للمطورين

---

<div align="center">

**صُنع بـ ❤️ في المغرب**

[⬆️ العودة للأعلى](#-godarna---دارنا-في-جيبك)

</div>