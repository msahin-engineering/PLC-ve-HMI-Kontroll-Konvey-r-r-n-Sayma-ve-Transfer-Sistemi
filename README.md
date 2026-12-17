# PLC ve HMI Kontrollü Konveyör Ürün Sayma ve Transfer Sistemi

## 1. Proje Hakkında

Bu proje, endüstriyel üretim hatlarında ürün transferi, ürün sayımı ve konveyör kontrolü işlemlerinin otomatikleştirilmesi amacıyla geliştirilmiştir.

Siemens S7-1200 PLC kullanılarak kontrol algoritması oluşturulmuş, Siemens WinCC ile operatör kontrol arayüzü tasarlanmış ve Factory I/O ortamında üç boyutlu üretim hattı simülasyonu gerçekleştirilmiştir.

Endüktif ve kapasitif sensörler kullanılarak metal ürünlerin ve toplam ürünlerin ayrı ayrı sayılması, belirlenen hedef ürün sayısına ulaşıldığında ise konveyörün otomatik olarak durdurulması sağlanmıştır.

---

## 2. Projenin Amacı

- Endüstriyel ürün transfer süreçlerinin otomatikleştirilmesi.
- PLC, HMI ve Factory I/O entegrasyonunun gerçekleştirilmesi.
- Endüktif ve kapasitif sensörlerin uygulamalı olarak kullanılması.
- Metal ürünlerin ve toplam ürünlerin ayrı ayrı sayılması.
- Operatör tarafından belirlenen hedef ürün sayısına göre konveyörün kontrol edilmesi.
- Üretim verilerinin gerçek zamanlı olarak izlenmesi.
- Otomatik ve manuel sistem kontrolünün gerçekleştirilmesi.

---

## 3. Kullanılan Yazılım ve Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| Siemens S7-1200 CPU 1214C DC/DC/DC | PLC kontrol sistemi |
| TIA Portal | PLC programlama |
| Ladder Diagram (LAD) | Kontrol algoritmasının geliştirilmesi |
| Siemens WinCC | HMI arayüz tasarımı |
| S7-PLCSIM | PLC simülasyonu |
| Factory I/O v2.5.10 | Üç boyutlu üretim hattı simülasyonu |
| Endüktif Sensör | Metal ürünlerin algılanması |
| Kapasitif Sensör | Toplam ürünlerin algılanması |
| Konveyör | Ürün transferi |
| Emitter | Ürün oluşturma |
| Remover | Ürünlerin sistemden çıkarılması |

---

## 4. Sistemin Çalışma Senaryosu

1. Operatör, HMI ekranı üzerinden transfer edilmesi istenen ürün sayısını belirler.
2. START butonuna basılmasıyla konveyör çalışmaya başlar.
3. Emitter aracılığıyla ürünler konveyör üzerine bırakılır.
4. Endüktif sensör, metal ürünleri algılayarak metal ürün sayacını artırır.
5. Kapasitif sensör, metal ve metal olmayan ürünleri algılayarak toplam ürün sayacını artırır.
6. Algılanan ürün sayıları HMI ekranında gerçek zamanlı olarak görüntülenir.
7. Toplam ürün sayısı, belirlenen hedef ürün sayısına ulaştığında konveyör otomatik olarak durdurulur.
8. STOP butonu ile sistem manuel olarak durdurulabilir.
9. RESET butonu ile metal ürün ve toplam ürün sayaçları sıfırlanabilir.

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
| %M5.0 | Bool | Endüktif sensör kenar belleği |
| %M5.1 | Bool | Kapasitif sensör kenar belleği |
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

PLC kontrol algoritması Ladder Diagram (LAD) programlama dili kullanılarak altı network üzerinden oluşturulmuştur.

| Network | İşlev |
|---|---|
| Network 1 | Factory I/O ve PLC simülasyonu için haberleşme bloğu |
| Network 2 | Sistem START/STOP kontrolü ve mühürleme devresi |
| Network 3 | Konveyörün çalıştırılması |
| Network 4 | Metal ve toplam ürünlerin sayılması |
| Network 5 | Hedef ürün sayısına ulaşıldığında otomatik durdurma |
| Network 6 | Ürün sayaçlarının sıfırlanması |

### Kullanılan PLC Komutları ve Programlama Yöntemleri

- Normalde açık kontak (NO)
- Normalde kapalı kontak (NC)
- Mühürleme devresi (Self-Holding)
- Pozitif kenar algılama (Positive Edge Detection)
- INC (Increment) komutu
- MOVE komutu
- Büyük veya eşit (>=) karşılaştırma komutu
- Bool ve Int veri tipleri
- Dijital giriş ve çıkış adresleme
- PLC bellek alanlarının kullanılması

Pozitif kenar algılama yöntemi sayesinde sensörün önünde bulunan bir ürünün PLC tarama çevrimleri boyunca sürekli olarak sayılması önlenmiştir.

---

## 7. HMI Arayüz Tasarımı

