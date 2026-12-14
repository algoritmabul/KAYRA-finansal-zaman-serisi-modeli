<p align="center">
   <strong>KAYRA-Finansal Zaman Serisi modeli</strong> </p>
   <p align="center"><strong>Transformer tabanlı finansal zaman serisi modellemesi üzerine deneysel çalışmalar için geliştirilmiştir.</strong>
  </p>
<p align="center">
  <strong>Finansal Zaman Serileri için Transformer Tabanlı Sinir Ağı</strong>
  <br>
  Bir sinir ağının nasıl öğrendiğini, nelere dikkat ettiğini ve piyasa hareketlerini nasıl tahmin ettiğini keşfetmek için interaktif bir görsel analiz ortamı.
</p>

<p align="center">
  English · <a href="README.tr.md">🇹🇷 Türkçe</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Mimari-Transformer-8A2BE2" />
  <img src="https://img.shields.io/badge/Alan-Finansal%20Zaman%20Serileri-0D9488" />
  <img src="https://img.shields.io/badge/Görselleştirme-İnteraktif-amber" />
  <img src="https://img.shields.io/badge/Durum-Deneysel-orange" />
</p>

---

## Proje Hakkında

**Bar Model Neural Atlas**, finansal zaman serisi modelleme ve olasılıksal fiyat hareketi tahmini üzerine geliştirilmiş deneysel bir derin öğrenme projesidir.

Proje, finansal piyasa verilerindeki zamansal örüntüleri öğrenmek için Transformer tabanlı bir mimari kullanır.

Fiyat tahminini basit bir regresyon problemi olarak ele almak yerine, piyasa hareketlerini ayrık temsillere dönüştürür ve gelecekteki fiyat hareketi kategorileri için olasılık dağılımları üretir.

Projenin önemli bileşenlerinden biri de eğitilmiş modelin iç işleyişini görünür hâle getiren interaktif sinir ağı atlasıdır.

Amaç yalnızca tahmin üretmek değil, aynı zamanda **modelin ne öğrendiğini, nereye odaklandığını ve iç temsillerinin kararlarına nasıl katkıda bulunduğunu incelemektir.**

## Temel Mimari

```text
Finansal OHLCV Verileri
        |
        v
Piyasa Göstergelerinin Kovalanması
        |
        v
Ayrık Token Temsilleri
        |
        v
Token Embedding Katmanı
        |
        v
Zamansal Konum Embedding'leri
        |
        v
Transformer Blokları
  |             |
  | Çok Başlı   |
  | Dikkat      |
  |             |
  |     MLP     |
  |             |
  +-------------+
        |
        v
Son Katman Normalizasyonu
        |
        v
Çoklu Ufuk Tahmin Başlıkları
        |
        v
24 Sınıflı Olasılık Dağılımları
        |
        v
Yön Tahmini
```

### Model Konfigürasyonu

Projeyle birlikte sunulan atlas aşağıdaki deneysel model konfigürasyonunu temsil etmektedir:

| Parametre | Değer |
|---|---:|
| Mimari | Transformer |
| Transformer katmanı | 6 |
| Attention başlığı | 8 |
| Embedding boyutu | 256 |
| Bağlam penceresi | 256 bar |
| Sözlük boyutu | 198 |
| Girdi özellik ailesi | 20 |
| Çıktı sınıfı | 24 |
| Tahmin ufukları | 1, 2, 3, 5 bar |
| Parametre sayısı | 4.866.656 |
| Eğitim adımı | 3.000 |

Bu değerler atlas içerisinde gösterilen belirli model sürümüne aittir. Gelecekteki tüm deneylerin aynı konfigürasyonu kullanacağı anlamına gelmez.

## Temel Özellikler

### 1. Ayrık Piyasa Temsili

Piyasa verileri, doğrudan sınırsız sayısal değerler olarak modele verilmek yerine ayrık token temsillerine dönüştürülür.

Model 20 özellik ailesi kullanır:

`R B G O P V W M T Y A X K F Z U D Q S I`

Her özellik, kendi kovalanmış kategorileri ve öğrenilebilir embedding temsilleri üzerinden işlenir.

Böylece Transformer'ın öğrenebileceği yapılandırılmış bir piyasa temsili oluşturulur.

### 2. Çoklu Ufuk Tahmini

