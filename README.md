# NOVA TV

منصة بث تلفزيوني متكاملة تتكون من:
1. NOVA TV: تطبيق Android للمشاهدين (Kotlin + Compose + Media3)
2. NOVA ADMIN: تطبيق Android للإدارة
3. NOVA WEB ADMIN: لوحة إدارة ويب (Next.js + TypeScript)
4. NOVA BACKEND: خادم NestJS + PostgreSQL + Redis
5. NOVA IPTV DISCOVERY: محرك اكتشاف وفحص مصادر IPTV العامة والمرخصة

## هيكل المشروع
```
nova-tv/
├── backend/          خادم NestJS (المرحلة 2)
├── database/         مخطط PostgreSQL
│   └── schema.sql
├── android/
│   ├── nova-tv/      تطبيق المشاهدة (المرحلة 3)
│   └── nova-admin/   تطبيق الإدارة (المرحلة 4)
├── web-admin/        لوحة الويب (المرحلة 5)
├── iptv-discovery/   محرك IPTV Discovery (المرحلة 7)
├── docs/             توثيق API
├── docker/           إعدادات Docker (المرحلة 9)
├── PROJECT_STATUS.md
└── README.md
```

## قاعدة البيانات
الملف `database/schema.sql` ينشئ كل الجداول والعلاقات والفهارس والقيود، ويدخل البيانات الأولية (الرتب، الصلاحيات، الباقات الأربع، التصنيفات، الإعدادات).

### التشغيل
```bash
createdb novatv
psql -d novatv -v ON_ERROR_STOP=1 -f database/schema.sql
```

تم التحقق من تطبيق الملف على PostgreSQL 16 بنجاح (34 جدولاً).

## ملاحظات مهمة
- أسعار الباقات مضبوطة على 0 افتراضياً، ويحددها المالك من لوحة الإدارة.
- المحتوى يجب أن يكون من مصادر مرخصة فقط.
- المصادر المكتشفة من IPTV لا تُنشر إلا بعد مراجعة الإدارة لحقوق المحتوى (قيد على مستوى قاعدة البيانات).
- لا يتم افتراض أي بوابة دفع محددة؛ التحقق من الدفع يتم من الخادم.
