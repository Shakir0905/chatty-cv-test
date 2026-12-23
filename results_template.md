# Отчёт по компьютерному зрению Chatty

Шакир Рамазанов · 23.12.2026

## 1. Что сдано

| Задача | Ответ | Баллы качества | x86, всего с | x86 на объект | Pi ×3 на объект | Pi ×3 / лимит с запуском |
|---|---|---:|---:|---:|---:|---:|
| asd_av | asd_av.csv | 8,02 | 1036,02 | 8,63 с | 25,90 с | 1,07 |
| asd_v | asd_v.csv | 8,34 | 1022,28 | 8,52 с | 25,56 с | 1,06 |
| age | age.csv | 4,92 | 36,91 | 3,37 мс | 10,11 мс | 0,85 |
| mood | mood.csv | 4,19 | 9,64 | 4,36 мс | 13,09 мс | 0,69 |
| gestures | gestures.csv | 4,07 | 38,92 | 25,94 мс | 77,83 мс | 1,80 |
| pose | pose.json | 7,64 | 31,43 | 159,52 мс | 478,55 мс | 2,96 |

Notebook, teach и lips пропущены, код выхода 3. Архив linux/arm64 весит 149,8 МБ. Все 14 моделей внутри. Сеть и Hailo не нужны.

В таблице ответы на исходном test и баллы tools/metrics.py до учёта времени. Для ASD единица - клип 24 с, для остальных - снимок. Intel Core i7-14700KF, Linux x86-64, CPU 0 через taskset, один поток, от запуска Python до записи файла и выхода, включая загрузку моделей. Машина общая, частота меняется. Pi 5 не измерял. Умножил полное время на три и разделил на бюджет с добавочными 20 с. Для позы это оценка на одном ядре, в контейнере используются два при наличии. При отношении выше 1 скорость даёт ноль, выше 2 снимается задача.

**Расчёт tools/score.py без отчёта.** Для оценки по правилам проверки исключил задачи выше двойного лимита, для ASD взял худшее отношение. Для позы дополнительно измерил два прогона на физических ядрах 0 и 2 через taskset. Получилось 18,513 и 18,633 с, ответы совпали побайтно с однопоточным запуском. По худшему времени прогноз на двух ядрах - 283,75 мс/кадр, всего 55,90 с при лимите 31,82 с. Поэтому на одном ядре поза исключается, на двух сохраняет баллы качества без баллов скорости.

```text
x86, один поток
asd          8.21 points  × weight 30
age          4.92 points  × weight 15
mood         4.19 points  × weight 15
speed        8.30 points  × weight 15
modules      5.85 points  × weight 20
report       0.00 points  × weight 5
TOTAL       62.45

Pi 5, прогноз на одном ядре
asd          8.21 points  × weight 30
age          4.92 points  × weight 15
mood         4.19 points  × weight 15
speed        2.95 points  × weight 15
modules      2.03 points  × weight 20
report       0.00 points  × weight 5
TOTAL       46.80

Pi 5, прогноз с двумя ядрами для позы
asd          8.21 points  × weight 30
age          4.92 points  × weight 15
mood         4.19 points  × weight 15
speed        2.36 points  × weight 15
modules      5.85 points  × weight 20
report       0.00 points  × weight 5
TOTAL       53.55
```

### Проверка контейнера

Архив загрузился как linux/arm64. На сокращённом входе QEMU принял форматы всех шести ответов. На одном клипе совпали 14 из 14 строк в каждом варианте ASD. Код 3 подтверждён для трёх пропущенных задач. Полный прогон архива ещё идёт. Время эмуляции непоказательно.

Контрольный прогон той же программы в образе linux/amd64.