Siemens WinCC kullanılarak operatörün üretim hattını kontrol edebileceği, üretim verilerini takip edebileceği ve hedef ürün sayısını belirleyebileceği bir HMI arayüzü tasarlanmıştır.

### HMI Fonksiyonları

| Fonksiyon | Açıklama |
|---|---|
| START | Konveyör sistemini çalıştırır. |
| STOP | Konveyör sistemini durdurur. |
| RESET | Ürün sayaçlarını sıfırlar. |
| Hedef Ürün Sayısı | Operatör tarafından belirlenen transfer miktarıdır. |
| Metal Ürün Sayısı | Algılanan metal ürünlerin sayısını gösterir. |
| Toplam Ürün Sayısı | Algılanan tüm ürünlerin sayısını gösterir. |
| Durum Göstergesi | Konveyörün çalışma durumunu gösterir. |
| Dinamik Durum Metni | Konveyörün çalıştığını veya durduğunu bildirir. |

Konveyör çalışırken yeşil, durduğunda ise kırmızı durum göstergesi kullanılmaktadır. Sistem durumu dinamik metinler aracılığıyla operatöre bildirilmektedir.

---

## 8. Proje Görselleri

### 8.1. PLC Programı – Sistem Kontrolü ve Ürün Sayma

Sistem mühürleme devresi, konveyör kontrolü, sensör sinyallerinin işlenmesi ve pozitif kenar algılama yöntemiyle ürün sayma işlemleri.

![PLC Sistem Kontrolü](./01-PLC-Kontrol.webp)

---

### 8.2. PLC Programı – Otomatik Durdurma ve Sayaç Sıfırlama

Hedef ürün sayısına ulaşıldığında sistemin otomatik olarak durdurulması ve MOVE komutu kullanılarak sayaçların sıfırlanması.

![PLC Otomatik Durdurma ve Reset](./02-PLC-Durdurma-Reset.webp)

---

### 8.3. HMI ve Factory I/O – Kapasitif Sensör ile Ürün Sayma

Kapasitif sensör ile ürünlerin algılanması, toplam ürün sayacının artırılması ve sayaç bilgilerinin HMI ekranında görüntülenmesi.

![Kapasitif Sensör Uygulaması](./03-Kapasitif-Sensör.webp)

---

### 8.4. HMI ve Factory I/O – Endüktif Sensör ile Metal Ürün Sayma

Endüktif sensör ile metal ürünlerin algılanması, metal ürün sayacının artırılması ve PLC, HMI ve Factory I/O sistemlerinin eş zamanlı çalışması.

![Endüktif Sensör Uygulaması](./04-Endüktif-Sensör.webp)

---

### 8.5. HMI ve Factory I/O – Hedef Ürün Sayısına Ulaşılması ve Otomatik Durdurma

Operatör tarafından belirlenen 20 ürünlük hedef değere ulaşıldığında konveyör otomatik olarak durdurulmuştur. HMI ekranında toplam 20 ürün ve 10 metal ürün bilgisi görüntülenmiştir.

![Otomatik Durdurma Uygulaması](./05-Otomatik-Durdurma.webp)

---

## 9. Proje Kapsamında Edinilen Teknik Kazanımlar

### 9.1. PLC Programlama ve Kontrol Algoritmaları

- Siemens S7-1200 PLC ve TIA Portal ortamında uygulamalı programlama deneyimi.
- Ladder Diagram kullanarak endüstriyel kontrol algoritmaları geliştirme.
- START/STOP ve mühürleme devreleri oluşturma.
- Pozitif kenar algılama yöntemiyle dijital sensör sinyallerini işleme.
- Sensör sinyallerine bağlı ürün sayma algoritmaları geliştirme.
- INC, MOVE ve karşılaştırma komutlarını uygulamalı olarak kullanma.
- Bool ve Int veri tipleriyle çalışma.
- PLC giriş, çıkış ve bellek adreslerini yapılandırma.
- Operatör tarafından değiştirilebilen hedef değerlere bağlı kontrol algoritmaları geliştirme.
- Koşula bağlı otomatik durdurma ve sayaç sıfırlama işlemlerini gerçekleştirme.

### 9.2. HMI Tasarımı ve Operatör Arayüzü Geliştirme

- Siemens WinCC ortamında endüstriyel HMI ekranları tasarlama.
- PLC ve HMI arasındaki haberleşmeyi yapılandırma.
- HMI tag oluşturma ve PLC adresleriyle ilişkilendirme.
- HMI üzerinden PLC bellek alanlarına veri yazma ve veri okuma.
- START, STOP ve RESET butonlarının olay ve fonksiyonlarını yapılandırma.
- Sayısal giriş ve çıkış alanlarını oluşturma.
- Operatör tarafından değiştirilebilir hedef değerler oluşturma.
- Dinamik renk değişimleri ve durum göstergeleri tasarlama.
- PLC verilerine bağlı dinamik durum metinleri oluşturma.
- Üretim verilerini gerçek zamanlı olarak görüntüleme.
- Endüstriyel süreçlere uygun, işlevsel ve kullanıcı dostu operatör arayüzleri geliştirme.

