# 🌐 GhadaFlow | موقعي الشخصي (Portfolio)

موقع شخصي تعريفي لعرض خلفيتي التعليمية وخبراتي ومشاريعي وشهاداتي ومهاراتي، مبني بإطار **Laravel 12**، ويدعم **العربية والإنجليزية** مع الوضعين الفاتح والداكن.

🔗 **الموقع المباشر:** https://dry-forest-003c.ghadacareer65.workers.dev/

---

## ✨ المميزات

- 🌍 واجهة ثنائية اللغة (عربي / English) مع دعم الاتجاه RTL / LTR.
- 🌙 وضع فاتح وداكن مع زر تبديل، ويتذكر اختيار الزائر.
- 📱 تصميم متجاوب يناسب الجوال والتابلت واللابتوب.
- 🗂️ صفحات حقيقية: الرئيسية، تفاصيل المشروع، الشهادات، التواصل.
- 🎬 عرض المشاريع مع فيديوهات توضيحية.
- 🎖️ صفحة شهادات مقسّمة حسب الجهة المانحة.
- 📬 نموذج تواصل بتحقق من البيانات في الخادم، ويرسل الرسالة بالبريد عبر Laravel Mail.

## 🛠️ التقنيات المستخدمة

- PHP 8.2+ و Laravel 12
- Blade Templates
- HTML, CSS, JavaScript
- Laravel Mail (SMTP)
- Docker

## 📁 هيكل المشروع

```
app/Http/Controllers/   متحكمات الصفحات والمشاريع والشهادات والتواصل
app/Http/Requests/      التحقق من بيانات نموذج التواصل
app/Mail/               قالب رسالة نموذج التواصل
resources/views/        صفحات Blade (الرئيسية، المشاريع، الشهادات، التواصل)
routes/web.php          مسارات الموقع
public/css/             ملفات التنسيق (الأساسي، المتجاوب، الثيم)
public/js/              data.js (محتوى الموقع) و translations.js (الترجمة) و app.js
public/videos/          فيديوهات المشاريع
```

> 💡 محتوى الموقع (المشاريع، الشهادات، الخبرات، المهارات) بالعربية والإنجليزية موجود في ملف واحد: `public/js/data.js`. للتعديل على أي محتوى، يكفي تعديل هذا الملف.

## ▶️ طريقة التشغيل محليًا

1. انسخي المشروع:
   ```bash
   git clone https://github.com/ghadacareer65-ui/GhadaFlow_Laravel_Portfolio.git
   cd GhadaFlow_Laravel_Portfolio
   ```
2. ثبّتي المكتبات وجهّزي الإعدادات:
   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   ```
3. شغّلي الموقع:
   ```bash
   php artisan serve
   ```
4. افتحي `http://127.0.0.1:8000`

## 📬 إعداد نموذج التواصل

لإرسال الرسائل فعليًا، عبّي إعدادات البريد في ملف `.env`:

```
MAIL_HOST=smtp-mail.outlook.com
MAIL_PORT=587
MAIL_ENCRYPTION=tls
MAIL_USERNAME=بريدك
MAIL_PASSWORD=كلمة مرور التطبيق (App Password)
MAIL_CONTACT_TO=البريد اللي يستقبل الرسائل
```

> ⚠️ استخدمي **App Password** وليس كلمة مرور حسابك الحقيقية، ولا ترفعين ملف `.env` على GitHub أبدًا.

## 🐳 التشغيل بـ Docker

المشروع فيه `Dockerfile` جاهز (PHP 8.3 + Apache) يشتغل على المنفذ `10000`.

## 👩‍💻 المطورة

**غدير الطويجري** | Web Developer
- GitHub: [ghadacareer65-ui](https://github.com/ghadacareer65-ui)
- LinkedIn: [ghada-saleh-altuwijri](https://www.linkedin.com/in/ghada-saleh-altuwijri-9971a83a8/)
