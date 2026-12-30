# Приёмы для code_exec

Каждый пример исполняется приёмкой `tests/live/skill.py`. Готовы имена `db`, `tr`, `ah`, `args`, `OpenMode`, `Point3d`, `Vector3d`, `Matrix3d`; остальное импортируйте. Адреса передавайте через `args`, а не вклеивайте в код.

## Прочитать перед правкой

<!-- проверка: query -->
```python
from Autodesk.AutoCAD.DatabaseServices import BlockReference
rows = []
for oid in ah.layout("Лист1"):
    e = tr.GetObject(oid, OpenMode.ForRead)
    if isinstance(e, BlockReference):
        tags = [(tr.GetObject(a, OpenMode.ForRead).Tag, tr.GetObject(a, OpenMode.ForRead).TextString) for a in e.AttributeCollection]
        rows.append([str(e.Handle), e.Name, e.Layer, [round(e.Position.X, 3), round(e.Position.Y, 3)], tags])
result = rows
```

Объект приходит уже своим настоящим типом: `isinstance` работает, приводить тип не нужно.

## Скопировать объект и поправить копию

Самый надёжный способ сделать «как соседний»: копия сохраняет слой, стиль, масштаб, атрибуты и расширенные данные.

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import IdMapping, ObjectIdCollection
src = ah.get(args["строка"])
ids = ObjectIdCollection()
ids.Add(src.ObjectId)
m = IdMapping()
db.DeepCloneObjects(ids, src.OwnerId, m, False)
new = tr.GetObject(m[src.ObjectId].Value, OpenMode.ForWrite)
new.TransformBy(Matrix3d.Displacement(Vector3d(0, 8, 0)))
values = ["Б", "Изменён узел", "17.12.2001"]
for aid, v in zip(new.AttributeCollection, values):
    a = tr.GetObject(aid, OpenMode.ForWrite)
    a.TextString = v
    a.AdjustAlignment(db)
result = str(new.Handle)
```

- У повторяющихся тегов различает только порядок в `AttributeCollection`: сверьте его через `inspect`.
- Несколько связанных объектов копируйте одним вызовом: ссылки между ними перейдут на копии.
- В другое место чертежа — тот же вызов с `ObjectId` нужной записи блока вторым параметром. В другую базу — `source_db.WblockCloneObjects`.

## Вставить блок с атрибутами

`ah.insert` создаёт вставку без атрибутов, их добавляют отдельно.

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import AttributeDefinition, AttributeReference
ins = ah.insert("Марка", Point3d(300, 50, 0), layer="0")
for oid in tr.GetObject(ins.BlockTableRecord, OpenMode.ForRead):
    d = tr.GetObject(oid, OpenMode.ForRead)
    if isinstance(d, AttributeDefinition) and not d.Constant:
        a = AttributeReference()
        a.SetAttributeFromBlock(d, ins.BlockTransform)
        a.TextString = {"НОМЕР": "12"}.get(d.Tag, d.TextString)
        ins.AttributeCollection.AppendAttribute(a)
        tr.AddNewlyCreatedDBObject(a, True)
result = str(ins.Handle)
```

## Текст и атрибуты

<!-- проверка: exec -->
```python
t = ah.get(args["текст"], True)          # TEXT и атрибут
t.TextString = "Опора Оп-2"
m = ah.get(args["мтекст"], True)          # MTEXT: в Contents лежат коды оформления
m.Contents = m.Contents.replace("М16", "М20")
result = [t.TextString, m.Text]
```

- У `MText` меняйте `Contents` заменой нужного куска: запись целиком сотрёт шрифты и переносы. Видимый текст без кодов — `Text`, он только для чтения.
- Перед заменой проверьте `HasFields`: в тексте с полем правят поле, а не показанное значение.