```text
[asd] перекодирую клипы (обычный прогон и проверка «только прошлое»)...
[asd] asd_av.csv прогон 1: 940.5 с из 2900.0 (x0.32), баллы 7.99
[asd] asd_av.csv проверка «только прошлое»: совпало 1.000 из 1479 строк - OK
[asd] asd_v.csv прогон 1: 884.6 с из 2900.0 (x0.31), баллы 8.34
[asd] asd_v.csv проверка «только прошлое»: совпало 1.000 из 1479 строк - OK
[age] age.csv прогон 1: 33.3 с из 129.5 (x0.26), баллы 4.92
[mood] mood.csv прогон 1: 5.4 с из 42.1 (x0.13), баллы 4.19
[gestures] gestures.csv прогон 1: 31.0 с из 65.0 (x0.48), баллы 4.07
[pose] pose.json прогон 1: 17.3 с из 31.8 (x0.54), баллы 7.64
[notebook] notebook.csv: не сделано (код 3)
[teach] teach.csv: не сделано (код 3)
[lips] lips.csv: не сделано (код 3)
{
 "ranked": true,
 "gate_failed": [],
 "parts_points": {
  "asd": 8.197549761475756,
  "age": 4.923919778587075,
  "mood": 4.189340120193207,
  "speed": 9.22982251867522,
  "modules": 5.8535448798389815,
  "report": 0.0
 },
 "task_points": {
  "asd_av": 7.990251364955483,
  "asd_v": 8.335748692489272,
  "age": 4.923919778587075,
  "mood": 4.189340120193207,
  "gestures": 4.06958293953307,
  "pose": 7.637506820144893,
  "notebook": null,
  "teach": null,
  "lips": null
 },
 "speed_ratio": {
  "asd": 0.3242954904858649,
  "age": 0.25679275751934494,
  "mood": 0.12817254322890695,
  "gestures": 0.47663856444593805,
  "pose": 0.5434809068521095,
  "notebook": null,
  "teach": null,
  "lips": null
 },
 "total": 63.81
}
Итог без отчёта: 63.81 (отчёт добавляет до 5). Папка: .verify/xrun
```

## 2. Подход и ошибки

### Кто говорит

Light-ASD с визуальными свёртками INT8 получает серые лица 96×96. Вариант v использует только видео. В av добавлены MFCC, GRU и Silero VAD. Веса v занимают около 0,6 МиБ, av - 4,6 МиБ. Две регрессии обучены на AVA dev, пороги подобраны с откладыванием целых фильмов. 64×64 ухудшало точность. Последний кадр около t+160 мс, рамки и завершённые блоки звука до t+200 мс. GRU работает внутри доступного окна. В отдельной нативной проверке из отчёта ASD с seed 42 совпали 1 479 из 1 479 строк для каждого варианта.

После конца речи положительное решение сохраняется слишком долго, например av `1d06b3ae8c:a26444 при 19.0 с`, v `f73061ad2c:cdafe4 при 1.0 с`. Возможная причина - усреднение по истории. Проверил бы короткое окно для конца речи. Light-ASD могла видеть фильмы test в предобучении, поэтому оценка справочная.

### Возраст

MobileNetV3 Small FP32, 4,2 МиБ. Обучение на FairFace train с имитацией камеры. На dev выбирал поправки к трём выходам с учётом полноты классов. Максимизация одной BA снижала полноту взрослых до 0,792. Подростков часто относит к соседним классам, например `002d213a31` → adult. Увеличил бы число примеров у границ и проверил модель с упорядоченными классами.

### Настроение

Ученик 96×96 INT8, 1,3 МиБ. Дистилляция MobileFaceNet на FairFace и адаптация на CREMA-D dev. Калибровка по четырём разбиениям по актёрам. Меньшая сеть 64×64 дала F1 0,592 на dev. В test 62 из 518 спокойных лиц получили sad или angry, например `080425c673` → sad. Разрыв по расовым группам вырос с 0,0222 на dev до 0,1493. В dev только три актёра Asian. Проверил бы устойчивость на большем числе людей и в естественном разговоре.

### Жесты

SSDLite MobileNetV3 Large, две версии и две регрессии отказа, около 11,4 МиБ. В спорных случаях повторный проход на более крупном входе. Регрессии учились на HaGRIDv2 dev и дополнительных отрицательных примерах train. INT8 не дал стабильного ускорения. Пример `00ec551ba2` - point отклонён. У ладони F1 ниже 0,95. Добавил бы похожие бытовые движения и проверил компромисс между отказами и ложными командами.

### Поза

YOLOX-Nano и RTMPose-t FP32, вместе около 16 МиБ. Готовые веса COCO и Body7, на dev подбирал размер входа и фильтры. INT8 снижал AP. Для 52 из 205 людей площадью меньше 96² нет позы с OKS ≥0,5, например image_id `16212604`. Это лучший OKS без учёта ранга. Мелкие люди теряются при уменьшении кадра, а время растёт с числом рамок. Проверил бы обработку кропов пакетами и более лёгкую сеть точек.

## 3. Лицензии

