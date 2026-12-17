# PLC ve HMI Kontrollü Konveyör Ürün Sayma ve Transfer Sistemi

## 1. Proje Hakkında

Bu proje, endüstriyel üretim hatlarında ürün transferi, ürün sayımı ve konveyör kontrolü işlemlerinin otomatikleştirilmesi amacıyla geliştirilmiştir.

Siemens S7-1200 PLC kullanılarak kontrol algoritması oluşturulmuş, Siemens WinCC ile operatör kontrol arayüzü tasarlanmış ve Factory I/O ortamında üç boyutlu üretim hattı simülasyonu gerçekleştirilmiştir.

Endüktif ve kapasitif sensörler kullanılarak metal ürünlerin ve toplam ürünlerin ayrı ayrı sayılması, belirlenen hedef ürün sayısına ulaşıldığında konveyörün otomatik olarak durdurulması sağlanmıştır.

---

## 2. Projenin Amacı

- Endüstriyel ürün transfer süreçlerinin otomatikleştirilmesi.
- PLC, HMI ve Factory I/O entegrasyonunun gerçekleştirilmesi.
- Endüktif ve kapasitif sensörlerin uygulamalı olarak kullanılması.
- Metal ürünlerin ve toplam ürünlerin ayrı ayrı sayılması.
- Hedef ürün sayısına bağlı otomatik konveyör kontrolü.
- Üretim verilerinin gerçek zamanlı olarak izlenmesi.

---

## 3. Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| Siemens S7-1200 CPU 1214C DC/DC/DC | PLC kontrol sistemi |
| TIA Portal | PLC programlama |
| Ladder Diagram (LAD) | Kontrol algoritması geliştirme |
| Siemens WinCC | HMI arayüz tasarımı |
| S7-PLCSIM | PLC simülasyonu |
| Factory I/O v2.5.10 | Üretim hattı simülasyonu |
| Endüktif Sensör | Metal ürün algılama |
| Kapasitif Sensör | Toplam ürün algılama |
| Konveyör | Ürün transferi |
| Emitter | Ürün oluşturma |
| Remover | Ürünlerin sistemden çıkarılması |

---

## 4. Sistemin Çalışma Senaryosu

1. Operatör, HMI ekranı üzerinden transfer edilmesi istenen ürün sayısını belirler.
2. START butonuna basıldığında konveyör çalışmaya başlar.
3. Emitter aracılığıyla ürünler konveyör üzerine bırakılır.
4. Endüktif sensör metal ürünleri algılayarak metal ürün sayacını artırır.
5. Kapasitif sensör metal ve metal olmayan ürünleri algılayarak toplam ürün sayacını artırır.
6. Ürün sayıları HMI ekranında gerçek zamanlı olarak görüntülenir.
7. Toplam ürün sayısı hedef değere ulaştığında konveyör otomatik olarak durdurulur.
8. STOP butonu ile sistem manuel olarak durdurulabilir.
9. RESET butonu ile ürün sayaçları sıfırlanabilir.

---

## 5. PLC Giriş ve Çıkış Adresleri

| Adres | Eleman | Görevi |
|---|---|---|
| %I0.0 | Endüktif Sensör | Metal ürün algılama |
| %I0.1 | Kapasitif Sensör | Toplam ürün algılama |
| %Q0.0 | Konveyör | Konveyör kontrolü |

### PLC Bellek Adresleri

| Adres | Veri Tipi | Açıklama |
|---|---|---|
| %M5.0 | Bool | Endüktif sensör pozitif kenar belleği |
| %M5.1 | Bool | Kapasitif sensör pozitif kenar belleği |
| %M10.0 | Bool | HMI START butonu |
| %M10.1 | Bool | HMI STOP butonu |
| %M10.2 | Bool | Sistem çalışma belleği |
| %M10.3 | Bool | Otomatik durdurma koşulu |
| %M10.4 | Bool | HMI RESET butonu |
| %MW20 | Int | Metal ürün sayısı |
| %MW22 | Int | Toplam ürün sayısı |
| %MW24 | Int | Hedef ürün sayısı |

---

## 6. PLC Programının Yapısı

PLC kontrol algoritması Ladder Diagram (LAD) kullanılarak altı network üzerinden oluşturulmuştur.

| Network | İşlev |
|---|---|
| Network 1 | Factory I/O haberleşme bloğu |
| Network 2 | START/STOP kontrolü ve mühürleme devresi |
| Network 3 | Konveyörün çalıştırılması |
| Network 4 | Metal ve toplam ürün sayımı |
| Network 5 | Hedef ürün sayısına bağlı otomatik durdurma |
| Network 6 | Ürün sayaçlarının sıfırlanması |

