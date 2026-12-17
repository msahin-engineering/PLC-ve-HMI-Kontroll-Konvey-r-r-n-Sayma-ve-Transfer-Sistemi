# PLC ve HMI Kontrollü Konveyör Ürün Sayma ve Transfer Sistemi

## 1. Proje Hakkında

Bu proje, endüstriyel üretim hatlarında gerçekleştirilen ürün transferi, ürün sayımı ve konveyör kontrolü işlemlerinin PLC ve HMI kullanılarak otomatikleştirilmesi amacıyla geliştirilmiştir.

Proje kapsamında Siemens S7-1200 PLC kullanılarak kontrol algoritması oluşturulmuş, WinCC ile operatör kontrol arayüzü tasarlanmış ve Factory I/O ortamında üç boyutlu üretim hattı simülasyonu gerçekleştirilmiştir.

Endüktif ve kapasitif sensörler kullanılarak metal ürünlerin ve toplam ürünlerin sayılması, belirlenen hedef ürün sayısına ulaşıldığında ise konveyörün otomatik olarak durdurulması sağlanmıştır.

## 2. Projenin Amacı

- Endüstriyel ürün transfer süreçlerinin otomatikleştirilmesi
- PLC ve HMI entegrasyonunun gerçekleştirilmesi
- Endüktif ve kapasitif sensörlerin otomasyon sistemlerinde kullanılması
- Metal ürünlerin ve toplam ürünlerin ayrı ayrı sayılması
- Operatör tarafından belirlenen hedef ürün sayısına göre üretim hattının kontrol edilmesi
- Gerçek zamanlı süreç takibi ve operatör kontrolünün sağlanması

## 3. Kullanılan Yazılım ve Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| Siemens S7-1200 CPU 1214C DC/DC/DC | PLC kontrol sistemi |
| TIA Portal | PLC programlama ve sistem yapılandırması |
| LAD (Ladder Diagram) | Kontrol algoritmasının geliştirilmesi |
| Siemens WinCC | HMI arayüz tasarımı |
| S7-PLCSIM | PLC programının simülasyonu |
| Factory I/O v2.5.10 | Üç boyutlu üretim hattı simülasyonu |
| Endüktif Sensör | Metal ürünlerin algılanması |
| Kapasitif Sensör | Toplam ürünlerin algılanması |

## 4. Sistemin Çalışma Senaryosu

1. Operatör, HMI ekranı üzerinden transfer edilmesi istenen ürün sayısını belirler.
2. START butonuna basılmasıyla konveyör sistemi çalışmaya başlar.
3. Factory I/O ortamındaki Emitter aracılığıyla ürünler konveyör üzerine bırakılır.
4. Endüktif sensör, metal ürünleri algılayarak metal ürün sayacını artırır.
5. Kapasitif sensör, metal ve metal olmayan ürünleri algılayarak toplam ürün sayacını artırır.
6. Algılanan ürün sayıları HMI ekranında gerçek zamanlı olarak görüntülenir.
7. Toplam ürün sayısı, operatör tarafından belirlenen hedef değere ulaştığında konveyör otomatik olarak durdurulur.
8. Operatör, STOP butonu ile sistemi manuel olarak durdurabilir.
9. RESET butonu ile metal ürün ve toplam ürün sayaçları sıfırlanabilir.

## 5. PLC Giriş ve Çıkış Adresleri

| Adres | Eleman | Görevi |
|---|---|---|
| %I0.0 | Endüktif Sensör | Metal ürün algılama |
| %I0.1 | Kapasitif Sensör | Toplam ürün algılama |
| %Q0.0 | Konveyör | Konveyör motorunun kontrolü |

## 6. PLC Bellek Adresleri

| Adres | Veri Tipi | Açıklama |
|---|---|---|
| %M5.0 | Bool | Endüktif sensör pozitif kenar belleği |
| %M5.1 | Bool | Kapasitif sensör pozitif kenar belleği |
| %M10.0 | Bool | HMI START butonu |
| %M10.1 | Bool | HMI STOP butonu |
| %M10.2 | Bool | Sistem çalışma belleği |
| %M10.3 | Bool | Otomatik durdurma belleği |
| %M10.4 | Bool | HMI RESET butonu |
| %MW20 | Int | Metal ürün sayısı |
| %MW22 | Int | Toplam ürün sayısı |
| %MW24 | Int | Hedef ürün sayısı |

## 7. PLC Programının Yapısı

PLC kontrol algoritması Ladder Diagram (LAD) programlama dili kullanılarak altı network üzerinden oluşturulmuştur.

| Network | İşlev |
|---|---|
| Network 1 | Factory I/O ve PLC simülasyonu için haberleşme bloğu |
| Network 2 | Sistem START/STOP kontrolü ve mühürleme devresi |
| Network 3 | Konveyör motorunun çalıştırılması |
| Network 4 | Endüktif ve kapasitif sensörlerle ürün sayımı |
| Network 5 | Hedef ürün sayısına ulaşıldığında sistemin durdurulması |
| Network 6 | Ürün sayaçlarının sıfırlanması |