## Размер

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import RotatedDimension
like = ah.get(args["размер"])             # соседний размер — образец
d = RotatedDimension(0.0, Point3d(0, 0, 0), Point3d(100, 0, 0), Point3d(50, -30, 0), "", like.DimensionStyle)
ah.add(d, layer=like.Layer)
d.SetDimstyleData(tr.GetObject(like.DimensionStyle, OpenMode.ForRead))
result = [str(d.Handle), d.Measurement]
```

- Параметры: угол размерной линии в радианах, две точки измерения, точка на размерной линии. Вертикальный размер — угол `math.pi / 2`. По наклонной — `AlignedDimension` без угла.
- Число не вписывайте: пустая строка показывает измеренное. Приставка и окончание — `"2 отв. <>"`, `<>` — место числа.
- Точки ставьте точно на концы и пересечения линий: возьмите их из геометрии, а не с картинки. Иначе `dimension_in_air`.
- У соседнего размера могут быть свои переопределения стиля (масштаб, точность). Точную копию даёт приём «скопировать и поправить»: меняются `XLine1Point`, `XLine2Point`, `DimLinePoint`.

## Подвинуть узел вместе с размерами

<!-- проверка: exec -->
```python
shift = Matrix3d.Displacement(Vector3d(args["dx"], args["dy"], 0))
for h in args["узел"]:
    ah.get(h, True).TransformBy(shift)
d = ah.get(args["размер"], True)          # размер за геометрией сам не идёт
d.XLine2Point = d.XLine2Point.TransformBy(shift)
result = d.Measurement
```

После этого `validate` не должен находить `dimension_left_behind` и `leader_left_behind`.

## Выноска

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import ContentType, MLeader, MText
text = MText()
text.SetDatabaseDefaults(db)
text.Contents = "Болт М16, 4 шт."
text.TextHeight = 3.5
ml = MLeader()
ml.SetDatabaseDefaults(db)
ml.MLeaderStyle = db.MLeaderstyle
ml.ContentType = ContentType.MTextContent
leader = ml.AddLeader()
line = ml.AddLeaderLine(leader)
ml.AddFirstVertex(line, Point3d(100, 60, 0))   # остриё — на объекте
ml.AddLastVertex(line, Point3d(130, 80, 0))    # начало полки
ml.SetDogleg(leader, Vector3d(1, 0, 0))        # полка вправо; влево — (-1, 0, 0)
ml.MText = text                                # последним: тогда текст встаёт к полке, а не в начало координат
ah.add(ml)
result = [round(ml.TextLocation.X), round(ml.TextLocation.Y)]
```

Высота текста — в единицах чертежа: масштаб стиля выноски её не умножает.

На листе со старыми выносками (`LEADER` и отдельный `MTEXT`) делайте такие же: скопируйте обе части одним вызовом.

## Таблица

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import Table, CellAlignment, CellRange
rows = [["Поз.", "Наименование", "Кол."], ["1", "Опора", "4"], ["2", "Балка", "2"]]
t = Table()
t.TableStyle = db.Tablestyle
t.SetSize(len(rows) + 1, 3)
t.Position = Point3d(300, 200, 0)
for c, w in enumerate((15.0, 60.0, 15.0)):
    t.Columns[c].Width = w
t.MergeCells(CellRange.Create(t, 0, 0, 0, 2))
t.Cells[0, 0].TextString = "Спецификация"
for r, row in enumerate(rows, 1):
    t.Rows[r].Height = 8.0
    for c, v in enumerate(row):
        cell = t.Cells[r, c]
        cell.TextString = v
        cell.TextHeight = 3.5
        cell.Alignment = CellAlignment.MiddleCenter
ah.add(t)
t.GenerateLayout()
result = [t.Rows.Count, t.Cells[1, 1].TextString]
```

Высота строки — минимум: длинный текст её растянет. Итоговый размер — `t.Width`, `t.Height` после `GenerateLayout`.

## Поле: значение, связанное с объектом

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import Field
src = ah.get(args["контур"])
code = r'%<\AcObjProp Object(%<\_ObjId ' + str(src.ObjectId.OldIdPtr) + r'>%).Area \f "%lu2%pr1">%'
t = ah.get(args["таблица"], True)
t.Cells[1, 2].TextString = code
db.EvaluateFields()
result = t.Cells[1, 2].TextString
```

