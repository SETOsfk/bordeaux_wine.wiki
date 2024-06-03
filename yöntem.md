Bu araştırmada, Bordeaux bölgesinde üretilen şarapların incelemeleri toplanmıştır böylelikle şarap skorlarının, incelemedeki hangi kelimelere bağlı olduğu analiz edilmiştir. Bunun için veri seti 90+ ve 89- olmak üzere iki sınıfa ayrılmıştır. Bu sayede bir şarap incelemesinde yüksek skor almaya etkiyen faktörler saptanabilir.

Bir şarap verisi üzerinde çalışırken kullanılabilecek yöntemlerin belirlenmesi ve uygulanması, verinin analizi ve tahmin modellerinin geliştirilmesi açısından kritiktir. 
1. Bu bağlamda yöntem bölümünde yer alabilecek adımlar;
1.1 Veri Toplama ve Hazırlık:

Bordeaux şaraplarının 2000-2016 yılları arasındaki incelemelerinin toplanması.
İncelemelerin Wine Spectator'dan(bir amerikan şarap dergisi) toplanması ve metin tabanlı yorumların sayısal verilere dönüştürülmesi. Verilerin "computational wine wheel" (hesaplamalı şarap çarkı) kullanılarak makine diline dönüştürülmesi. Eğer ki inceleme metni değeri içeriyorsa "1" içermiyorsa "0" olarak işaretlenmiştir.

![Understanding_21st_Century_Bordeaux_Wines_from_Win](https://github.com/SETOsfk/wine_analysis/assets/110775241/602a9620-8ae6-4b42-b4ec-a8bb18272a2d)
Şekil 1.1: İncelemelerin makine diline dönüştürülmesi.

1.2 Veri Bölme ve Değişken seçimi:
RFI yöntemi ile önemli değişkenlerin seçilmesi sağlandı sütun sayısı büyük bir oranda azaldı.
Rastgele Ormanlarda Değişken Önemi olarak da bilinen Rastgele Orman Önemi (RFI), Rastgele Orman modeli oluştururken veri setindeki her değişkenin önemini ölçmek için kullanılan bir tekniktir. Bir özelliğin önemi, modelin doğruluğuna ne kadar katkıda bulunduğuna göre belirlenir. Modelin hatasını azaltmaya daha fazla katkıda bulunan özelliklerin daha önemli olduğu düşünülmektedir. Sonrasında veri %70 oranında eğitim ve %30 oranında test olmak üzere ikiye bölündü.

1.3 Model Seçimi ve Eğitimi
Farklı makine öğrenimi algoritmalarının kullanılması ve karşılaştırılması (Naive Bayes, SVM, Lojistik Regresyon, GBM, LDA, Karar ağacı).
Modellerin çapraz doğrulama (cross-validation) kullanılarak eğitildi.

1.4 Model Değerlendirme:
Modellerin doğruluk, hassaslık değerlendirilmesi ve model performanslarının karşılaştırılması.

1.5.Sonuçların Yorumlanması:
En iyi performansı gösteren modelin belirlenmesi.
Bu modelin kullanılarak şarap kalitesini belirleyen önemli özelliklerin yorumlanması.

2 Kullanılan Modeller;

2.1 AdaBoost (Adaptive Boosting):
Zayıf öğrenicileri güçlü bir modele dönüştürerek sınıflandırma doğruluğunu artırmak için kullanılır. Özellikle dengesiz veri setlerinde performansı artırabilir.

2.2 Destek Vektör Makineleri (SVM):
Yüksek boyutlu verilerde etkili olup, sınıflar arasında en iyi ayrımı yapan hiper düzlemi bulur.

2.3 Lojistik Regresyon:
İkili sınıflandırma problemlerinde yaygın olarak kullanılır. Şarapların 90+ veya 89- olarak sınıflandırılmasında basit ve etkili bir yöntemdir.

2.4 Gradient Boosting Machine (GBM):
Ağaç tabanlı modellerin doğruluğunu artırmak için kullanılır. Overfitting'i minimize ederek yüksek performans sağlar.

2.5 Linear Discriminant Analysis (LDA):
Sınıflar arasındaki farkı maksimize ederek iyi bir sınıflandırma performansı sunar. Özellikle şarap kalitesini belirleyen temel özelliklerin belirlenmesinde etkilidir.

2.6 Naive Bayes:
Metin sınıflandırma problemlerinde yaygın olarak kullanılır. Büyük veri setlerinde iyi performans gösterir.

2.7 Decision Tree (Karar Ağacı):
Veriyi bölerek karar kuralları oluşturur ve kolay yorumlanabilir.

Bu modeller, Bordeaux şaraplarının kalite tahmini ve karakterizasyonu için kullanılmıştır çünkü her biri farklı avantajlar ve analiz yetenekleri sunar. Bu modellerin kombinasyonu, şarap verisinin çok yönlü analizini mümkün kılarak en doğru ve anlamlı sonuçların elde edilmesini sağlar.

3. Verilerin analizi

Verilerin analizi için Rstudio 4.3.3, PositCloud 4.3.3 ve Github kullanılmıştır. Öncelikle değişken dönüşümü yapılmıştır. Bunun için Rstudio'da bulunan "tidyr" paketinden yararlanılmıştır. Sonrasında boyut indirgeme işlemi RFI paketi ile gerçekleştirilmiştir ardından 1 ve 0 sınıflarında oluşan denge sorunu oversampling ve undersampling'in birleşimi olan "both" metodu ile giderilmiştir. Bu yöntem; azınlık sınıfı için sentetik veriler üretirken çoğunluk sınıfındaki örnek sayısını azaltarak sınıfları dengeler. Sonrasında 1.3 ve 2. kısımda verilen yöntemler veri uygulanıp sonuçlar elde edilmiştir.

![image](https://github.com/SETOsfk/wine_analysis/assets/110775241/d17ea126-b0b8-4581-92aa-5861ae80e6ac)
Şekil 3.1: Sınıflardaki dengesizlik giderilmeden önce oranlar.

![image](https://github.com/SETOsfk/wine_analysis/assets/110775241/eecfa132-befa-4b3c-be03-4148a1000198)
Şekil 3.2: Sınıflardaki dengesizlik giderildikten sonra oranlar.





