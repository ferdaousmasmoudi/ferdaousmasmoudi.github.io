---
layout: post
title: كيف ننتقل في FreshTech من أوّل برنامج Python إلى قياس الحرارة عن بُعد؟
description: من حساب متوسّط بلغة Python إلى قراءة DHT11 بلوحة Arduino، ثم برمجة Raspberry Pi من سطر الأوامر عبر SSH.
date: "2026-12-03"
author: Dr.-Ing. Ferdaous Masmoudi
lang: ar
edition_root: /blog/2026/dht11-temperature-log/
edition_date: 3 ديسمبر 2026
permalink: /blog/2026/dht11-temperature-log/ar/
thumbnail: /assets/img/teaching/freshtech-systems.webp
image_alt: طريقتان لتوصيل DHT11. ترسل لوحة Arduino القياسات عبر USB إلى Python على الحاسوب. وتقرأ لوحة Raspberry Pi الحسّاس مباشرة ويدخل الطالب إلى طرفيّتها عبر SSH.
image_caption: ترسل لوحة Arduino القراءات إلى الحاسوب عبر USB. أمّا مع Raspberry Pi فيعمل برنامج Python على اللوحة نفسها، ويتابع الطالب عمله من الطرفية عبر SSH.
image_width: 1000
image_height: 480
related_posts: false
---

في مشروع FreshTech، يتتبّع طلبة السنة الأولى في الميكاترونيك بالمعهد الدولي للتكنولوجيا بصفاقس قراءة درجة الحرارة منذ إدخالها يدويًا في برنامج بسيط، إلى أن يصبح بإمكانهم الحصول عليها من حسّاس عن بُعد.

## البداية ببضعة أسطر من Python

يُدخل الطلبة القيم بأنفسهم قبل توصيل أيّ لوحة. في هذا المثال نحسب متوسّط ثلاث درجات حرارة، فيطبع البرنامج 20.0 °C.

```python
temperatures = [19.5, 20.0, 20.5]
average = sum(temperatures) / len(temperatures)
print(f"{average:.1f} °C")
```

## قراءة حسّاس DHT11 بواسطة Arduino

يبرمج الطلبة لوحة Arduino لقراءة الحسّاس. بعد تهيئة DHT11 والمنفذ التسلسلي، يرسل الكود المضمّن درجات الحرارة الصالحة عبر USB. يستطيع عندها برنامج Python على الحاسوب استقبال القيم من المنفذ التسلسلي.

```cpp
float temperature = dht.readTemperature();
if (!isnan(temperature)) {
  Serial.println(temperature, 1);
}
```

{% include blog-archive-figure.liquid %}

## برمجة Raspberry Pi من الطرفية عبر SSH

هنا نصل الحسّاس مباشرة بلوحة Raspberry Pi. يفتح الطلبة من حواسيبهم جلسة SSH، ثم يكتبون برامج Python ويشغّلونها من سطر أوامر اللوحة. إذا حفظوا برنامج قراءة الحسّاس باسم `mesure.py`، يشغّلونه بالأمر التالي في الطرفية البعيدة. تتولّى اللوحة قراءة الحسّاس وتسجيل القياسات.

```bash
python3 mesure.py
```

[مشروع FreshTech ضمن تدريسي في IIT](/teaching/ar/#freshtech)

## مراجع تقنية

- [قراءة حسّاس DHT باستخدام Arduino](https://learn.adafruit.com/dht/using-a-dhtxx-sensor-with-arduino)
- [الوصول إلى Raspberry Pi عبر SSH](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh)