Mimari, farklı gelecek ufukları için tahmin başlıkları içerir:

- 1 bar sonrası
- 2 bar sonrası
- 3 bar sonrası
- 5 bar sonrası

Her tahmin başlığı, 24 ayrık getiri kategorisi üzerinde bir olasılık dağılımı üretir.

### 3. Olasılıksal Fiyat Hareketi Tahmini

Model tek bir fiyat değeri tahmin etmek yerine, gelecekteki farklı getiri aralıklarının gerçekleşme olasılıklarını hesaplar.

Bu yaklaşım şu analizlere imkân sağlar:

- Yükseliş olasılığı.
- Düşüş olasılığı.
- Yatay hareket olasılığı.
- Beklenen yön eğilimi.
- Tahmin belirsizliği.

Yön skoru, tahmin edilen olasılık dağılımından elde edilir:

`Skor = P(Yukarı) - P(Aşağı)`

Ayarlanabilir nötr bölge sayesinde zayıf yön sinyallerinin işlem yapılabilir tahminler olarak değerlendirilmesi önlenebilir.

---

## Sinir Ağı Atlası

Projenin en önemli bileşenlerinden biri interaktif HTML görselleştirme ortamıdır.

Atlas, sinir ağını bir kara kutu olarak sunmak yerine modelin iç durumlarını ve tanılama verilerini inceleme imkânı sağlar.

### Atlas Modülleri

| Modül | Açıklama |
|---|---|
| Sağlık Kontrolleri | Sayısal ve mimari doğrulamalar |
| Bilgi Akışı | Girdiden çıktıya tüm işlem hattı |
| Girdi Temsili | Token ve özellik görselleştirmesi |
| Embedding Analizi | Özellik katkılarının incelenmesi |
| Transformer Blokları | Katman bazında tanılama |
| Attention Analizi | Dikkat matrisleri ve başlık istatistikleri |
| Tahmin Başlıkları | Çoklu ufuk olasılık dağılımları |
| Özellik Ablasyonu | Tekil özelliklerin önem deneyleri |
| Ağırlık Analizi | Embedding geometrisi ve parametre incelemesi |
| Animasyonlu Çalışma | Modelin adım adım yürütülmesi |

### Attention Analizi

Atlas üzerinden şu özellikler incelenebilir:

- Bireysel attention başlıkları.
- Attention matrisleri.
- Geçmişe yönelik dikkat örüntüleri.
- Ortalama dikkat mesafesi.
- Attention entropisi.
- Kendine odaklanma yoğunluğu.
- Uzun mesafeli dikkat davranışı.

### Katman Analizi

Bilginin ağ içerisinde nasıl dönüştüğünü anlamak için ara Transformer temsilleri incelenir.

Atlas şu analizleri içerir:

- Residual akış normları.
- Attention çıktı katkıları.
- MLP çıktı katkıları.
- Katman bazında tahmin kaybı.
- Ara katman tahmin dağılımları.

### Özellik Ablasyonu

Tek tek girdi özelliklerinin embedding katkıları devre dışı bırakılarak modelin tahmin kaybındaki değişim ölçülür.

Bu sayede eğitilmiş modelin hangi özellik temsillerine daha fazla bağımlı olduğu araştırılabilir.

**Önemli:** Özellik ablasyonu model bağımlılığını ölçer; nedensel etkiyi kanıtlamaz.

---

## Model Doğrulama

Atlas, başarılı görünen bir eğitimin arkasında gizli kalabilecek uygulama hatalarını tespit etmek amacıyla mimari ve sayısal sağlık kontrolleri içerir.

| Doğrulama | Amaç |
|---|---|
| İleri Geçiş Doğrulaması | Atlas hesaplarını gerçek modelle karşılaştırmak |
| Nedensellik | Tahminlerin gelecek barlara bağlı olmadığını doğrulamak |
| Segment İzolasyonu | Farklı hisse dizileri arasında attention oluşmasını engellemek |
| Hedef Hizası | Bir sonraki bar hedefinin doğru hizalandığını doğrulamak |
| Padding Kontrolü | Dolgunun tahmini değiştirmediğini kontrol etmek |
| Sayısal Kararlılık | NaN ve sonsuz değerleri tespit etmek |
| Attention Tanılaması | Çökmüş veya tekdüze attention başlıklarını belirlemek |
| Embedding Tanılaması | Öğrenilmiş token temsillerini incelemek |
| Markov Referansı | Daha basit bir zamansal referans modeliyle karşılaştırmak |

