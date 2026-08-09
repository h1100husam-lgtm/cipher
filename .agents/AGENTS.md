# مشروع معرض السيارات - قواعد آلية التطوير (Workflow Rules)

## 📌 قانون الـ Pull Request الإجباري (PR Always Workflow)

1. **الفرع الرئيسي `main` حمايته إجبارية:**
   * يُمنع التعديل المباشر أو الرفع المباشر (Direct Push) على الفرع `main`.

2. **إنشاء فرع جديد لكل ميزة (`feature/*`):**
   * عند كل طلب تعديل أو تحسين، يتم إنشاء فرع جديد بجهة العميل (Git Branch) يصف الميزة، مثل: `feature/xyz`.

3. **الرفع التلقائي وفتح الـ Pull Request:**
   * يتم عمل Commit و Push للفرع تلقائياً إلى GitHub.
   * يتم تشغيل أمر فتح صفحة الـ Pull Request المباشرة في متصفح المستخدم تلقائياً للمعاينة والتدقيق:
     `https://github.com/h1100husam-lgtm/cipher/pull/new/<branch-name>`

4. **دمج الكود (Merge Approval):**
   * ينتظر النظام موافقة المستخدم الضغط على زر **Merge Pull Request** على GitHub بعد معاينة التغييرات.
