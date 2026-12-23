# Trafik Videolarında Araç Anomali Tespiti

> **Durum: Geliştirme aşamasında** · TÜBİTAK 2209-A kapsamında desteklenen projem.

Trafik kamerası görüntülerinde yasaklı araçları, anomali durumlarını ve trafik yoğunluğunu tespit eden bir görüntü işleme sistemi.

Sistem şu an videolar üzerinde geliştirilip test ediliyor. Sonraki aşamada
canlı şehir kameralarından gelen görüntülere entegre edilmesi hedefleniyor.

**Kamera 1: Yasaklı araç tespiti**

[![Yasaklı araç tespiti](demo_ihlal.webp)](demo.mp4)

**Kamera 2: Duran araç anomalisi**

[![Duran araç anomalisi](demo_anomali.webp)](demo.mp4)

| Renk | Anlamı |
|---|---|
| Sarı çizgi | İzlenen yol alanı |
| Yeşil kutu | Takip edilen araç |
| Turuncu kutu | Yasaklı araç adayı, henüz doğrulanmadı |
| Kırmızı kutu | Yasaklı araç ihlali |
| Mor kutu | Duran araç anomalisi |

## Özellikler

- **Araç tespiti ve takibi:** YOLOv8 ve ByteTrack
- **Yasaklı araç ihlali:** Kamyon ve otobüsler, tek kareye değil birden çok karedeki sınıf oylamasına göre belirlenir.
- **Duran araç anomalisi:** Belirlenen süreden uzun hareketsiz kalan araçlar bulunur. Demoda bu süre 60 saniyedir.
- **Yoğunluk ölçümü:** Yol alanının araçlarla doluluk oranı hesaplanır.
- **Raporlama:** Olaylar CSV ve görüntü olarak kaydedilir.

## Devam eden çalışmalar

- Türkiye trafiğine özel veri setiyle model eğitimi (araç sınıfı karışmalarını azaltmak için)
- **Canlı şehir kamerası entegrasyonu:** Kameralardan gelen yayının anlık işlenmesi ve olayların düzenli aralıklarla raporlanması
- Veritabanı ve mail raporları
- Anomali tespitlerinin geliştirilmesi
- Yoğunluk değerinin doğruluk durumunun geliştirilmesi

## Teknolojiler

Python, PyTorch (CUDA), Ultralytics YOLOv8, ByteTrack, OpenCV

## Kaynak kod

Proje devam ettiği için kaynak kod proje bittiğinde paylaşılacaktır.
