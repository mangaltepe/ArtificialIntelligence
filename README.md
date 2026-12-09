# Feat AI v2 · Food-101 ile yemek sınıflandırma

[İlk Feat deneyinin](https://github.com/mangaltepe/Feat#readme) devamı olan bu PyTorch çalışması, MobileNetV2’yi yemek fotoğraflarına iki aşamada uyarlar. Önce sınıflandırma katmanı eğitilir. Ardından özellik çıkaran katmanlar da açılarak modelin tamamına ince ayar yapılır.

[V2 deney defteri](FeatAi_version2.ipynb) · [Google Colab’da aç](https://colab.research.google.com/github/mangaltepe/ArtificialIntelligence/blob/main/FeatAi_version2.ipynb)

## Deney düzeni

| Aşama | Uygulama |
| --- | --- |
| Veri ayrımı | Food-101’in eğitim bölümü, sabit tohumla (`42`) %80 eğitim ve %20 doğrulama olarak ayrılır. Resmî test bölümü son değerlendirmeye ayrılır. |
| İlk eğitim | ImageNet ağırlıklarıyla başlayan MobileNetV2’nin özellik katmanları dondurulur. Yeni sınıflandırma katmanı 101 yemek sınıfını öğrenir. |
| İnce ayar | Özellik katmanlarının gradyanları açılır. Eğitim tüm model üzerinde sürer. |
| Test | Kaydedilmiş ağırlıklar geri yüklenir ve test bölümünde kayıp ile doğruluk hesaplanır. |

## Çalıştırma

Defteri Colab’da açıp tercihen GPU çalışma zamanıyla hücreleri sırayla çalıştır. İlk hücre bağımlılıkları kurar. Veri hazırlama adımı Food-101’i `data/` dizinine indirir. Eğitim sırasında oluşturulan `food_checkpoint.pth` dosyası model ve optimizer durumunu içerir. Colab oturumu kapandıktan sonra kullanmak istiyorsan dosyanın bir kopyasını sakla.
