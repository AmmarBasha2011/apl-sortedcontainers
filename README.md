# مكتبة sortedcontainers للغة APL

كلمات عربية للغة APL تلف sortedcontainers, sortedcontainers.sorteddict, sortedcontainers.sortedlist, sortedcontainers.sortedset.

## التثبيت

```
عمار مكتبة تحميل sortedcontainers
```

أو من داخل مشروعك:

```apl
استورد sortedcontainers
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها sortedcontainers، sortedcontainers.sorteddict، sortedcontainers.sortedlist، sortedcontainers.sortedset، فلازم تكون متسطبة:

```
pip install sortedcontainers sortedcontainers.sorteddict sortedcontainers.sortedlist sortedcontainers.sortedset
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مرتبات_قائمة_مرتبة_ريكورسيف_ريبر` | `sortedcontainers.sortedlist.recursive_repr` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة` | `sortedcontainers.sortedlist.SortedList` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_أدرج` | `sortedcontainers.sortedlist.SortedList.insert` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_أضف` | `sortedcontainers.sortedlist.SortedList.add` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_ألحق` | `sortedcontainers.sortedlist.SortedList.append` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_احذف` | `sortedcontainers.sortedlist.SortedList.remove` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_اسحب` | `sortedcontainers.sortedlist.SortedList.pop` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_اعكس` | `sortedcontainers.sortedlist.SortedList.reverse` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_امسح` | `sortedcontainers.sortedlist.SortedList.clear` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_انسخ` | `sortedcontainers.sortedlist.SortedList.copy` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_تجاهل` | `sortedcontainers.sortedlist.SortedList.discard` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_تنصيف` | `sortedcontainers.sortedlist.SortedList.bisect` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_تنصيف_يسار` | `sortedcontainers.sortedlist.SortedList.bisect_left` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_تنصيف_يمين` | `sortedcontainers.sortedlist.SortedList.bisect_right` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_حدّث` | `sortedcontainers.sortedlist.SortedList.update` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_شريحة_تكرار` | `sortedcontainers.sortedlist.SortedList.islice` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_عدد` | `sortedcontainers.sortedlist.SortedList.count` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_فهرس` | `sortedcontainers.sortedlist.SortedList.index` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_مدى_فهرسي` | `sortedcontainers.sortedlist.SortedList.irange` | دالة |
| `مرتبات_قائمة_مرتبة_قائمة_مرتبة_مدّد` | `sortedcontainers.sortedlist.SortedList.extend` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة` | `sortedcontainers.sortedlist.SortedKeyList` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_أضف` | `sortedcontainers.sortedlist.SortedKeyList.add` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_احذف` | `sortedcontainers.sortedlist.SortedKeyList.remove` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_امسح` | `sortedcontainers.sortedlist.SortedKeyList.clear` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_انسخ` | `sortedcontainers.sortedlist.SortedKeyList.copy` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تجاهل` | `sortedcontainers.sortedlist.SortedKeyList.discard` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تنصيف` | `sortedcontainers.sortedlist.SortedKeyList.bisect` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تنصيف_مفتاح` | `sortedcontainers.sortedlist.SortedKeyList.bisect_key` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تنصيف_مفتاح_يسار` | `sortedcontainers.sortedlist.SortedKeyList.bisect_key_left` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تنصيف_مفتاح_يمين` | `sortedcontainers.sortedlist.SortedKeyList.bisect_key_right` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تنصيف_يسار` | `sortedcontainers.sortedlist.SortedKeyList.bisect_left` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_تنصيف_يمين` | `sortedcontainers.sortedlist.SortedKeyList.bisect_right` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_حدّث` | `sortedcontainers.sortedlist.SortedKeyList.update` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_عدد` | `sortedcontainers.sortedlist.SortedKeyList.count` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_فهرس` | `sortedcontainers.sortedlist.SortedKeyList.index` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_مدى_فهرسي` | `sortedcontainers.sortedlist.SortedKeyList.irange` | دالة |
| `مرتبات_قائمة_مرتبة_مرتب_مفتاح_قائمة_مدى_فهرسي_مفتاح` | `sortedcontainers.sortedlist.SortedKeyList.irange_key` | دالة |
| `مرتبات_قائمة_مرتبة_يدينتيتي` | `sortedcontainers.sortedlist.identity` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب` | `sortedcontainers.sorteddict.SortedDict` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_اسحب` | `sortedcontainers.sorteddict.SortedDict.pop` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_اسحب_عنصراً` | `sortedcontainers.sorteddict.SortedDict.popitem` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_امسح` | `sortedcontainers.sorteddict.SortedDict.clear` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_انسخ` | `sortedcontainers.sorteddict.SortedDict.copy` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_بيكيتيم` | `sortedcontainers.sorteddict.SortedDict.peekitem` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_حدّث` | `sortedcontainers.sorteddict.SortedDict.update` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_ضبط_افتراضي` | `sortedcontainers.sorteddict.SortedDict.setdefault` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_عناصر` | `sortedcontainers.sorteddict.SortedDict.items` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_فرومكيس` | `sortedcontainers.sorteddict.SortedDict.fromkeys` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_قيم` | `sortedcontainers.sorteddict.SortedDict.values` | دالة |
| `مرتبات_قاموس_مرتب_قاموس_مرتب_مفاتيح` | `sortedcontainers.sorteddict.SortedDict.keys` | دالة |
| `مرتبات_قاموس_مرتب_مرتب_عناصر_عرض` | `sortedcontainers.sorteddict.SortedItemsView` | دالة |
| `مرتبات_قاموس_مرتب_مرتب_قيم_عرض` | `sortedcontainers.sorteddict.SortedValuesView` | دالة |
| `مرتبات_قاموس_مرتب_مرتب_مفاتيح_عرض` | `sortedcontainers.sorteddict.SortedKeysView` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة` | `sortedcontainers.sortedset.SortedSet` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_أضف` | `sortedcontainers.sortedset.SortedSet.add` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_اتحاد` | `sortedcontainers.sortedset.SortedSet.union` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_احذف` | `sortedcontainers.sortedset.SortedSet.remove` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_اسحب` | `sortedcontainers.sortedset.SortedSet.pop` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_امسح` | `sortedcontainers.sortedset.SortedSet.clear` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_انسخ` | `sortedcontainers.sortedset.SortedSet.copy` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_تجاهل` | `sortedcontainers.sortedset.SortedSet.discard` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_تقاطع` | `sortedcontainers.sortedset.SortedSet.intersection` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_تقاطع_حدّث` | `sortedcontainers.sortedset.SortedSet.intersection_update` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_حدّث` | `sortedcontainers.sortedset.SortedSet.update` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_عدد` | `sortedcontainers.sortedset.SortedSet.count` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_فرق` | `sortedcontainers.sortedset.SortedSet.difference` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_فرق_حدّث` | `sortedcontainers.sortedset.SortedSet.difference_update` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_متماثل_فرق` | `sortedcontainers.sortedset.SortedSet.symmetric_difference` | دالة |
| `مرتبات_مجموعة_مرتبة_مجموعة_مرتبة_متماثل_فرق_حدّث` | `sortedcontainers.sortedset.SortedSet.symmetric_difference_update` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `sortedcontainers_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي sortedcontainers، sortedcontainers.sorteddict، sortedcontainers.sortedlist، sortedcontainers.sortedset، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
