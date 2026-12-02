# Simülasyonda Ambulanslar İçin Öncelikli Kavşak Kontrolü

## Proje Hakkında

Bu projede, ambulansların sinyalize kavşaklardan daha hızlı ve güvenli geçebilmesi amacıyla dinamik bir trafik ışığı kontrol sistemi geliştirilmiştir.

SUMO trafik simülasyonu, Python ve TraCI kullanılarak dört kollu bir kavşak modellenmiştir. Sistem, ambulansın yaklaşım yönünü ve kavşağa kalan mesafesini algılayarak trafik ışıklarını ambulansa geçiş önceliği verecek şekilde yönetmektedir.

Ambulans geçtikten sonra bekleyen trafik yönüne 25 saniyelik telafi yeşili verilmekte ve sistem normal sinyalizasyon düzenine dönmektedir.

## Kullanılan Teknolojiler

- Python 3.11
- Eclipse SUMO 1.28.0
- SUMO NetEdit
- TraCI
- Matplotlib
- Git ve GitHub

## Projenin Özellikleri

- Dört yönden gelen ambulansları algılama
- Ambulans konumu, hızı ve kavşağa kalan mesafeyi takip etme
- 80 metre içinde ambulans önceliğini etkinleştirme
- Ambulansın yaklaşım yönüne uygun yeşil ışık fazını seçme
- 3 saniyelik sarı ışık geçişi
- 2 saniyelik tüm kırmızı güvenlik aşaması
- Ambulans geçişinden sonra 25 saniyelik faz toparlama
- Araç çarpışmalarını kontrol etme
- Ambulans geçiş sürelerini hesaplama
- Farklı trafik senaryolarını çalıştırma

## Proje Dosyaları

| Dosya | Açıklama |
|---|---|
| `main.py` | Ana simülasyon programı ve senaryo yönetimi |
| `ambulans_algilama.py` | Ambulansın konumunu, yönünü ve mesafesini belirleme |
| `trafik_isigi_kontrol.py` | Dinamik trafik ışığı kontrol algoritması |
| `simo.net.xml` | SUMO kavşak ağı |
| `routes.rou.xml` | Normal araç ve ambulans rotaları |
| `simulation.sumocfg` | SUMO simülasyon yapılandırması |
| `performans_analizi.py` | Önceki testlerin performans karşılaştırması |
| `oncelik_karsilastirma.png` | Öncelikli ve önceliksiz sistem karşılaştırma grafiği |
| `senaryo_karsilastirma.png` | NORMAL ve KUYRUK senaryoları karşılaştırma grafiği |

## Simülasyon Senaryoları

**COKLU_YON:** Batı, Kuzey, Doğu ve Güney yönlerinden gelen dört ambulansın sırayla test edildiği senaryodur.

**KUYRUK:** Ambulansın yaklaşım yoluna ek araçlar yerleştirilerek yoğun trafik koşullarının incelenmesi amacıyla hazırlanan senaryodur.

**AMBULANSSIZ:** Ambulans bulunmayan normal trafik akışının incelenmesi için hazırlanmış senaryo seçeneğidir.

Senaryo seçimi `main.py` dosyasındaki `SENARYO` değişkeninden yapılmaktadır. Güncel varsayılan senaryo `COKLU_YON` olarak ayarlanmıştır.

## Projenin Çalıştırılması

**1.** Bilgisayarda Python ve SUMO kurulu olmalıdır. SUMO'nun çalıştırılabilir dosyalarının sistem tarafından erişilebilir olması gerekir.

**2.** Gerekli Python kütüphaneleri yüklenmelidir:

```bash
python -m pip install traci matplotlib
```

**3.** Terminalde proje klasörüne geçilmelidir.

**4.** Simülasyon şu komutla başlatılmalıdır:

```bash
python main.py
```

Program SUMO-GUI arayüzünü açar. Ambulansların geçiş bilgileri ve simülasyon sonuçları terminalde görüntülenir.

## Test Sonuçları

### Dört Yönlü Ambulans Senaryosu

Güncel `COKLU_YON` senaryosunda elde edilen sonuçlar:

| Ambulans Yönü | Geçiş Süresi |
|---|---:|
| Batı → Doğu | 9 saniye |
| Kuzey → Güney | 15 saniye |
| Doğu → Batı | 18 saniye |
| Güney → Kuzey | 12 saniye |
| **Ortalama** | **13,5 saniye** |

Bu simülasyonda toplam çarpışma uyarısı **0** olarak kaydedilmiştir. Dört ambulansın geçişinden sonra 25 saniyelik faz toparlama aşamalarının tamamlandığı terminal çıktısıyla doğrulanmıştır.

Geçiş süresi, ambulansın simülasyona ilk girişinden kavşak çıkış yoluna ulaşmasına kadar geçen süredir.

### Önceki Performans Karşılaştırmaları

Önceki sürüm üzerinde gerçekleştirilen karşılaştırmada:

| Sistem | Geçiş Süresi |
|---|---:|
| Önceliksiz kontrol | 48 saniye |
| Öncelikli kontrol | 18 saniye |

İlgili testte geçiş süresi **30 saniye (%62,5)** azalmıştır.

Farklı bir güncel senaryo karşılaştırmasında NORMAL trafik koşullarında **13 saniye**, KUYRUK koşullarında ise **20 saniye** geçiş süresi ölçülmüştür.

Bu sonuçlar farklı test düzenlemelerine ait olduğundan doğrudan aynı deneyin tekrarı olarak değerlendirilmemelidir.

## Projenin Kapsamı

Sistem SUMO simülasyon ortamında geliştirilmiş ve değerlendirilmiştir. Gerçek trafik kavşaklarında uygulanmamış olup elde edilen sonuçlar simülasyon koşullarıyla sınırlıdır.

## Proje Ekibi

- **Rojin ÇER** — 235260013
- **Zehra Asel PAKSOY** — 235260097
- **Su Nur ASLAN** — 225260019

## GitHub Deposu

https://github.com/zehraselpaksoy/ambulance-priority-intersection-control