### Kullanılan PLC Komutları

- Normalde açık kontak (NO)
- Normalde kapalı kontak (NC)
- Mühürleme devresi (Self-Holding)
- Pozitif kenar algılama (Positive Edge Detection)
- INC (Increment)
- MOVE
- Büyük veya eşit (>=) karşılaştırma komutu
- Bool ve Int veri tipleri

Pozitif kenar algılama yöntemi kullanılarak sensörün önünde bulunan bir ürünün PLC tarama çevrimleri boyunca birden fazla kez sayılması önlenmiştir.

---

## 7. HMI Arayüz Tasarımı

Siemens WinCC kullanılarak operatörün üretim hattını kontrol edebileceği, üretim verilerini takip edebileceği ve hedef ürün sayısını belirleyebileceği bir HMI arayüzü tasarlanmıştır.

### HMI Fonksiyonları

- START butonu ile sistemi çalıştırma.
- STOP butonu ile sistemi durdurma.
- RESET butonu ile sayaçları sıfırlama.
- Hedef ürün sayısını belirleme.
- Metal ürün sayısını görüntüleme.
- Toplam ürün sayısını görüntüleme.
- Konveyör çalışma durumunu takip etme.
- Dinamik renk ve durum metinleri ile operatörü bilgilendirme.

Konveyör çalışırken yeşil, durduğunda ise kırmızı durum göstergesi kullanılmaktadır.

---

## 8. Proje Görselleri

### 8.1. PLC Programı – Sistem Kontrolü ve Ürün Sayma

Sistem mühürleme devresi, konveyör kontrolü ve sensör sinyallerine bağlı ürün sayma algoritması.

<img src="./01%20%E2%80%93%20PLC%20Programı%20%E2%80%93%20Sistem%20Kontrolü%20ve%20Ürün%20Sayma.png" width="100%">

---

### 8.2. PLC Programı – Otomatik Durdurma ve Sayaç Sıfırlama

Hedef ürün sayısına bağlı otomatik durdurma ve MOVE komutu ile sayaçların sıfırlanması.

<img src="./02%20%E2%80%93%20PLC%20Programı%20%E2%80%93%20Otomatik%20Durdurma%20ve%20Sayaç%20Sıfırlama.png" width="100%">

---

### 8.3. Sistem Simülasyonu – Kapasitif Sensör ile Ürün Sayma

Kapasitif sensör ile toplam ürün sayısının artırılması ve HMI ekranında görüntülenmesi.

<img src="./03%20%E2%80%93%20Sistem%20Simülasyonu%20%E2%80%93%20Kapasitif%20Sensör%20ile%20Ürün%20Sayma.png" width="100%">

---

### 8.4. Sistem Simülasyonu – Endüktif Sensör ile Metal Ürün Sayma

Endüktif sensör ile metal ürünlerin algılanması ve metal ürün sayacının artırılması.

<img src="./04%20%E2%80%93%20Sistem%20Simülasyonu%20%E2%80%93%20Endüktif%20Sensör%20ile%20Metal%20Ürün%20Sayma.png" width="100%">

---

### 8.5. Sistem Simülasyonu – Hedef Ürün Sayısına Ulaşılması ve Otomatik Durdurma

Belirlenen 20 ürünlük hedefe ulaşıldığında konveyörün otomatik olarak durdurulması ve HMI ekranında sistem durumunun görüntülenmesi.

<img src="./05%20%E2%80%93%20Sistem%20Simülasyonu%20%E2%80%93%20Hedef%20Ürün%20Sayısına%20Ulaşılması%20ve%20Otomatik%20Durdurma.png" width="100%">

---

## 9. Proje Kapsamında Edinilen Teknik Kazanımlar

### 9.1. PLC Programlama

- Siemens S7-1200 PLC ve TIA Portal ortamında uygulamalı programlama deneyimi.
- Ladder Diagram kullanarak endüstriyel kontrol algoritmaları geliştirme.
- START/STOP ve mühürleme devreleri oluşturma.
- Pozitif kenar algılama yöntemiyle sensör sinyallerini işleme.
- INC ve MOVE komutlarını uygulamalı olarak kullanma.
- Karşılaştırma komutlarıyla koşula bağlı kontrol algoritmaları geliştirme.
- PLC giriş, çıkış ve bellek adreslerini yapılandırma.
- Ürün sayma ve sayaç sıfırlama algoritmaları geliştirme.
- Operatör tarafından değiştirilebilir hedef değerlere bağlı otomatik kontrol sağlama.

### 9.2. HMI Tasarımı ve Operatör Kontrolü

