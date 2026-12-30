# Новый чертёж: шаблон, слои, листы

Для чертежа с нуля. Правите чужой — пользуйтесь его устройством: [dwg-intake.md](dwg-intake.md). Есть шаблон организации — берите его, а не этот.

## Начать

`document_new(template="<полный путь к template.dwt рядом с этим файлом>")`, затем сразу `document_save(path=…)`.

В шаблоне: миллиметры, модель 1:1, печать в PDF чёрным со своей толщиной линий. Набор слоёв — наше предложение для строительных чертежей, а не требование стандарта. Для чертежа машиностроения по ЕСКД шаблон не подходит: другой штамп.

## Слои

| Слой | Толщина, мм | Что на нём |
|---|---|---|
| Контур | 0,50 | Главное для раздела: сечение стен в АР, воздуховоды в ОВ, группы в ЭО |
| Контур тонкий | 0,25 | Видимое за сечением |
| Фон | 0,25 | Стены и конструкции под инженерным разделом |
| Арматура | 0,80 | Стержни |
| Оси | 0,25, осевая | Оси и их кружки |
| Невидимое | 0,25, штриховая | Скрытые линии |
| Над сечением | 0,25, две точки | То, что выше секущей плоскости |
| Штриховка | 0,25 | Материал в сечении |
| Знаки | 0,25 | Двери, окна, приборы, условные обозначения |
| Оборудование | 0,25 | Оборудование и мебель по габаритам |
| Размеры, Марки, Текст, Таблицы | 0,25 | Обозначения |
| Штамп | 0,50 | Рамка и основная надпись |
| Подложка | 0,25 | Внешние ссылки |
| Видовые экраны, Построение | — | Не печатаются |

Цвет, тип и толщина у объектов — по слою. Не хватает слоя (вторая система, демонтаж) — создайте и опишите в отчёте; лишние не заводите.

## Масштаб обозначений

Геометрия — в натуральных миллиметрах. Размеры, знаки и текст задаются на бумаге и умножаются на знаменатель масштаба **М** (для 1:100 — 100).

| Что | Как |
|---|---|
| Размер | стиль `СПДС 1-100` (есть 1-20, 1-50, 1-100, 1-200, 1-500); на листе — `СПДС` |
| Радиус, диаметр, угол | стиль с хвостом: `СПДС 1-100$4`, `$3`, `$2` — в них стрелки вместо засечек |
| Выноска | стиль мультивыноски с тем же именем, текст 2,5·М — пример в [recipes.md](recipes.md) |
| Знак | блок с масштабом вставки М |
| Текст | стиль `СПДС`, высота 2,5·М; названия видов — 5·М |
| Таблица | стиль `СПДС`, на листе |

Виды в разных масштабах обозначают каждый своим стилем и располагают в модели отдельно, чтобы размеры одного не попали в другой.

**Блоки-знаки:** `Ось`, `Номер помещения`, `Тип двери`, `Отметка на плане`, `Отметка уровня`, `Отметка уровня влево`. Двери, окна, приборы и электрознаки стройте по стандарту раздела; повторяющееся делайте блоком.

## Оси и стена с проёмом

Стена — замкнутые контуры **по обе стороны проёма**, а не сплошная полоса с заплаткой.

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import Hatch, HatchLoopTypes, HatchPatternType, Line, ObjectIdCollection, Polyline
from Autodesk.AutoCAD.Geometry import Point2d
M = 100
def box(x1, y1, x2, y2):
    p = Polyline(4)
    for i, (x, y) in enumerate(((x1, y1), (x2, y1), (x2, y2), (x1, y2))):
        p.AddVertexAt(i, Point2d(x, y), 0, 0, 0)
    p.Closed = True
    return ah.add(p, layer="Контур")

for x in (0, 6000):
    ah.add(Line(Point3d(x, -2000, 0), Point3d(x, 1000, 0)), layer="Оси")
wall = [box(-200, -190, 2000, 190), box(2910, -190, 6200, 190)]      # проём 910 от 2000 до 2910
for part in wall:
    h = Hatch()
    ah.add(h, layer="Штриховка")
    h.SetHatchPattern(HatchPatternType.PreDefined, "ANSI31")
    h.PatternScale = M * 0.7                                         # шаг на бумаге около 2 мм
    h.SetHatchPattern(HatchPatternType.PreDefined, "ANSI31")         # второй раз: масштаб применяется здесь
    h.Associative = True
    h.AppendLoop(HatchLoopTypes.Default, ObjectIdCollection([part.ObjectId]))
    h.EvaluateHatch(True)
result = [str(p.Handle) for p in wall]
```

## Дверь блоком

Точка вставки — петля, ширина — в имени. Другая сторона открывания — поворот и отрицательный масштаб по одной оси; после него проверьте кадром.

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import Arc, BlockTableRecord, Line
from Autodesk.AutoCAD.Geometry import Scale3d
width = 910
name = f"Дверь {width}"
blocks = tr.GetObject(db.BlockTableId, OpenMode.ForRead)
if not blocks.Has(name):
    b = BlockTableRecord()
    b.Name = name
    b.Units = db.Insunits
    blocks.UpgradeOpen()
    blocks.Add(b)
    tr.AddNewlyCreatedDBObject(b, True)
    ah.add(Line(Point3d(0, 0, 0), Point3d(0, width, 0)), b, "0")                        # полотно
    ah.add(Arc(Point3d(0, 0, 0), width, 0, 3.141592653589793 / 2), b, "0")              # дуга от откоса до полотна
door = ah.insert(name, Point3d(2000, 190, 0), layer="Знаки")
door.ScaleFactors = Scale3d(1, 1, 1)
result = [name, round(door.GeometricExtents.MaxPoint.X)]
```

