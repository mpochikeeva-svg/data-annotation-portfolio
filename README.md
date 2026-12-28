# Портфолио специалиста по разметке данных

Инструменты: CVAT (2D, 3D, видео-трекинг), Label Studio.
Типы данных: изображения, видео, облака точек LiDAR, аудио.

## 1. 3D-разметка облаков точек LiDAR (CVAT, датасет KITTI)

- Задача: кубоидная аннотация объектов (автомобили, пешеходы, велосипедисты, велосипеды, прицеп, грузовик)
  по облакам точек лидара.
- Объём: 12 отдельно отобранных кадров.
- Выравнивание боксов по проекциям Top/Side/Front
  с привязкой к синхронизированному кадру камеры.


![3D-разметка KITTI в CVAT](kitti-3D/cvat-top-view_0.png)
![3D-разметка KITTI в CVAT](kitti-3D/cvat-projections_0.png)
![3D-разметка KITTI в CVAT](kitti-3D/cvat-top-view_11.png)
![3D-разметка KITTI в CVAT](kitti-3D/cvat-projections_11.png)

Разметка (экспорт): [kitti-3D/annotations.xml](kitti-3D/annotations.xml)

## 2. Трекинг объектов на видео (CVAT)

- Задача: разметка видеопоследовательности (~1283 кадра):
  треки автомобилей, автобуса, пешеходов.
- Интерполяция между ключевыми кадрами, обработка частичной
  и полной окклюзии, завершение трека (outside) при выходе из кадра.
- Покадровая самопроверка, исправление пограничных случаев.

![Трекинг в CVAT](video-tracking/frame-with-tracks.png)
![Трекинг в CVAT](video-tracking/track-details.png)
![Демонстрация трекинга](video-tracking/tracking-demo.mp4)




Разметка (экспорт): [video-tracking/annotations.xml](video-tracking/annotations.xml)

## 3. Детекция объектов на 2D-изображениях (Label Studio)

- Задача: bounding boxes, классы car / bike / human, уличные сцены.
- Объём: 7 изображений.

![2D-детекция](2d-detection/label-studio-example_1.png)
![2D-детекция](2d-detection/label-studio-example_2.png)

Разметка (экспорт): [2d-detection/annotations.json](2d-detection/annotations.json)

## 4. Транскрибация аудио (Label Studio)

- Задача: дословная расшифровка речи, оценка качества записей
  (чистая / тихая / фоновый шум).
- Объём: N записей.

![Транскрибация](audio-transcription/label-studio-audio_1.png)
![Транскрибация](audio-transcription/label-studio-audio_2.png)

## 5. Извлечение именованных сущностей из текста (Label Studio)

- Задача: NER-разметка коротких русских текстов — имена, организации,
  локации, даты.
- Классы: PER, ORG, LOC, DATE.
- Инструмент: Label Studio, шаблон Named Entity Recognition.
- Специфика: спаны задаются текстовыми интервалами, а не областями
  на картинке; ключевая сложность — единообразные границы сущностей
  и разграничение спорных случаев (например, «Аэрофлот» как организация
  против названия авиакомпании в общем смысле).

![NER-разметка в Label Studio](ner-text/label-studio-ner-annotated.png)

Конфигурация интерфейса (шаблон разметки):
![Label config](ner-text/label-config.png)

Разметка (экспорт): [ner-text/annotations.json](ner-text/annotations.json)

## 6. Разметка и модерация (Яндекс Задания)

173 выполненных задания: классификация и детекция объектов на фото,
транскрибация аудио, модерация текстов.

![Яндекс Задания](yandex-tasks/screenshot.png).