### Kullanılan PLC Komutları ve Programlama Yöntemleri

- Normalde açık ve normalde kapalı kontaklar
- Mühürleme (Self-Holding) devresi
- Pozitif kenar algılama (Positive Edge Detection)
- INC (Increment) komutu
- MOVE komutu
- Büyük veya eşit (>=) karşılaştırma komutu
- Bool ve Int veri tipleri
- PLC giriş, çıkış ve bellek adresleme

Pozitif kenar algılama yöntemi kullanılarak sensörün önünde bulunan bir ürünün PLC tarama çevrimleri boyunca birden fazla kez sayılması önlenmiştir.

## 8. HMI Arayüz Tasarımı

Siemens WinCC kullanılarak operatörün üretim hattını kontrol edebileceği ve sistem durumunu takip edebileceği bir HMI ekranı tasarlanmıştır.

### HMI Fonksiyonları

- START butonu ile sistemi çalıştırma
- STOP butonu ile sistemi durdurma
- RESET butonu ile ürün sayaçlarını sıfırlama
- Hedef ürün sayısını operatör tarafından belirleme
- Metal ürün sayısını gerçek zamanlı görüntüleme
- Toplam ürün sayısını gerçek zamanlı görüntüleme
- Konveyör çalışma durumunu görsel olarak takip etme
- Dinamik durum göstergeleri ve durum metinleri

Konveyör çalışırken yeşil, durduğunda ise kırmızı durum göstergesi kullanılmaktadır. Ayrıca konveyörün çalışma durumu dinamik metinler aracılığıyla operatöre bildirilmektedir.

## 9. Proje Görselleri

### 9.1. PLC Programı – Sistem Kontrolü ve Ürün Sayma

Sistem mühürleme devresi, konveyör kontrolü, sensörlerden alınan sinyallerin işlenmesi ve pozitif kenar algılama yöntemiyle ürün sayımı.

![PLC Sistem Kontrolü](01%20-%20PLC%20Programı%20–%20Sistem%20Kontrolü%20ve%20Ürün%20Sayma.webp)

---

### 9.2. PLC Programı – Otomatik Durdurma ve Sayaç Sıfırlama

Toplam ürün sayısının hedef ürün sayısıyla karşılaştırılması, otomatik durdurma koşulunun oluşturulması ve MOVE komutu kullanılarak sayaçların sıfırlanması.

![Otomatik Durdurma ve Sayaç Sıfırlama](02%20-%20PLC%20Programı%20–%20Otomatik%20Durdurma%20ve%20Sayaç%20Sıfırlama.webp)

---

### 9.3. Sistem Simülasyonu – Kapasitif Sensör ile Ürün Sayma

Kapasitif sensör aracılığıyla toplam ürün sayısının artırılması ve PLC, HMI ve Factory I/O sistemleri arasındaki veri alışverişinin gözlemlenmesi.

![Kapasitif Sensör ile Ürün Sayma](03%20-%20Sistem%20Simülasyonu%20–%20Kapasitif%20Sensör%20ile%20Ürün%20Sayma.webp)

---

### 9.4. Sistem Simülasyonu – Endüktif Sensör ile Metal Ürün Sayma

Endüktif sensör aracılığıyla metal ürünlerin algılanması, metal ürün sayacının artırılması ve güncel sayaç değerlerinin HMI ekranına aktarılması.

![Endüktif Sensör ile Metal Ürün Sayma](04%20-%20Sistem%20Simülasyonu%20–%20Endüktif%20Sensör%20ile%20Metal%20Ürün%20Sayma.webp)

---

### 9.5. Sistem Simülasyonu – Hedef Ürün Sayısına Ulaşılması ve Otomatik Durdurma

Operatör tarafından belirlenen 20 ürünlük hedef değere ulaşıldığında konveyör otomatik olarak durdurulmuştur. HMI ekranında toplam 20 ürün ve 10 metal ürün bilgisi görüntülenmiştir.

![Hedef Ürün Sayısına Ulaşılması](05%20-%20Sistem%20Simülasyonu%20–%20Hedef%20Ürün%20Sayısına%20Ulaşılması%20ve%20Otomatik%20Durdurma.webp)

## 10. Proje Kapsamında Edinilen Teknik Kazanımlar

### PLC Programlama ve Kontrol Algoritmaları

