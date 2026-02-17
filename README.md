## California Housing Veri Seti ile Doğrusal Regrasyon Kullanılarak Ev Fiyatı Tahmin Etmek 

Bu proje de doğrusal regrasyon kullanarak 1990 ABD'sindkei California eyaletindeki farklı çoğrafi özelliklere göre ortalama ev fiyat tahmini yapmak amacımızdır. 
Veri Seti 1990 ylında ABD de nüfus sayısımı verilerinden türetilmiştir. Her bir gözlem farklı coğrafi blok grununu temsil eder. 
Bu yüzden proje de ortalama ev fiyatını tahmin etmeye çalışaçağız. Veri setine direkt olarak python kütüphanelerinden birisi olan sklearn.datasets içerisinden ulaşabilirsiniz.

#### Kullanılan Doğrusal Regrasyon Modelleri
* **Basit Doğrusal Regrasyon**
* **Çoklu Doğrusal Regrasyon**
* **Ridge Regrasyon**
* **Lasso Regrasyon**
* **ElasticNet Regrasyon**

#### 1. Bağımlı Değişken

- **MedHouseVal** : Bölgede ki **ortalama ev fiyat değerini** temsil eder.


#### 2. Bağımsız Değişkenler

- **MedInc - Median Income** : Bölgedeki ortalama gelir bilgisi.
- **HouseAge — Median House Age** : Bölgedeki ortalama evlerin yaşı.
- **AveRooms - Average Rooms** : Evlerdeki ortalama oda sayısı.
- **AveBedrms - Average Bedrooms** : Evlerdeki ortalama yatak odası sayısı.
- **Population** : Bölgedeki toplam nüfus.
- **AveOccup - Average Occupancy** : Bölgede hane başına ortalama kaç kişinin yaşadığı bilgisi.
- **Latitude** : Bölgenin enlem bilgisi (kuzey-güney konumu).
- **Longitude** : Bölgenin boylam bilgisi (doğu-batı konumu).

**NOT :** AveRooms AveBedrms AveOccup değerleri ortalama değer olduğu için noktadan sonra çok fazla sayı var ama ortalama 2-3 ev var yorumu yapmamız bölgeler için daha sağlıklı olacaktır.

Bağımlı ve bağımsız değişkenlerimizin özellikleri ve veri setinin hikayesine katkısı bu şekildedir.