## Знаки и размеры

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import AttributeDefinition, AttributeReference, RotatedDimension
from Autodesk.AutoCAD.Geometry import Scale3d
M = 100
def sign(name, x, y, value, layer):
    ins = ah.insert(name, Point3d(x, y, 0), layer=layer)
    ins.ScaleFactors = Scale3d(M)                                    # до атрибутов: они берут место из вставки
    for oid in tr.GetObject(ins.BlockTableRecord, OpenMode.ForRead):
        d = tr.GetObject(oid, OpenMode.ForRead)
        if isinstance(d, AttributeDefinition):
            a = AttributeReference()
            a.SetAttributeFromBlock(d, ins.BlockTransform)
            a.TextString = value
            a.AdjustAlignment(db)
            ins.AttributeCollection.AppendAttribute(a)
            tr.AddNewlyCreatedDBObject(a, True)
    return ins

sign("Ось", 0, -2400, "1", "Оси")
sign("Ось", 6000, -2400, "2", "Оси")
sign("Отметка на плане", 4500, 1200, "0,000", "Размеры")
style = tr.GetObject(db.DimStyleTableId, OpenMode.ForRead).get_Item(f"СПДС 1-{M}")
dims = []
for x1, x2, y in ((0, 2000, -1000), (2000, 2910, -1000), (2910, 6000, -1000), (0, 6000, -1800)):
    d = RotatedDimension(0, Point3d(x1, -190, 0), Point3d(x2, -190, 0), Point3d(x1, y, 0), "", style)
    dims.append(ah.add(d, layer="Размеры").Measurement)
assert abs(sum(dims[:3]) - dims[3]) < 0.1, "цепочка не замкнута"
result = dims
```

## Лист

Листы `А3`, `А4`, `А2`, `А1` уже содержат рамку, штамп по форме 3 и один видовой экран 1:100. Он заблокирован: чтобы навести, снимите `Locked`, а после верните.

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import BlockReference, Viewport
from Autodesk.AutoCAD.Geometry import Point2d
M, fields = 50, {"ОБОЗНАЧЕНИЕ": "12-26-АР", "ИЗОБРАЖЕНИЯ_1": "План на отм. 0,000", "СТАДИЯ": "Р", "ЛИСТ": "2"}
views = 0
for oid in ah.layout("А3"):
    e = tr.GetObject(oid, OpenMode.ForRead)
    if isinstance(e, Viewport) and e.Layer == "Видовые экраны":
        e.UpgradeOpen()
        e.Locked = False
        e.ViewCenter = Point2d(3000, -500)                           # что в модели окажется в центре экрана
        e.CustomScale = 1 / M
        e.Locked = True
        views += 1
    elif e.Layer == "Штамп" and isinstance(e, BlockReference) and e.Name == "Штамп форма 3":
        for aid in e.AttributeCollection:
            a = tr.GetObject(aid, OpenMode.ForWrite)
            if a.Tag in fields:
                a.TextString = fields[a.Tag]
                a.AdjustAlignment(db)
result = views
```

- Поля штампа: `ОБОЗНАЧЕНИЕ`, `ОБЪЕКТ_1`, `ОБЪЕКТ_2`, `ЗДАНИЕ_1`, `ЗДАНИЕ_2`, `ИЗОБРАЖЕНИЯ_1`, `ИЗОБРАЖЕНИЯ_2`, `ОРГАНИЗАЦИЯ_1`, `ОРГАНИЗАЦИЯ_2`, `СТАДИЯ`, `ЛИСТ`, `ЛИСТОВ`, `ДОЛЖНОСТЬ_2`…`6`, `ФАМИЛИЯ_РАЗРАБ`, `ФАМИЛИЯ_НКОНТР`, `ФАМИЛИЯ_2`…`6`; изменения — `ИЗМ_1`, `УЧ_1`, `ЛИСТ_ИЗМ_1`, `ДОК_1` (строки 1–4 снизу вверх). Текст в строке не переносится: длинный делите на две.
- Второй вид на листе — новый `Viewport` на слое `Видовые экраны`; `On = True` ставьте после добавления в лист.
- Автоматический первый экран листа не удаляйте: AutoCAD аварийно закроется.
- **Лишние листы удалите** перед сдачей: `ah.command("_.-LAYOUT", "_Delete", "А1")`. Иначе они попадут в выпуск с пустым штампом.
- Ещё один лист того же формата — `ah.command("_.-LAYOUT", "_Copy", "А3", "А3 (2)")`.

## Печать

`export_pdf(sheets=[…])` в порядке ведомости. Проверьте по ответу размер страницы и стиль печати, потом посмотрите сам PDF: толщины, пунктир, кириллицу, края рамки. Отрезок 5000 мм в модели при 1:100 равен 50 мм на странице.

Просмотрите **каждую надпись**: не идёт ли через неё ось, стена, выносная линия. `validate` находит надписи друг на друге, но не линии поверх надписей. Надпись сдвиньте; фон под текстом (`MText.BackgroundFill`) — если сдвинуть некуда.

`standards_check(standard=<путь к template.dwt>)` покажет объекты, у которых цвет или толщина заданы не слоем.

Шаблон собирает `tools/template.py` репозитория коннектора: меняйте его, а не файл DWT.
