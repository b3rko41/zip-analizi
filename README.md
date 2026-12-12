# ZIP Arşiv Formatı Teknik Analizi (`Kastamonu Hakkında 1.zip`)

Bu çalışma, ZIP arşiv formatının iç yapısını, üst veri (metadata) yerleşimini, farklı dosya türlerindeki sıkıştırma davranışını ve formatın yapısal sınırlarını incelemek amacıyla hazırlanmıştır.

## İncelenen Arşiv Bilgileri

* **Dosya Adı:** `Kastamonu Hakkında 1.zip`
* **Toplam Boyut:** `53.661` bayt
* **Toplam Giriş Sayısı:** `6` kayıt (metin dosyaları, görseller ve alt dizin yolu içeren öğeler)

---

## 1. Arşiv Yapı Şeması

Arşiv içerisindeki kayıtlar ardışık olarak sıralanmış; alt dizin içerisindeki dosyalar ise `9/` önekiyle yol bilgisi üzerinden tutulmuştur.

```text
+-----------------------------------------------------------------------------+
| 1. Local File Headers + Dosya Verileri (6 Sıralı Kayıt)                     |
|    [1] Kastamonu Hakkında 1.txt           |  0 B    ->     2 B              |
|    [2] Kastamonu šniversitesi Hakknda.txt |  1536 B ->   695 B              |
|    [3] 9/Kastamonu Hakknda 2.txt           |  0 B    ->     0 B             |
|    [4] 9/Kastamonu šniversitesi.jpg       |  57970 B-> 44695 B              |
|    [5] CISCO.png                           |  7943 B ->  7419 B             |
|    [6] Kastamonu Hakknda 1.txt           |  6 B    ->     6 B               |
+-----------------------------------------------------------------------------+
| 2. Central Directory (6 girişin meta verileri ve dizin kayıtları)           |
+-----------------------------------------------------------------------------+
| 3. End of Central Directory Record - EOCD (Giriş sayısı ve dizin konumu)    |
+-----------------------------------------------------------------------------+
```
---
## 2. Kayıt Detayları

| Sıra | Arşiv İçi Yol / Dosya Adı | Orijinal Boyut (`Length`) | Sıkıştırılmış Boyut (`CompressedLength`) | Gözlem |
| :--- | :--- | :---: | :---: | :--- |
| 1 | `Kastamonu Hakkında 1.txt` | `0 B` | `2 B` | Boş dosya, başlık/paketleme ek yükü mevcut |
| 2 | `Kastamonu šniversitesi Hakknda.txt` | `1.536 B` | `695 B` | Yaklaşık `%55` sıkıştırma kazancı |
| 3 | `9/Kastamonu Hakknda 2.txt` | `0 B` | `0 B` | Alt dizin yolu (`9/`) ile boş kayıt |
| 4 | `9/Kastamonu šniversitesi.jpg` | `57.970 B` | `44.695 B` | Halihazırda sıkıştırılmış görsel (`~%23` azalma) |
| 5 | `CISCO.png` | `7.943 B` | `7.419 B` | Sıkıştırılmış PNG formatı (`~%6,6` azalma) |
| 6 | `Kastamonu Hakknda 1.txt` | `6 B` | `6 B` | Kısa içerik, boyut değişmeden saklanmış |

---

## 3. Değerlendirme ve Çıkarımlar

* **Dosya türüne göre sıkıştırma verimliliği:** Düz metin dosyasında (`1.536 B -> 695 B`) belirgin boyut azalması elde edilirken, zaten sıkıştırılmış yapıda olan `.jpg` (`57.970 B -> 44.695 B`) ve `.png` (`7.943 B -> 7.419 B`) dosyalarında kazanç sınırlı kalmıştır. `6 B` boyutundaki kısa giriş ise `6 B` olarak değişmeden saklanmıştır.
* **Üst veri (overhead) etkisi:** `0 B` boyutundaki bir girişin `2 B` olarak görünmesi, boş veya çok küçük dosyalarda başlık ve sıkıştırma akışı ek yükünün görünür hale geldiğini gösterir.
* **Klasör yolu ve merkezi dizin organizasyonu:** `9/` öneki, alt klasördeki dosyaların ayrı bir klasör nesnesi yerine yol adıyla birlikte kaydedildiğini gösterir. Kayıtların sıralı dizilimi ve sonunda yer alan **Central Directory + EOCD** yapısı ise arşivi okurken tüm veriyi baştan taramak yerine merkezi dizinden hızlı erişim imkânı sunar.
* **Karakter kodlaması ve kayıt tekilliği:** Dosya adlarındaki Türkçe karakterlerin bozuk (`š`) görünmesi kodlama uyuşmazlığına işaret eder; ayrıca `0 B` kayıtların ve benzer isimli (`Kastamonu Hakkında 1.txt` / `Kastamonu Hakknda 1.txt`) girişlerin bir arada bulunabilmesi, ZIP yapısının kayıtları katı isim veya içerik tekilliği kısıtlaması olmadan saklayabildiğini gösterir.
