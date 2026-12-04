# 🎓 Tech Club - University Student Club Website

مشروع متكامل لموقع نادي التكنولوجيا والبرمجة (Tech Club) في كلية الحلة الجامعة. تم بناء الموقع باستخدام تقنيات الويب الأساسية (HTML, CSS, JavaScript) ليقدم تجربة مستخدم عصرية وتفاعلية.

## ✨ مميزات المشروع (Features)

- **تصميم عصري (Premium UI):** واجهة مستخدم جذابة تعتمد على تأثير الزجاج (Glassmorphism)، التدرجات اللونية، والظلال الناعمة.
- **متجاوب بالكامل (Fully Responsive):** يعمل بشكل مثالي على الهواتف الذكية، الأجهزة اللوحية، وشاشات الكمبيوتر.
- **تفاعلية عالية (Interactive Features):**
  - شريط تقدم للتمرير وزر للعودة للأعلى.
  - رسائل تنبيه (Toasts) أنيقة.
  - تأثيرات ظهور العناصر أثناء التمرير (Scroll Reveal).
  - قائمة تنقل خاصة للهواتف (Mobile Menu).
- **الجدول الأسبوعي (Dynamic Schedule):** إمكانية البحث، الفلترة حسب اليوم، وتمييز نشاطات اليوم الحالي تلقائياً.
- **معرض صور (Interactive Gallery):** معرض صور بتأثير Lightbox مع إمكانية التنقل بالأسهم ولوحة المفاتيح.
- **نموذج تسجيل ذكي (Smart Registration Form):** 
  - تحقق فوري (Real-time Validation) من المدخلات.
  - مؤشر لقوة كلمة المرور.
  - حساب العمر تلقائياً من تاريخ الميلاد.
  - معاينة الصورة الشخصية قبل رفعها.

## 🛠️ التقنيات المستخدمة (Tech Stack)

- **HTML5:** لبناء هيكل الصفحات (5 صفحات مترابطة).
- **CSS3:** للتنسيق، التصميم المتجاوب، والحركات (Animations & Transitions) باستخدام CSS Variables و Flexbox/Grid.
- **JavaScript (Vanilla):** لإضافة التفاعلية، معالجة الأحداث (Events)، التحقق من النماذج (DOM Manipulation)، وإدارة الجداول والمعرض.
- **Google Fonts & FontAwesome:** (إن وجدت) لتحسين الخطوط والأيقونات.

## 📂 هيكل المشروع (Project Structure)

```text
Tech-Club/
├── index.html          # الصفحة الرئيسية
├── about.html          # من نحن
├── schedule.html       # الجدول الأسبوعي
├── gallery.html        # معرض الصور
├── register.html       # نموذج التسجيل
├── css/
│   ├── style.css         # التصميم الأساسي
│   ├── interactive.css   # تنسيقات عناصر JavaScript
│   └── theme.css         # التصميم الفخم (Premium Theme)
├── js/
│   ├── main.js           # الأكواد المشتركة (Toasts, Scroll)
│   ├── navigation.js     # قائمة التنقل
│   ├── home.js           # تفاعلية الصفحة الرئيسية
│   ├── about.js          # تفاعلية صفحة About
│   ├── schedule.js       # تفاعلية الجدول
│   ├── gallery.js        # تفاعلية المعرض (Lightbox)
│   └── register.js       # التحقق من نموذج التسجيل
└── images/             # الصور والأيقونات