- Light-ASD и Silero VAD - MIT. Разметка AVA - CC BY 4.0, права на фильмы отдельные.
- FairFace - CC BY 4.0. Код TorchVision - BSD-3-Clause. Коммерческие права на веса ImageNet отдельно не подтверждены.
- OpenCV Zoo - Apache-2.0. CREMA-D - ODbL и DbCL. Полный состав данных учителя неизвестен.
- HaGRIDv2 - лицензия HaGRID с атрибуцией и сохранением условий для производных материалов.
- YOLOX и MMPose - Apache-2.0. Разметка COCO - CC BY 4.0, лицензии фотографий индивидуальны. Права на все источники Body7 не подтверждены.

Для продукта нужна проверка прав на веса и исходные материалы. Источники, версии, исключения и команды обучения перечислены в TRAINING.md.

## 4. Полный вывод tools/metrics.py

### asd_av

```text
metric                                           value    threshold   target  verdict  points
ASD mAP                                         0.8945  >= 0.85         0.93  PASS      8.23
ASD AUC                                         0.9482  >= 0.9          0.95  PASS      9.86
ASD balanced accuracy                           0.8699  >= 0.82          0.9  PASS      8.49
ASD balanced accuracy small faces               0.7908  >= 0.7          0.82  PASS      9.03
ASD start delay p90 s                           0.2000  <= 0.4           0.2  PASS     10.00
ASD stop delay p90 s                            1.2000  <= 0.4           0.2  FAIL      0.00
ASD missed speech segments                      0.0205  <= 0.1          0.03  PASS     10.54
task points (mean of the metrics above)           8.02

Details:
{
 "rows": 12940,
 "rows without answer (counted as score 0, not speaking)": 0,
 "speaking rows": 3498,
 "small face rows (<60 px)": 2070,
 "speech segments >= 0.6 s": 195,
 "variant": "audio+video"
}
```

### asd_v

```text
metric                                           value    threshold   target  verdict  points
ASD mAP                                         0.7945  >= 0.5          0.75  PASS     10.71
ASD AUC                                         0.8926  >= 0.8           0.9  PASS      9.70
ASD balanced accuracy                           0.8054  >= 0.72         0.82  PASS      9.42
ASD balanced accuracy small faces               0.6945  >= 0.62         0.75  PASS      8.29
ASD start delay p90 s                           0.4000  <= 0.6           0.3  PASS      8.67
ASD stop delay p90 s                            1.4000  <= 0.6           0.3  FAIL      0.00
ASD missed speech segments                      0.0410  <= 0.25          0.1  PASS     11.57
task points (mean of the metrics above)           8.34

Details:
{
 "rows": 12940,
 "rows without answer (counted as score 0, not speaking)": 0,
 "speaking rows": 3498,
 "small face rows (<60 px)": 2070,
 "speech segments >= 0.6 s": 195,
 "variant": "video only"
}
```

### age

```text
metric                                           value    threshold   target  verdict  points
age recall child                                0.8675  >= 0.85         0.95  PASS      6.70
age recall teen                                 0.3980  >= 0.4           0.7  FAIL      0.00
age recall adult                                0.8979  >= 0.9          0.97  FAIL      0.00
age balanced accuracy                           0.7211  >= 0.68         0.85  PASS      6.97
age worst race gap                              0.0129  <= 0.05         0.02  PASS     10.95
task points (mean of the metrics above)           4.92

Details:
{
 "items": 10954,
 "items without answer (counted wrong)": 0,
 "answers with unknown label (counted wrong)": {},
 "answers for ids not in labels (ignored)": 0,
 "confusion (truth -> predicted: count)": {
  "adult -> adult": 7379,
  "adult -> child": 210,
  "adult -> teen": 629,
  "child -> adult": 66,
  "child -> child": 1349,
  "child -> teen": 140,
  "teen -> adult": 404,
  "teen -> child": 307,
  "teen -> teen": 470
 },
 "balanced accuracy by race": {
  "Black": 0.7082639848458564,
  "East Asian": 0.7082964866066889,
  "Indian": 0.7348493302130357,
  "Latino_Hispanic": 0.7202721300108986,
  "Middle Eastern": 0.7270763749721665,
  "Southeast Asian": 0.7156641091361448,
  "White": 0.7091133188529576
 }
}
```

### mood