Sunulan deneysel model sürümünde ileri geçiş tutarlılığı, nedensellik, segment izolasyonu, hedef hizası ve sayısal kararlılık kontrolleri başarılı olarak raporlanmıştır.

Bu testler uygulamanın yapısal doğruluğunu değerlendirmeye yöneliktir; kârlı işlem performansını kanıtlamaz.

---

## İnteraktif Model Yürütümü

Atlas, modelin bilgi akışını gösteren animasyonlu bir yürütüm ekranı içerir:

```text
OHLCV
  |
  v
Özellik Tokenları
  |
  v
Token Embedding'leri
  |
  v
Zamansal Embedding'ler
  |
  v
Transformer Katmanı 1
  |
  v
Transformer Katmanı 2
  |
  v
      ...
  |
  v
Transformer Katmanı 6
  |
  v
Tahmin Başlıkları
  |
  v
Olasılık Dağılımı
  |
  v
Yön Skoru
```

Animasyon, ara işlem aşamalarını ve attention davranışını görünür hâle getirerek modelin katman katman incelenmesini sağlar.

---

## Başlangıç

### Gereksinimler

Proje Python ve PyTorch tabanlı Transformer mimarisi üzerine geliştirilmiştir.

Kesin bağımlılık sürümleri için projenin bağımlılık dosyaları esas alınmalıdır.

### Sinir Ağı Atlasını Oluşturma

Model eğitildikten ve ilgili analiz dosyaları hazırlandıktan sonra atlas aşağıdaki komutla oluşturulabilir:

```bash
python bar_atlas.py --periyot gunluk
```

Oluşturulan HTML dosyasını modern bir web tarayıcısında açın.

Atlas, seçilen deneyin model konfigürasyonunu, iç temsillerini, tanılama sonuçlarını ve tahmin çıktılarını görüntüler.

**Not:** Yukarıdaki komut atlas oluşturma komutudur. Eğitim ve veri hazırlama işlemleri projenin ilgili betikleriyle ayrıca gerçekleştirilmelidir.

---

## Tasarım Felsefesi

Bu proje üç temel soruyu araştırır:

1. Transformer mimarisi finansal piyasa verilerinden anlamlı zamansal temsiller öğrenebilir mi?
2. Ayrık olasılık dağılımları, doğrudan fiyat regresyonuna alternatif oluşturabilir mi?
3. Eğitilmiş bir sinir ağının iç işleyişi, kara kutu olarak kabul edilmek yerine incelenebilir ve doğrulanabilir mi?

Temel amaç, tahmin modellemesini mimari şeffaflıkla birleştirmektir.

Yalnızca tahmin üretmek yeterli değildir. Bu tahminin nasıl üretildiğini anlamak da en az tahminin kendisi kadar önemlidir.

---

## Deneysel Geliştirme Durumu

Bu proje devam eden bir araştırma ve geliştirme çalışmasıdır.

Model konfigürasyonları, tokenizasyon yöntemleri, eğitim prosedürleri ve doğrulama deneyleri zaman içerisinde değişebilir.

Sunulan atlas belirli bir eğitilmiş model sürümünü temsil eder. Buradaki metrikler evrensel performans garantisi olarak değerlendirilmemelidir.

Herhangi bir yatırım kârlılığı iddiasında bulunulmamaktadır.

---

## Sorumluluk Reddi

Bu proje araştırma, deney ve eğitim amaçlıdır.

Finansal tavsiye değildir ve otomatik yatırım öneri sistemi olarak değerlendirilmemelidir.

Finansal piyasalar önemli riskler içerir. Geçmiş model performansı gelecekteki sonuçları garanti etmez.

---

## Lisans

Tercih ettiğiniz açık kaynak lisansını bu bölüme ekleyin.

Projeyi herkese açık olarak dağıtmayı planlıyorsanız depoya ayrıca bir `LICENSE` dosyası eklemeniz önerilir.

---

<p align="center">
  <strong>Modeli Keşfet. Attention'ı Anla. Tahmini İncele.</strong>
  <br>
  <sub>Transformer tabanlı finansal zaman serisi modellemesi üzerine deneysel çalışmalar için geliştirilmiştir.</sub>
</p>