### 9.3. Endüstriyel Sensörler ve Saha Elemanları

- Endüktif ve kapasitif sensörlerin çalışma özelliklerini uygulamalı olarak inceleme.
- Metal ve metal olmayan ürünlerin algılanmasında kullanılan sensörleri değerlendirme.
- Sensörlerin algılama mesafelerinin sistem performansına etkisini inceleme.
- Sensör konumlandırma ve ürün algılama koşullarını iyileştirme.
- Dijital sensör sinyallerini PLC girişleri üzerinden işleme.
- Sensör verilerine bağlı otomatik kontrol algoritmaları oluşturma.
- Konveyör tabanlı ürün transfer sistemlerinin çalışma prensiplerini uygulamalı olarak inceleme.

### 9.4. Factory I/O ve Endüstriyel Simülasyon

- Factory I/O ortamında üç boyutlu üretim hattı oluşturma.
- Sensör ve aktüatörlerin sanal üretim hattına yerleştirilmesi ve yapılandırılması.
- Emitter ve Remover elemanlarıyla ürün akışı oluşturma.
- Factory I/O ile Siemens S7-PLCSIM haberleşmesini yapılandırma.
- Sanal saha elemanlarını PLC giriş ve çıkış adresleriyle eşleştirme.
- PLC, HMI ve Factory I/O sistemlerini eş zamanlı çalıştırma.
- Fiziksel PLC donanımı kullanılmadan otomasyon algoritmalarını test etme.
- Endüstriyel üretim süreçlerini sanal ortamda modelleme ve izleme.

### 9.5. Sistem Entegrasyonu ve Uygulama Geliştirme

- PLC kontrol algoritması, HMI arayüzü ve sanal üretim hattını bütünleşik bir sistem hâline getirme.
- Üretim hattının operatör tarafından belirlenen hedeflere göre kontrol edilmesi.
- Sensör, kontrolör ve operatör arayüzü arasındaki veri akışını oluşturma.
- Üretim verilerinin gerçek zamanlı olarak izlenmesi ve değerlendirilmesi.
- Manuel ve otomatik durdurma fonksiyonlarının aynı kontrol algoritmasında uygulanması.
- Ürün sayma ve transfer süreçlerine yönelik otomasyon uygulaması geliştirme.
- Kontrol algoritmasının simülasyon ortamında doğrulanması.

### 9.6. Arıza Tespiti ve Teknik Problem Çözme

- TIA Portal online izleme araçlarını kullanma.
- PLC giriş, çıkış ve bellek değerlerini gerçek zamanlı olarak analiz etme.
- Sensör algılama problemlerinin nedenlerini araştırma.
- Sensör konumu ve algılama mesafesine bağlı problemlerin incelenmesi.
- PLC ve HMI arasındaki veri alışverişini kontrol etme.
- Factory I/O giriş ve çıkış sinyallerini analiz etme.
- Otomasyon sistemlerinde yazılımsal ve sanal saha kaynaklı problemlerin birbirinden ayrılması.
- Sistematik arıza tespit ve teknik problem çözme becerilerinin geliştirilmesi.

---

## 10. Simülasyon Sonuçları

Gerçekleştirilen simülasyonda hedef ürün sayısı 20 olarak belirlenmiştir. Toplam ürün sayısı hedef değere ulaştığında konveyör otomatik olarak durdurulmuştur.

| Test Parametresi | Sonuç |
|---|---|
| Hedef ürün sayısı | 20 |
| Toplam algılanan ürün sayısı | 20 |
| Algılanan metal ürün sayısı | 10 |
| Algılanan metal olmayan ürün sayısı | 10 |
| Otomatik durdurma | Gerçekleşti |
| Konveyör durumu | Duruyor |
| HMI veri görüntüleme | Başarılı |
| PLC ve Factory I/O entegrasyonu | Başarılı |

---

## 11. Proje Sonucu

Bu proje kapsamında endüstriyel bir ürün transfer hattının PLC tabanlı kontrol algoritması geliştirilmiş, HMI operatör arayüzü tasarlanmış ve Factory I/O ortamında sistem entegrasyonu gerçekleştirilmiştir.

Endüktif ve kapasitif sensörler aracılığıyla ürün sayımı yapılmış, üretim verileri HMI ekranına aktarılmış ve operatör tarafından belirlenen hedef ürün sayısına ulaşıldığında konveyörün otomatik olarak durdurulması sağlanmıştır.

Proje, endüstriyel otomasyon, PLC programlama, HMI tasarımı, sensör uygulamaları, sistem entegrasyonu ve teknik problem çözme alanlarındaki teorik bilgilerin uygulamalı bir otomasyon sistemine dönüştürülmesini sağlamıştır.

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

### Anahtar Kelimeler

`Siemens` `S7-1200` `TIA Portal` `PLC` `HMI` `WinCC` `Factory I/O` `PLCSIM` `Ladder Diagram` `Industrial Automation` `Conveyor Control` `Product Counting` `Inductive Sensor` `Capacitive Sensor`

