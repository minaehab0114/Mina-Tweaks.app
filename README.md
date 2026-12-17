<div align="center">

# ◈ Lord Mina Ehab Victor • FUTURE HUD (`NEXUS FULL`)

**أداة متكاملة باللغتين العربية والإنجليزية لتحسين أداء Windows، إدارة الخصوصية، إزالة الإعلانات، إصلاح النظام، واستعادة الإعدادات بواجهة WPF.**

![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![UI](https://img.shields.io/badge/UI-WPF%20HUD-0891B2?style=for-the-badge)

<br />

![Uploading Screenshot 2026-12-17 235013.png…]()

</div>

---

## المميزات

- **واجهة HUD داكنة:** مبنية بـ WPF و XAML مع بحث مباشر، فلترة حسب الفئات، عرض شرح كل خيار في `INTEL // DESCRIPTION`، وسجل تنفيذ واضح في `SYSTEM LOG`.
- **دعم العربية والإنجليزية:** تبديل فوري بين اللغتين في الأزرار، الأقسام، أسماء الإعدادات، والشروحات.
- **تدرج ألوان لمستوى الأمان:**
  - 🟢 **أخضر / Green:** تعديلات آمنة وسريعة.
  - 🟡 **أصفر / Yellow:** تعديلات يُفضّل مراجعتها قبل التنفيذ (مثل الشبكة أو الطاقة أو الماوس).
  - 🔴 **أحمر / Red:** خيارات متقدمة أو ذات أثر أكبر (مثل تعطيل Turbo Boost أو MPO أو بعض أدوات التنظيف).
- **نسخ احتياطي وتراجع:** يحفظ نسخة احتياطية بصيغة JSON داخل `%ProgramData%\MinaTweaks` لاسترجاع التعديلات المدعومة، مع إمكانية إنشاء **System Restore Point**.
- **رفع صلاحيات المسؤول تلقائياً:** يتحقق من تشغيل السكربت بصلاحيات `Administrator` ويطلب الترقية عند الحاجة.

---

## الأقسام المتاحة

1. **المعالج وكارت الشاشة (`CPU & GPU`):** جدولة GPU العتادية (HAGS)، Game Mode، تعطيل Game DVR، خطة High Performance، تثبيت أنوية المعالج (Unpark CPU Cores)، تعطيل Turbo Boost، وتعطيل Multiplane Overlay (MPO).
2. **الألعاب والشبكة (`Gaming & Network`):** إلغاء تسارع الماوس (1:1)، تقليل تأخير حزم الشبكة (`TcpNoDelay`)، ضبط IPv6/IPv4، تعطيل Teredo، ومسح كاش DNS.
3. **الخصوصية (`Privacy`):** إيقاف Advertising ID، تقليل Telemetry والخدمات المرتبطة بها، تعطيل Activity History، تحديد الموقع، بيانات الكتابة، برامج Companion، وWPBT.
4. **الإعلانات والإزعاج (`Ads & Clutter`):** إزالة نتائج الويب من بحث Start، حجب البرامج المقترحة وإعلانات شاشة القفل، تعطيل اقتراحات Store، ConsumerFeatures، وشاشات ما بعد التحديث.
5. **الشكل والأداء (`UI & Performance`):** تعطيل Widgets وتقليل الحركات والشفافية، إظهار امتدادات الملفات وزر End Task، إظهار الملفات المخفية/تعطيل تطبيقات الخلفية، قائمة كليك يمين الكلاسيكية (Windows 11)، تخطيط Start، تعطيل اكتشاف نوع المجلدات التلقائي، إخفاء Home و Gallery من Explorer، تعطيل إشعارات/تقويم شريط المهام، ضبط المؤثرات البصرية لأفضل أداء، وتعطيل ميزات Windows AI/Copilot.
6. **الخدمات والمساحة (`Services & Storage`):** تعطيل خدمات نادرة ومشاركة التحديثات P2P، إدارة خدمات الطباعة/الفهرسة/Xbox، تعطيل Hibernation، تعطيل Storage Sense، وتجميع `svchost`.
7. **الإصلاحات واللوحات (`Fixes & Panels`):** إنشاء نقطة استعادة، فحص النظام (`sfc /scannow`)، إعادة ضبط الشبكة (Winsock/IP/DNS)، إصلاح خدمات Windows Update، إصلاح `WinGet`، وفتح لوحات Control Panel / Power Options / System Properties.
8. **التنظيف العميق (`Deep Cleanup`):** حذف الملفات المؤقتة وكاش التحديثات، تشغيل Disk Cleanup للقرص `C:`، وتفريغ سلة المهملات نهائياً.
9. **إزالة البرامج (`Remove Apps`):** إزالة تطبيقات مثبتة مسبقاً للمستخدم الحالي (News، Weather، Get Help، Tips، Solitaire، Office Hub، Feedback Hub، Movies & TV، People، Maps، Clipchamp، Copilot) مع إمكانية استعادتها من Microsoft Store.

---

## طريقة التشغيل

1. نزّل ملف **`MINA.ps1`** على جهازك.
2. شغّله عبر **PowerShell 5.1** بصلاحيات المسؤول (`Run as Administrator` أو `Run with PowerShell`).
3. حدّد الخيارات المطلوبة أو اضغط **Select Safe**، ثم اضغط **نفّذ المحدد | Apply Selected**.
4. أعد تشغيل الجهاز (`Restart`) بعد التطبيق لضمان اكتمال التغييرات.

> **ملاحظة:** يُفضّل إبقاء خيار **نقطة استعادة | Restore Point** مفعّلاً قبل تطبيق التعديلات.