```text
metric                                           value    threshold   target  verdict  points
mood macro F1                                   0.6864  >= 0.65          0.8  PASS      6.97
mood calm called sad or angry                   0.1197  <= 0.1          0.03  FAIL      0.00
mood worst race gap                             0.1493  <= 0.08         0.03  FAIL      0.00
mood worst age group gap                        0.0327  <= 0.08         0.03  PASS      9.79
task points (mean of the metrics above)           4.19

Details:
{
 "items": 2210,
 "items without answer (counted wrong)": 0,
 "answers with unknown label (counted wrong)": {},
 "answers for ids not in labels (ignored)": 0,
 "confusion (truth -> predicted: count)": {
  "angry -> angry": 476,
  "angry -> calm": 185,
  "angry -> happy": 80,
  "angry -> sad": 94,
  "calm -> angry": 16,
  "calm -> calm": 435,
  "calm -> happy": 21,
  "calm -> sad": 46,
  "happy -> angry": 21,
  "happy -> calm": 46,
  "happy -> happy": 550,
  "happy -> sad": 15,
  "sad -> angry": 22,
  "sad -> calm": 60,
  "sad -> happy": 15,
  "sad -> sad": 128
 },
 "F1 by mood": {
  "calm": 0.6993569131832797,
  "happy": 0.847457627118644,
  "sad": 0.5039370078740157,
  "angry": 0.6948905109489051
 },
 "balanced accuracy by race": {
  "African American": 0.6887400424668134,
  "Asian": 0.5629469184039393,
  "Caucasian": 0.7381714970175879
 },
 "balanced accuracy by age group": {
  "20-29": 0.7239484491588998,
  "30-44": 0.6795727361126845,
  "45+": 0.7287376451610028
 }
}
```

### gestures

```text
metric                                           value    threshold   target  verdict  points
gestures macro F1                               0.9037  >= 0.9          0.97  PASS      6.21
gesture palm stop F1                            0.9481  >= 0.95         0.99  FAIL      0.00
gestures false on no_gesture                    0.0200  <= 0.02        0.005  PASS      6.00
task points (mean of the metrics above)           4.07

Details:
{
 "items": 1500,
 "items without answer (counted wrong)": 0,
 "answers with unknown label (counted wrong)": {},
 "answers for ids not in labels (ignored)": 0,
 "confusion (truth -> predicted: count)": {
  "call -> call": 137,
  "call -> dislike": 1,
  "call -> like": 2,
  "call -> no_gesture": 9,
  "call -> point": 1,
  "dislike -> dislike": 138,
  "dislike -> no_gesture": 12,
  "fist -> fist": 133,
  "fist -> no_gesture": 13,
  "fist -> one": 1,
  "fist -> point": 3,
  "like -> call": 5,
  "like -> like": 126,
  "like -> no_gesture": 18,
  "like -> one": 1,
  "no_gesture -> call": 1,
  "no_gesture -> like": 1,
  "no_gesture -> no_gesture": 147,
  "no_gesture -> palm": 1,
  "ok -> fist": 1,
  "ok -> no_gesture": 5,
  "ok -> ok": 142,
  "ok -> one": 1,
  "ok -> palm": 1,
  "one -> no_gesture": 8,
  "one -> one": 142,
  "palm -> call": 1,
  "palm -> fist": 1,
  "palm -> no_gesture": 8,
  "palm -> ok": 2,
  "palm -> palm": 137,
  "palm -> peace": 1,
  "peace -> fist": 1,
  "peace -> no_gesture": 4,
  "peace -> one": 7,
  "peace -> peace": 138,
  "point -> fist": 1,
  "point -> no_gesture": 82,
  "point -> point": 67
 },
 "F1 by gesture": {
  "call": 0.9319727891156463,
  "dislike": 0.9550173010380623,
  "fist": 0.926829268292683,
  "like": 0.9032258064516129,
  "no_gesture": 0.6447368421052632,
  "ok": 0.9659863945578231,
  "one": 0.9403973509933775,
  "palm": 0.9480968858131488,
  "peace": 0.9550173010380623,
  "point": 0.6063348416289592
 }
}
```

### pose

```text
metric                                           value    threshold   target  verdict  points
pose AP                                         0.5550  >= 0.5          0.62  PASS      7.83
pose AP50                                       0.8160  >= 0.78         0.88  PASS      7.44
task points (mean of the metrics above)           7.64

Details:
{
 "images": 197,
 "AP by OKS threshold": {
  "0.5": 0.8160260995844869,
  "0.55": 0.7966356016661219,
  "0.6": 0.7757640420969979,
  "0.65": 0.7321322823665615,
  "0.7": 0.67878975670353,
  "0.75": 0.6012413176806941,
  "0.8": 0.5209499571564103,
  "0.85": 0.36592437073167483,
  "0.9": 0.20731233348055053,
  "0.95": 0.0554151356060647
 }
}
```
