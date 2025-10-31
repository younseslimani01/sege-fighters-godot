# SEGE FIGHTERS - Godot 4.2 MVP (Mobile)

هذا مستودع يحتوي على نسخة MVP لمشروع لعبة SEGE FIGHTERS مبنية على Godot 4.2. المشروع مخصص للهاتف (landscape). هذه النسخة هي مصدر أولي للاختبار والتطوير.

محتويات الحزمة:
- project.godot (إعداد المشروع)
- src/scenes/Main.tscn (الشاشة الرئيسية)
- src/scenes/CharacterSelect.tscn (اختيار الشخصية)
- src/scenes/Game.tscn (مشهد اللعبة البسيط)
- src/scripts/main_menu.gd (منطق الشاشة الرئيسية)
- src/scripts/player.gd (تحكم الشخصية الأساسية)
- .gitignore

كيفية التشغيل:
1. افتح Godot 4.2.
2. استورد المجلد كمشروع جديد (افتح المشروع في مجلد المستودع).
3. شغّل المشهد الرئيسي (res://src/scenes/Main.tscn).

ملاحظات:
- الأصول الفنية (صور، أصوات) مضمنة كـ placeholders نصية. استبدلها بأصول حقيقية لاحقاً.
- Input Map مقترح مذكور أدناه؛ أنشئ الإدخالات في Project Settings -> Input Map.