Elde edilen sonuçlar ve bu sonuçlar ile ilgili yorumlar aşağıda sunulmuştur.

![WhatsApp Image 2024-06-03 at 13 28 22](https://github.com/SETOsfk/wine_analysis/assets/151175457/0059e7a1-1664-4fd0-a864-810839c66828)
Şekil 1.1: 0 sınıfı için özellik frekansı

Bu grafikte, Skoru 90'dan düşük olan şarapların (Diagnose = 0) belirli özelliklerin frekansı gösterilmektedir. Bu tür şaraplar genellikle "FINISH" ve "FRUIT" tatlarıyla öne çıkarken, ağır ve yoğun yapıdan ziyade hafif ve orta gövdeli bir yapı sergilerler. "CHERRY", "BLACKBERRY", "VANILLA" gibi spesifik tatlar ise daha az yaygındır.

![sdasdada](https://github.com/SETOsfk/wine_analysis/assets/110775241/5003fc0c-11e7-4f81-b388-17e324c19118)
Şekil 1.2: 1 sınıfı için özellik frekansı

Bu grafik, Skoru 90'dan yüksek olan şarapların tat ve yapı özelliklerini sunmaktadır. Bu tür şaraplar genellikle "FINISH" ve "GREAT" kalitede meyvemsi tatlar ile öne çıkarken, tam gövdeli ve zengin tatlara sahip olmaları da dikkate değerdir. "PLUM", "BLACKBERRY", "BLACK CURRANT" gibi spesifik meyve tatları, öne çıkan diğer özelliklerdir.

![WhatsApp Image 2024-06-03 at 14 11 16](https://github.com/SETOsfk/wine_analysis/assets/151175457/a79d7c40-de0e-4875-a72b-32f9311324a4)
şekil(2.1) Model performansının karşılaştırma grafiği
![WhatsApp Image 2024-06-03 at 14 10 49](https://github.com/SETOsfk/wine_analysis/assets/151175457/4ada4c25-d346-400b-b1d6-ef6061acf034)
şekil(2.2) model sonuçları

* ROC (Receiver Operating Characteristic): bir sınıflandırma modelinin performansını, özellikle sınıflar arasındaki ayrım yeteneğini değerlendirmek için kullanılan bir metriktir.
* Sens (Sensitivity): modelin gerçek pozitifleri doğru bir şekilde tanımlama oranını ölçer.
* Spec (Specificity): modelin gerçek negatifleri doğru bir şekilde tanımlama oranını ölçer.

ROC Karşılaştırması
*  RF (Random Forest): En yüksek ortalama ROC (0.939478) ve dar aralık.
*  GBM (Gradient Boosting Machine): İkinci en yüksek ortalama ROC (0.909582).
*  LOG (Logistic Regression): İyi performans, ortalama ROC (0.909391).

Sens (Sensitivity) Karşılaştırması
*  RF (Random Forest): En yüksek ortalama Sens (0.891688).
*  GBM (Gradient Boosting Machine): İkinci en yüksek ortalama Sens (0.844260).
*  LOG (Logistic Regression): Ortalama Sens (0.849063).

Spec (Specificity) Karşılaştırması
*  RF (Random Forest): En yüksek ortalama Spec (0.939548).
*  GBM (Gradient Boosting Machine): İkinci en yüksek ortalama Spec (0.901548).
*  LOG (Logistic Regression): Ortalama Spec (0.818708).

Genel olarak, Random Forest (RF) modeli tüm metriklerde (ROC, Sens, Spec) en yüksek ortalamalara sahip görünüyor. Bu nedenle, en iyi performansı Random Forest modeli sergiliyor gibi görünüyor ve bu modeli kullanmak muhtemelen en uygun tercih olacaktır.

![WhatsApp Image 2024-06-03 at 14 22 17](https://github.com/SETOsfk/wine_analysis/assets/151175457/3a4a00c7-4044-4545-b34f-0c0fb6f583b4)

Random Forest Modeli Performans Değerlendirmesi
Random Forest (RF) modelimizi test verisi üzerinde değerlendirdik ve aşağıdaki sonuçları elde ettik. Bu sonuçlar modelimizin performansını çeşitli metrikler üzerinden detaylı bir şekilde açıklamaktadır.

Genel Performans
* Doğruluk (Accuracy): %83.06
  * Modelin doğru sınıflandırma oranını göstermektedir.
  * 1%95 Güven Aralığı (CI): %81.64 - %84.42
* Kappa: 0.604
 * Modelin performansını, rastgele tahminle kıyaslandığında ölçen bir metriktir. 0.6 üzeri değerler iyi bir performansa işaret eder.

Sınıflandırma Ölçütleri
Duyarlılık (Sensitivity): %86.17
 * Gerçek pozitifleri doğru tespit etme oranıdır.
Özgüllük (Specificity): %75.07
 * Gerçek negatifleri doğru tespit etme oranıdır.

Sonuç olarak, Random Forest modeli yüksek doğruluk oranı ve güçlü duyarlılık ile başarılı bir sonuç vermiştir. Pozitif sınıfı(0) doğru tahmin etme konusunda etkilidir. Model, negatif sınıfı(1) tahmin etme konusunda yeterli bir performans göstermiştir. Genel olarak, modelin yüksek performansı, uygulanabilirliğini ve güvenilirliğini arttırmaktadır.

![WhatsApp Image 2024-06-03 at 14 22 32](https://github.com/SETOsfk/wine_analysis/assets/151175457/e64b074c-5179-4d9d-a5ba-66989b88b4c4)
Şekil(3.1) RF modeli için değişkenlerin önem düzeyleri

Random Forest Modeli İçin Değişken Önem Düzeyleri
 Şekil 3.1'de verilen grafik Random Forest modelinin sonucuna en çok etki eden değişkenleri göstermektedir.

Önem Düzeyi Yüksek Olan Değişkenler 
 * GREAT: Modelin performansına en büyük katkıyı sağlayan değişkendir. Bu değişkenin yüksek bir önem düzeyine sahip olması, modelin bu değişkeni tahminler 
 yaparken oldukça sık kullandığını gösterir.
 * MEDIUM.BODIED: İkinci en önemli değişkendir ve modelin doğruluğuna önemli ölçüde katkıda bulunur.
 * LONG: Üçüncü sırada yer alır ve önemli bir değişkendir.
 * LOVELY ve RANGE: Diğer yüksek önem düzeyine sahip değişkenlerdir.

Analizler sonucunda, Random Forest modeli, hem genel performansı hem de değişken önem düzeyleri açısından en iyi sonuçları vermiştir. Modelin kullanımı, şarap kalitesinin doğru ve güvenilir bir şekilde sınıflandırılmasını sağlar.

Karar:


Bu araştırmada incelenen veri seti; 2000 ve 2016 arasında üretilen Tüm Bordeaux şaraplarını içeriyor
Şarap incelemelerine dayanarak şarap kalitesi tahmini yapmak için Naïve Bayes, SVM, ADABOOST, Lojistik Regresyon, GBM, LDA ve Rastgele Orman sınıflandırıcısını kullandık. Genel olarak tüm yöntemler işe yarıyor ancak RF yöntemi en iyi sonucu vermektedir.
ALL BordeauxŞarap. Ayrıca Naïve Bayes sınıflandırıcısını kullanmanın avantajıyla şunları bulmayı başardık:
21. yüzyıl klasiği ve olağanüstü Bordeaux'ya yönelik önemli şarap özellikleri/nitelikleri
şaraplar. Şekil 1.1 ve 1.2'deki ortak özellikler listesi, şaraptaki genel şarap özelliklerini tanımlar.
 Şekil 3.1 de ise modelin sonucuna etkiyen özellikler gösterilmiştir. 90+ (90–) şarapların özellikleri. Bu özellikler/nitelikler üreticilerin ürün kalitesini geliştirmelerine yardımcı olabilir. Şarap yapım süreci sırasında,
şaraplarının kalitesi, istenen veya istenmeyen özelliklerin konsantre edilmesine veya seyreltilmesine olanak tanır.







