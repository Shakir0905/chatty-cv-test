# Данные и веса решения

Собственное обучение и калибровка использовали dev и перечисленные ниже внешние источники. Test использовался только для проверки. Из AVA использована только train. Фильмы test исключены из собственного обучения, но могли входить в предобучение Light-ASD. Поэтому оба результата ASD на test справочные. Полные списки стороннего предобучения доступны не для всех моделей.

Версии инференса в образе - Python 3.12, NumPy 2.2.6, OpenCV Headless 4.12.0.88, ONNX Runtime CPU 1.22.1. Пути в каждом разделе даны относительно соответствующего модуля в solution/.

## Кто говорит (asd)
### Данные

* [AVA-ActiveSpeaker](https://research.google.com/ava/active-speaker/), Roth et al., Google, 2019. Использовал только часть train, подготовленную CrazyBots как `data/asd/dev` (12 фильмов, 120 клипов). Рамки пересчитаны, изображение искажено моделью камеры. Разметка [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Эта лицензия не распространяется на сами фильмы. Видео не поставляются с решением.
* На dev обучены две логистические регрессии и подобраны пороги. Для собственного обучения исключены все фильмы из `data/asd/test/manifest.tsv`. Программа обучения сверяет имена фильмов двух частей. Разметка test используется только для оценки.

### Готовые веса

* [Light-ASD, Liao et al., CVPR 2023](https://github.com/Junhua-Liao/Light-ASD/tree/ed38c232de5efe0261dbd68627c0ade7cdfe14eb), `weight/pretrain_AVA_CVPR.model`, SHA-256 `d44bc3ea7baa8e0946fa3921311714a630ed8b90a1928fab0dbe30d918909317`. Лицензия репозитория MIT, копия в `models/Light-ASD.LICENSE`. Веса заморожены. Визуальный кодировщик и классификатор используются в обоих вариантах, аудиокодировщик и GRU с классификатором только в av. Авторы обучали на AVA-ActiveSpeaker train. **Считаю, что готовая модель могла видеть все фильмы открытого test**. По правилу README §6 результаты обоих вариантов на test справочные.
* [Silero VAD v5.1.2](https://github.com/snakers4/silero-vad/tree/v5.1.2), `src/silero_vad/data/silero_vad.onnx`, SHA-256 `2623a2953f6ff3d2c1e61740c6cdb7168133479b267dfef114a4a3cc5bdd788f`. Только av, файл без изменений, MIT (`models/Silero.LICENSE`). Авторы не публикуют полный перечень обучающих записей. Исключить пересечение с аудио фильмов независимо нельзя.

### Воспроизведение

Из каталога `solution/asd` при уже подготовленном dev, в отдельном окружении Python 3.12 с зависимостями из requirements.txt, torch 2.8.0 CPU и onnx 1.17.0, выполнить

```sh
mkdir -p .cache models
git clone https://github.com/Junhua-Liao/Light-ASD.git .cache/light
git -C .cache/light checkout ed38c232de5efe0261dbd68627c0ade7cdfe14eb
curl -fL https://raw.githubusercontent.com/snakers4/silero-vad/v5.1.2/src/silero_vad/data/silero_vad.onnx -o models/vad.onnx
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python export.py
python quantize.py
python train.py
```

Для запуска в образ достаточно скопировать infer.py и models/ с лицензиями, установить requirements.txt. Сеть для запуска не нужна.

## Возраст и настроение (face)
### Данные

| Набор | Часть и применение | Условия |
|---|---|---|
| [FairFace](https://github.com/dchen236/FairFace), Kärkkäinen и Joo, 2021 | [HuggingFaceM4, версия 54d573c](https://huggingface.co/datasets/HuggingFaceM4/FairFace/tree/54d573cdb8b5af490ba8da9da2799628f6e5c496/0.25), padding 0.25, два файла train. Из 86 744 исключены все 6 000 имён из age/dev по source. На оставшихся 80 744 обучена модель возраста с имитацией камеры. На age/dev выбраны смещения возраста. Для первоначальной дистилляции mood использованы все 86 744 фото train без меток, для дообучения - 6 000 снимков age/dev без меток. | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D), Cao, Cooper, Keutmann, Gur, Nenkova, Verma, 2014 | Только 43 актёра mood/dev. 2 051 снимок CrazyBots и 2 051 соответствующий [ролик VideoFlash](https://github.com/CheyneyComputerScience/CREMA-D/tree/master/VideoFlash) из поля source. По 7 кадров на ролик для аугментации ученика. Четыре части по актёрам для валидации, учитель обучен только на снимках. Для калибровки INT8 использованы 256 снимков из этого же набора. | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) для базы, [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) для содержимого |
| [ImageNet-1K](https://www.image-net.org/challenges/LSVRC/2012/) | Только через готовые веса TorchVision. Исходные изображения не скачивались. | [Условия доступа ImageNet](https://www.image-net.org/download.php), исследовательское использование исходной базы |

### Готовые веса

* Возраст - [TorchVision MobileNetV3 Small IMAGENET1K_V1](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.mobilenet_v3_small.html), [файл](https://download.pytorch.org/models/mobilenet_v3_small-047dcff4.pth), SHA-256 `047dcff4addef86ea5bc2eff13c9614dc11f47ab1160d0a71a25e7db994f4e1f`. Предобучение на ImageNet-1K. Код TorchVision под BSD-3-Clause, см. LICENSE-TorchVision.txt. [Авторы отдельно предупреждают об условиях использования предобученных моделей](https://github.com/pytorch/vision#disclaimer-on-pre-trained-models). Самостоятельное коммерческое разрешение на веса не подтверждено.
* Настроение - [OpenCV Zoo, Progressive Teacher / MobileFaceNet, Jing Jiang и Chengrui Wang](https://github.com/opencv/opencv_zoo/tree/main/models/facial_expression_recognition), [версия 2022july](https://media.githubusercontent.com/media/opencv/opencv_zoo/main/models/facial_expression_recognition/facial_expression_recognition_mobilefacenet_2022july.onnx), SHA-256 `4f61307602fc089ce20488a31d4e4614e3c9753a7d6c41578c854858b183e1a9`. Файлы модели под Apache-2.0, см. LICENSE-OpenCV-Zoo.txt. В описании RAF-DB указан для оценки, полный перечень источников обучения этих весов не приведён. Для учителя изменён классификатор, веса дообучены на CREMA-D. В инференсе используется только ученик, обученный с нуля дистилляцией. RAF-DB напрямую не использован.

Открытые части задания подготовлены CrazyBots, см. LICENSES.md в корне. На dev учили mood и калибровали обе задачи. Test использован для проверки. При обучении, квантизации и поиске поправок доступны только train и dev. Прежний кодировщик сходства исключён из поставки. AVA не использована. В поставку для инференса входят infer.py, models, зависимости и лицензионные уведомления. Кэши, ответы и обучающие скрипты в образ не копировать.

В отдельном эксперименте проверено дополнительное предобучение на [FER2013 train, Jeneral, 3a46cbf](https://huggingface.co/datasets/Jeneral/fer-2013/tree/3a46cbfae3f5b348449335f300666a0ae330f121), 28 709 изображений. Карточка указывает Apache-2.0, права на исходные фотографии отдельно не подтверждены. Этот вариант отброшен по результатам dev. Данные и производные веса FER2013 не входят в итоговые модели.

### Повтор обучения

Запуск из solution/face, Python 3.12. Для обучения дополнительно нужны torch 2.13.0+cu130, torchvision 0.28.0+cu130, onnx 1.18.0, onnx2torch 1.5.15, pyarrow 20.0.0, Pillow. На этой машине использованы локальные библиотеки CUDA и PyTorch через ссылки в своей .venv. При первом запуске train_age.py и при проверке 8 эпох mood использованы доступные локально NumPy 2.5.2 и OpenCV 5.0.0. Для инференса версии зафиксированы в requirements.txt.

В .cache поместить два train-*.parquet из каталога 0.25 по ссылке выше с исходными именами, а также веса под именами mnv3.pth и fer.onnx соответственно. Для адаптации использованы сохранённые веса учителей t0.pt … t3.pt и tfull.pt, а также res.pt из предыдущего запуска. Скрипт clips.py загружает исходные ролики через curl. Инференс работает без сети.

```bash
mkdir -p .cache models
python train_age.py
python calibrate.py age
python train_mood.py 20 cv 112
python train_mood.py 20 full 112
python clips.py
python student.py
python adapt.py cv 60
python quantize_mood.py cv
python calibrate.py int8
python ../../tools/metrics.py mood ../../data/mood/dev/labels.csv .cache/oof.csv
python adapt.py full 60
python quantize_mood.py
```

Команды запускаются из solution/face. Для mood нужны оба файла FairFace train, fer.onnx, age/dev и mood/dev. Для повторного запуска clips.py достаточно локального кэша роликов в .cache/clips. Разбиения учителя и ученика совпадают, NumPy seed 42, PyTorch seed 65. CUDA допускает небольшие различия между запусками.

1. Учитель MobileFaceNet получает RGB 112×112, четыре выхода и 20 эпох обучения. Начальные angry и disgust усреднены. В student.py ученик с пятью остаточными блоками и входом 96×96 воспроизводит признаки и логиты исходной модели до адаптации к CREMA-D. Взята контрольная точка после 12 эпох из 18 по косинусному расписанию AdamW (начальная скорость 0,003). SHA-256 исходного res.pt в этом запуске - `1174cccb1f54678d46c07cf1af5b0175c1c3a31c3e8a07b2486086e9261a633c`.
2. clips.py находит область лица по центральному фрагменту dev-снимка в середине его ролика. Из той же области берутся кадры со смещениями 0, ±4, ±8 и ±12. Метка ролика переносится на кадры, что может вносить шум. В adapt.py с вероятностью 0,78 снимок заменяется одним из этих кадров. Все дополнительные кадры отложенного актёра исключены из обучения его разбиения.
3. Дообучение длится 60 эпох с AdamW и косинусным снижением скорости от 0,00032. В каждом батче 64 снимка mood и 32 без меток из age/dev. Коэффициенты кросс-энтропии и KL-дивергенции равны 1,2 и 1,0, температура 2. Для размеченных снимков обе потери умножаются на вес, пропорциональный `N(race)^(-1/2) × N(age_group)^(-1/4)`. Частоты и нормировка до среднего веса 1 считаются по обучающей части разбиения. Для кросс-энтропии также используются веса классов 1,3 / 1 / 1,8 / 1.
4. calibrate.py подбирает общие поправки по отложенным логитам INT8 из четырёх разбиений dev по актёрам. Для каждого разбиения диапазоны INT8 рассчитаны только на обучающей части. На инференсе демографические метки не нужны. В финальном обучении используются все актёры dev. quantize_mood.py применяет статическую квантизацию ONNX Runtime QDQ, активации UINT8, веса INT8 по каналам. Взяты первые 256 JPEG из mood/dev по имени. Вход принимает байты BGR, перестановка каналов перенесена в ядро первой свёртки. Возраст остаётся FP32.

В выводе `calibrate.py int8` использована строка `single` с ограничением 0,065 на ложные тревоги. Оба разрыва ограничены значением 0,05. Условия применяются к точке и к среднему по точке и шести соседям. Выбранные смещения (2,0, 1,2, 0,8, 0) зафиксированы в `infer.py`. При повторном обучении вывод скрипта не меняет параметры инференса автоматически. Вариант 64×64 с удалением по одному остаточному блоку в middle и end и пуллингом 2×2 с шагом 1 проверен только на dev и отклонён.

### SHA-256 поставляемых ONNX

```text
9c28e22a7c93930a692ab8647466d8086245a699c5db8e9b7a4d6fc812e51314  models/age.onnx
214667c0ce30331f8d4c09ab22dc9edc1f29c4d7401e5b2116467532ae1833cf  models/mood.onnx
```

## Жесты и поза (body)
### Что обучалось

Две логистические регрессии отличают жест от отсутствия команды. У каждой 102 признака и смещение. Использованы оценки классов по кадру и в лучшей рамке, её положение, пропорции, тип опорной рамки и смещения. Веса нейросетей не дообучались.

* Из 1000 кадров `data/gestures/dev` (HaGRIDv2 в обработке CrazyBots) и их горизонтальных отражений получено 2000 примеров, включая 200 отрицательных. Вес каждого равен 1.
* Из [HaGRIDv2 no_gesture](https://rndml-team-cv.obs.ru-moscow-1.hc.sbercloud.ru/datasets/hagrid_v2/hagrid_v2_zip/no_gesture.zip) взяты только 1464 изображения по ключам `annotations/train/no_gesture.json` из [архива разметки](https://rndml-team-cv.obs.ru-moscow-1.hc.sbercloud.ru/datasets/hagrid_v2/annotations_with_landmarks/annotations.zip). Для каждого снимка выбрана область вокруг руки. Применён профиль `candidate` из `build/robot_camera.py`, seed равен индексу ключа в алфавитном порядке. Вес 0,15 ограничивает вклад искусственно кадрированных отрицательных примеров.
* Для подбора порогов использованы прогнозы на пяти отложенных частях. Номер части равен индексу исходной строки dev или отсортированного ключа train по модулю 5. Оба вида снимка dev всегда в одной части. Идентификаторов людей в CSV нет. После выбора параметров обе регрессии обучены на всех 3464 примерах с L2-регуляризацией без штрафа за смещение.

На 234 снимках `data/pose/dev` (COCO 2017 val в обработке CrazyBots) сравнивал модели, фильтры детекций и размеры входа. Пробная INT8-квантизация обеих задач калибровалась только на dev и в поставку не вошла. Оба test использованы только для итоговых замеров и описания ошибок. AVA не использована. Полные списки обучения сторонних весов независимо не проверены, возможные пересечения с исходными наборами задания указаны ниже.

### Веса

| Файл и источник | Обучение по данным авторов | Лицензия и изменения |
|---|---|---|
| gestures · [SSDLiteMobileNetV3Large.pth](https://rndml-team-cv.obs.ru-moscow-1.hc.sbercloud.ru/datasets/hagrid_v2/models/SSDLiteMobileNetV3Large.pth), SHA-256 начинается с `daf7c479d01931a3` | HaGRIDv2, [конфигурация](https://github.com/hukenovs/hagrid/blob/master/configs/SSDLiteMobileNetV3Large.yaml). Отдельно точный список фото чекпойнта не опубликован | [HaGRID](https://github.com/hukenovs/hagrid/blob/master/license/en_us.pdf), вариант CC BY-SA 4.0. Экспорт в `hands.onnx` и `hands_full.onnx` с одной и двумя шкалами детекции, без декодирования рамок. Для адаптации сохраняются условия HaGRID. Архитектура [torchvision](https://github.com/pytorch/vision/blob/v0.23.0/LICENSE) BSD-3-Clause |
| pose · [YOLOX-Nano 0.1.1rc0](https://github.com/Megvii-BaseDetection/YOLOX/releases/download/0.1.1rc0/yolox_nano.onnx) | COCO, детекция объектов | [YOLOX Apache-2.0](https://github.com/Megvii-BaseDetection/YOLOX/blob/main/LICENSE), в `person.onnx` вход изменён на 384×288, оставлен только класс person |
| pose · [RTMPose-t 026a1439](https://download.openmmlab.com/mmpose/v1/projects/rtmposev1/onnx_sdk/rtmpose-t_simcc-body7_pt-body7_420e-256x192-026a1439_20230504.zip) | [Body7, 420 эпох](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose) | [MMPose Apache-2.0](https://github.com/open-mmlab/mmpose/blob/main/LICENSE), в `pose.onnx` зафиксирован размер пакета 1 |

В предыдущей версии и экспериментах использованы [MobileNetV3_large.pth](https://rndml-team-cv.obs.ru-moscow-1.hc.sbercloud.ru/datasets/hagrid_v2/models/MobileNetV3_large.pth) (HaGRIDv2, те же условия HaGRID) и [RTMPose-s 256×192 acd4a1ef от 04.05.2023](https://download.openmmlab.com/mmpose/v1/projects/rtmposev1/onnx_sdk/rtmpose-s_simcc-body7_pt-body7_420e-256x192-acd4a1ef_20230504.zip) (Body7, те же условия MMPose). Также проверен [RTMDet-nano person 05d8511e](https://download.openmmlab.com/mmpose/v1/projects/rtmpose/rtmdet_nano_8xb32-100e_coco-obj365-person-05d8511e.pth) из [MMDetection](https://github.com/open-mmlab/mmdetection/blob/main/LICENSE) (Apache-2.0 для кода). В конфигурации чекпойнта указаны COCO train2017, [Objects365 V1 train](https://www.objects365.org/) и предобучение CSPNeXt на [ImageNet-1K](https://www.image-net.org/). Эти наборы имеют собственные условия использования. Все три экспериментальных чекпойнта исключены из поставки.

Дополнительно на pose/dev проверен [YOLO26n-pose, релиз v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/yolo26n-pose.pt), SHA-256 `eb3bb8268828aeaf515cec23a4bfafd793944a86fe9af94ba7823609c14522a9`. Источник обучения по [документации авторов](https://docs.ultralytics.com/tasks/pose/) - COCO Keypoints. Экспорт через Ultralytics 8.4.253, [AGPL-3.0 или коммерческая лицензия](https://www.ultralytics.com/license). Для экспериментального QDQ INT8 использованы первые 40 изображений pose/dev по имени файла, веса свёрток поканальные. Чекпойнт, его производные и библиотека Ultralytics в поставку не входят.

### Исходные данные и ограничения

* [HaGRIDv2](https://github.com/hukenovs/hagrid), Kapitanov, Makhliarchuk, Kvanchiani, Nagaev, Kraynov, Nuzhdin. Разделение по людям у авторов. Кадры задания взяты из проверочной части. Требуются атрибуция и сохранение условий для производных материалов.
* [COCO](https://cocodataset.org/#termsofuse), Lin et al. Разметка CC BY 4.0, лицензии снимков Flickr индивидуальны. В задании только категории лицензий 4, 5, 7 и 8, авторы в `data/pose/*/sources.csv`. Ограничение на категории снимков задания нельзя переносить на обучение внешних моделей.
* В Body7 кроме COCO входят [AI Challenger](https://github.com/AIChallenger/AI_Challenger_2017), [CrowdPose](https://github.com/Jeff-sjtu/CrowdPose), [MPII Human Pose](https://human-pose.mpi-inf.mpg.de/), [sub-JHMDB](https://jhmdb.is.tue.mpg.de/), [Halpe](https://github.com/Fang-Haoshu/Halpe-FullBody) и [PoseTrack18](https://posetrack.net/). Для этих шести наборов не удалось подтвердить разрешение на коммерческое использование всех материалов. У каждого свои условия, включая права на исходные фото и видео. Напрямую эти данные не использовались.

**Для продукта** лицензии Apache-2.0 относятся к проектам. Отдельная гарантия прав на все веса и исходные данные отсутствует. До проверки прав на Body7 и сторонние чекпойнты считать коммерческий выпуск несогласованным. В рабочем инференсе Ultralytics не используется.

### Воспроизведение

Из каталога body в отдельном окружении Python 3.12 установить зависимости из requirements.txt, для экспорта дополнительно torch 2.8.0 CPU, torchvision 0.23.0 CPU и onnx 1.24.0. Скачать по ссылкам выше в `.cache/` файлы `SSDLiteMobileNetV3Large.pth`, `yolox_nano.onnx` (SHA-256 начинается с `c789161ed43c8269`) и архив RTMPose-t. Архивы HaGRIDv2 с отрицательными примерами и разметкой сохранить как `.cache/ng.zip` и `.cache/an.zip` соответственно (начала SHA-256 `35b7a89f3dfb602e` и `ca27a177cc9f061e`). Из архива RTMPose-t извлечь `end2end.onnx` как `.cache/t.onnx` (SHA-256 начинается с `a6c2f6a3896a4d51`).

```sh
mkdir -p models
python export_pose.py
python export_gestures.py
python prepare_negatives.py
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python train.py
```

Обучение и экспорт работают на CPU. Для инференса нужны только `infer.py`, шесть ONNX из `models/` и зависимости `requirements.txt`. При упаковке сохранить уведомления из `licenses/` и сведения об авторстве и изменениях из этого файла. Исключить `.cache/` и `.venv/`.

### Эксперимент после сборки

Архив и ответы в submission относятся к описанной выше версии FP32 модулей body. В рабочем дереве отдельно проверен кандидат с обновлёнными порогами отказа на пяти отложенных частях gestures/dev и отрицательных примерах HaGRIDv2 train. Веса жестов прежние. Для частичной квантизации YOLOX-Nano использованы первые 64 изображения pose/dev по images.json, для RTMPose-t первые 120 кропов pose/dev от YOLOX-Nano FP32. Статическая квантизация QDQ MinMax, веса INT8 по каналам, активации UINT8. Новых источников данных нет. Test не участвовал в выборе параметров или калибровке. Команды воспроизведения кандидата приведены в solution/body/TRAINING.md.