- Siemens WinCC ortamında endüstriyel HMI arayüzleri geliştirme.
- PLC ve HMI haberleşmesini yapılandırma.
- HMI tag oluşturma ve PLC adresleriyle ilişkilendirme.
- HMI üzerinden PLC bellek alanlarına veri yazma ve veri okuma.
- Operatör kontrol butonlarının olay ve fonksiyonlarını yapılandırma.
- Sayısal giriş ve çıkış alanlarını kullanma.
- Dinamik renk değişimleri ve durum göstergeleri oluşturma.
- PLC verilerine bağlı dinamik durum metinleri oluşturma.
- Üretim verilerinin gerçek zamanlı olarak izlenmesini sağlama.
- İşlevsel ve operatör dostu endüstriyel kontrol ekranları tasarlama.

### 9.3. Endüstriyel Sensör Uygulamaları

- Endüktif ve kapasitif sensörlerin çalışma özelliklerini uygulamalı olarak inceleme.
- Metal ve metal olmayan ürünlerin algılanması.
- Sensör algılama mesafelerinin değerlendirilmesi.
- Sensör konumlandırmasının ürün algılama üzerindeki etkisinin incelenmesi.
- Sensör sinyallerinin PLC dijital girişleri üzerinden işlenmesi.
- Sensör tabanlı ürün sayma algoritmaları geliştirme.

### 9.4. Factory I/O ve Endüstriyel Simülasyon

- Üç boyutlu endüstriyel üretim hattı tasarlama.
- Sanal sensör ve aktüatörleri yapılandırma.
- Emitter ve Remover kullanarak ürün akışı oluşturma.
- Konveyör tabanlı transfer sistemlerini kontrol etme.
- Factory I/O ve S7-PLCSIM haberleşmesini gerçekleştirme.
- Sanal saha elemanlarını PLC giriş ve çıkış adresleriyle eşleştirme.
- PLC, HMI ve Factory I/O sistemlerini eş zamanlı çalıştırma.
- Fiziksel donanım kullanılmadan otomasyon algoritmalarını test etme.

### 9.5. Sistem Entegrasyonu ve Arıza Tespiti

- PLC, HMI ve sanal üretim hattının bütünleşik bir sistem hâline getirilmesi.
- Sensör, kontrolör ve operatör arayüzü arasındaki veri akışının oluşturulması.
- TIA Portal online izleme araçlarının kullanılması.
- PLC giriş, çıkış ve bellek değerlerinin analiz edilmesi.
- Sensör algılama problemlerinin tespit edilmesi.
- Sensör konumlarının ve algılama koşullarının iyileştirilmesi.
- PLC ve HMI arasındaki veri alışverişinin kontrol edilmesi.
- Yazılımsal ve sanal saha kaynaklı problemlerin analiz edilmesi.
- Sistematik arıza tespit ve teknik problem çözme becerilerinin geliştirilmesi.

---

## 10. Simülasyon Sonuçları

| Test Parametresi | Sonuç |
|---|---|
| Hedef ürün sayısı | 20 |
| Toplam algılanan ürün sayısı | 20 |
| Algılanan metal ürün sayısı | 10 |
| Otomatik durdurma | Başarılı |
| Konveyör durumu | Duruyor |
| HMI veri görüntüleme | Başarılı |
| PLC ve Factory I/O entegrasyonu | Başarılı |

---

## 11. Proje Sonucu

Bu proje kapsamında endüstriyel bir ürün transfer hattının PLC tabanlı kontrol algoritması geliştirilmiş, HMI operatör arayüzü tasarlanmış ve Factory I/O ortamında sistem entegrasyonu gerçekleştirilmiştir.

Endüktif ve kapasitif sensörler kullanılarak ürün sayımı gerçekleştirilmiş, üretim verileri HMI ekranına aktarılmış ve hedef ürün sayısına ulaşıldığında konveyörün otomatik olarak durdurulması sağlanmıştır.

Proje ile PLC programlama, HMI tasarımı, endüstriyel sensör uygulamaları, sistem entegrasyonu ve teknik problem çözme alanlarında uygulamalı deneyim kazanılmıştır.

Tüm uygulama ve test işlemleri simülasyon ortamında gerçekleştirilmiştir.

---

## 12. Geliştirici

**Mustafa Şahin**

Elektrik-Elektronik Mühendisi

### Teknik İlgi Alanları

- Endüstriyel Otomasyon
- PLC Programlama
- HMI ve SCADA Sistemleri
- Elektriksel Kontrol Sistemleri
- Endüstriyel Sensörler
- Sistem Entegrasyonu

---

**Anahtar Kelimeler:** Siemens, S7-1200, TIA Portal, PLC, HMI, WinCC, Factory I/O, PLCSIM, Ladder Diagram, Industrial Automation, Conveyor Control, Product Counting.