- Siemens S7-1200 PLC mimarisi ve TIA Portal programlama ortamı üzerinde uygulamalı deneyim kazanılması.
- Ladder Diagram kullanılarak endüstriyel kontrol algoritmalarının geliştirilmesi.
- START/STOP ve mühürleme devrelerinin PLC ortamında oluşturulması.
- Pozitif kenar algılama yöntemiyle sensör sinyallerinin işlenmesi.
- INC, MOVE ve karşılaştırma komutlarının uygulamalı olarak kullanılması.
- PLC giriş, çıkış ve bellek adreslerinin yapılandırılması.
- Operatör tarafından değiştirilebilen hedef değerlere bağlı kontrol algoritmalarının geliştirilmesi.
- Otomatik durdurma ve sayaç sıfırlama işlemlerinin gerçekleştirilmesi.

### HMI Tasarımı ve Operatör Kontrolü

- Siemens WinCC ortamında endüstriyel operatör arayüzlerinin tasarlanması.
- PLC ve HMI arasındaki haberleşmenin ve tag bağlantılarının yapılandırılması.
- HMI üzerinden PLC bellek alanlarına veri yazılması ve veri okunması.
- Sayısal giriş ve çıkış alanlarının yapılandırılması.
- Operatör kontrol butonlarının ve buton olaylarının oluşturulması.
- Dinamik renk değişimleri ve durum metinlerinin kullanılması.
- Üretim verilerinin gerçek zamanlı olarak izlenmesi.
- Operatör dostu ve işlevsel kontrol ekranlarının geliştirilmesi.

### Endüstriyel Sensörler ve Saha Elemanları

- Endüktif ve kapasitif sensörlerin çalışma özelliklerinin uygulamalı olarak incelenmesi.
- Metal ve metal olmayan ürünlerin algılanması.
- Sensörlerin algılama mesafelerinin ve montaj konumlarının sistem performansına etkisinin değerlendirilmesi.
- Sensör sinyallerinin PLC dijital girişleri üzerinden işlenmesi.
- Konveyör tabanlı ürün transfer sistemlerinin kontrol edilmesi.

### Factory I/O ve Sistem Entegrasyonu

- Üç boyutlu endüstriyel üretim hattı simülasyonunun oluşturulması.
- Factory I/O ortamında sensör ve aktüatörlerin yapılandırılması.
- Emitter ve Remover elemanları kullanılarak ürün akışının oluşturulması.
- Factory I/O ve S7-PLCSIM arasındaki haberleşmenin gerçekleştirilmesi.
- PLC, HMI ve sanal üretim hattının eş zamanlı çalıştırılması.
- Fiziksel PLC donanımı kullanılmadan kontrol algoritmalarının simülasyon ortamında test edilmesi.

### Arıza Tespiti ve Problem Çözme

- PLC programının online izleme yöntemiyle analiz edilmesi.
- Sensör sinyallerinin ve PLC bellek değerlerinin gerçek zamanlı kontrol edilmesi.
- Sensör algılama problemlerinin incelenmesi ve konumlandırma koşullarının iyileştirilmesi.
- PLC, HMI ve Factory I/O arasındaki veri akışının doğrulanması.
- Sistem davranışlarının farklı çalışma koşullarında gözlemlenmesi.
- Endüstriyel otomasyon sistemlerinde sistematik arıza tespit yaklaşımının geliştirilmesi.

## 11. Proje Sonucu

Geliştirilen otomasyon sistemi ile konveyör kontrolü, metal ürün sayımı, toplam ürün sayımı ve hedef ürün adedine bağlı otomatik durdurma işlemleri simülasyon ortamında gerçekleştirilmiştir.

PLC, HMI ve Factory I/O entegrasyonu sayesinde üretim sürecinin gerçek zamanlı olarak kontrol edilmesi ve izlenmesi sağlanmıştır.

Gerçekleştirilen simülasyonda hedef ürün sayısı 20 olarak belirlenmiş, toplam ürün sayısı hedef değere ulaştığında konveyör otomatik olarak durdurulmuştur.

| Test Parametresi | Sonuç |
|---|---|
| Hedef ürün sayısı | 20 |
| Toplam algılanan ürün sayısı | 20 |
| Algılanan metal ürün sayısı | 10 |
| Konveyör durumu | Otomatik olarak durduruldu |

Bu proje, endüstriyel otomasyon, PLC programlama, HMI tasarımı, sensör uygulamaları ve sistem entegrasyonu alanlarındaki teorik bilgilerin uygulamalı bir otomasyon projesine dönüştürülmesi amacıyla geliştirilmiştir.

## 12. Geliştirici

**Mustafa Şahin**

Elektrik-Elektronik Mühendisi

İlgi Alanları: Endüstriyel Otomasyon, PLC Programlama, HMI, SCADA ve Elektriksel Kontrol Sistemleri.

---

**Anahtar Kelimeler:** Siemens, S7-1200, TIA Portal, PLC, HMI, WinCC, Factory I/O, PLCSIM, Ladder Diagram, Industrial Automation, Conveyor Control, Product Counting, Inductive Sensor, Capacitive Sensor.
