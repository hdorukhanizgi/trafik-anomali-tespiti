# Trafik Videolarında Araç Anomali Tespiti

> **Durum: Geliştirme aşamasında** · TÜBİTAK 2209-A araştırma projesi

Trafik kamerası görüntülerinde yasaklı araçları, uzun süre hareketsiz kalan
araçları ve trafik yoğunluğunu tespit eden bir görüntü işleme sistemi.

[![Demo](demo.gif)](demo.mp4)

**[▶ Demo videosunu izle (33 sn)](demo.mp4)**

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
- Canlı kamera entegrasyonu
- Veritabanı ve mail raporları
- Anomali tespitlerinin geliştirilmesi

## Teknolojiler

Python, PyTorch (CUDA), Ultralytics YOLOv8, ByteTrack, OpenCV

## Kaynak kod

Proje devam ettiği için kaynak kod proje bittiğinde paylaşılacaktır.

## Görüntü kaynağı

Demo, farklı kayıtlardan seçilmiş kesitlerden oluşur; bu yüzden sayaçlar sahne
değişince farklı değerler gösterir. Görüntüler: [AI City Challenge](https://www.aicitychallenge.org/) 2021,
Track 4 ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Görüntüler kesilmiş,
yeniden boyutlandırılmış ve üzerlerine tespit çizimleri eklenmiştir.
