Bir şarap verisi üzerinde çalışırken kullanılabilecek yöntemlerin belirlenmesi ve uygulanması, verinin analizi ve tahmin modellerinin geliştirilmesi açısından kritiktir. İşte bu bağlamda yöntem bölümünde yer alabilecek adımlar:
1. Veri Toplama ve Hazırlık:

.Bordeaux şaraplarının 2000-2016 yılları arasındaki incelemelerinin toplanması.
.İncelemelerin Wine Spectator'dan(bir amerikan şarap dergisi) toplanması ve metin tabanlı yorumların sayısal verilere dönüştürülmesi.
.Verilerin "computational wine wheel" (hesaplamalı şarap çarkı) kullanılarak makine diline dönüştürülmesi.

2.Veri Dönüştürme:
.Şarap incelemelerindeki kelimelerin sayısal değerlere dönüştürülmesi.

3.Veri Bölme:
.Verinin eğitim ve test setlerine bölünmesi

4.Model Seçimi ve Eğitimi:
.Farklı makine öğrenimi algoritmalarının kullanılması ve karşılaştırılması (Naive Bayes, SVM, Lojistik Regresyon, GBM, LDA, Decision Tree).
.Modellerin hiperparametre optimizasyonu ve çapraz doğrulama (cross-validation) kullanılarak eğitilmesi.

5.Model Değerlendirme:
.Modellerin doğruluk, kesinlik değerlendirilmesi.
.Modellerin performanslarının karşılaştırılması.

6.Sonuçların Yorumlanması:
.En iyi performansı gösteren modelin belirlenmesi.
.Bu modelin kullanılarak şarap kalitesini belirleyen önemli özelliklerin yorumlanması.

Kullanılan Modeller


1.AdaBoost (Adaptive Boosting):
Zayıf öğrenicileri güçlü bir modele dönüştürerek sınıflandırma doğruluğunu artırmak için kullanılır. Özellikle dengesiz veri setlerinde performansı artırabilir.

2.Destek Vektör Makineleri (SVM):
Yüksek boyutlu verilerde etkili olup, sınıflar arasında en iyi ayrımı yapan hiper düzlemi bulur.

3.Lojistik Regresyon:
İkili sınıflandırma problemlerinde yaygın olarak kullanılır.Şarapların 90+ veya 89- olarak sınıflandırılmasında basit ve etkili bir yöntemdir.

4.Gradient Boosting Machine (GBM):
Ağaç tabanlı modellerin doğruluğunu artırmak için kullanılır. Overfitting'i minimize ederek yüksek performans sağlar.

5.Linear Discriminant Analysis (LDA):
Sınıflar arasındaki farkı maximize ederek iyi bir sınıflandırma performansı sunar. Özellikle şarap kalitesini belirleyen temel özelliklerin belirlenmesinde etkilidir.

6.Naive Bayes:
Metin sınıflandırma problemlerinde yaygın olarak kullanılır.büyük veri setlerinde iyi performans gösterir.

7.Decision Tree (Karar Ağacı):
Veriyi bölerek karar kuralları oluşturur ve kolay yorumlanabilir.

Bu modeller, Bordeaux şaraplarının kalite tahmini ve karakterizasyonu için kullanılmıştır çünkü her biri farklı avantajlar ve analiz yetenekleri sunar. Bu modellerin kombinasyonu, şarap verisinin çok yönlü analizini mümkün kılarak en doğru ve anlamlı sonuçların elde edilmesini sağlar.