- `\f "%lu2%pr1"` — десятичное число с одним знаком. Множитель, например мм² в м²: `%lu2%pr1%ct8[1e-006]`.
- Такое поле пересчитает AutoCAD, когда объект изменится. Вписанное число останется старым.
- Поле на `MTEXT` берёт свойство `Text`. `Contents` и `TextString` выведут в ячейку коды оформления: `\A1;Иван\PПетров`.
- `####` — поле не нашло объект; `validate` назовёт его.

## Штриховка

<!-- проверка: exec -->
```python
from Autodesk.AutoCAD.DatabaseServices import Hatch, HatchLoopTypes, HatchPatternType, ObjectIdCollection
border = ObjectIdCollection()
border.Add(ah.get(args["контур"]).ObjectId)
h = Hatch()
ah.add(h)                                 # сначала в чертёж, потом контур
h.SetHatchPattern(HatchPatternType.PreDefined, "ANSI31")
h.PatternScale = 1.0
h.Associative = True
h.AppendLoop(HatchLoopTypes.Default, border)
h.EvaluateHatch(True)
result = h.NumberOfLoops
```

## Динамический блок

<!-- проверка: код -->
```python
ins = ah.get(args["вставка"], True)
for p in ins.DynamicBlockReferencePropertyCollection:
    if p.PropertyName == "Длина" and not p.ReadOnly:
        p.Value = 1200.0
result = {p.PropertyName: str(p.Value) for p in ins.DynamicBlockReferencePropertyCollection}
```

`ins.Name` у изменённой вставки — служебное `*U12`. Имя блока даёт `DynamicBlockTableRecord`.

## Слой

<!-- проверка: exec -->
```python
ah.layer("Оси", 1)                        # нет — создаст с цветом 1, есть — вернёт как есть
e = ah.get(args["контур"], True)
e.Layer = "Оси"
e.ColorIndex = 256                        # цвет, тип и толщина — по слою
result = [e.Layer, e.Color.IsByLayer]
```

## Удалить

<!-- проверка: exec -->
```python
for h in args["лишнее"]:
    ah.get(h, True).Erase()
result = len(args["лишнее"])
```

Сначала `where_used`: размер или штриховка на удалённой линии останутся без привязки.

## Команда AutoCAD и LISP

<!-- проверка: exec -->
```python
# Ответы по порядку вопросов: '' — Enter, точка — Point3d или [x, y], объекты — как есть
ah.command("_.-OVERKILL", [ah.get(args["низ"]), ah.get(args["право"])], "", "")
ah.command("_.MOVE", ah.get(args["контур"]), "", [0, 0], [0, 5])
result = ah.lisp('(getvar "CLAYER")')     # значение последнего выражения: число, строка, список, ObjectId
```

Команды чужих программ LISP вызывайте скобками: `ah.lisp("(c:burst)")`; выделение для них — `(sssetfirst nil (ssget "_X" …))`. Свою программу прочитайте из файла и передайте текстом: `ah.lisp(open(путь, encoding="utf-8").read())`. Чужой файл загружайте через `(load "…")`: AutoCAD может спросить человека, доверять ли ему.

## Повторяющийся блок в файле

Модуль `детали.py`:

```python
from Autodesk.AutoCAD.DatabaseServices import Circle
from Autodesk.AutoCAD.Geometry import Point3d, Vector3d

def отверстие(ah, x, y, d, layer):
    return ah.add(Circle(Point3d(x, y, 0), Vector3d.ZAxis, d / 2), layer=layer)
```

Скрипт `ряд.py` в той же папке, запуск — `code_exec(script="C:/…/ряд.py", args={"x": [0, 40, 80]})`:

```python
import детали

result = [str(детали.отверстие(ah, x, 0, 12, "0").Handle) for x in args["x"]]
```
