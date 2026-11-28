# 9) Veritabanı Mantığı (SQL Temelleri)

Modern yazılımların büyük çoğunluğu, ürettikleri ve tükettikleri verileri kalıcı, düzenli ve güvenli bir şekilde saklamak zorundadır. Veritabanları, bu verilerin yapılandırılmasını, hızlıca sorgulanmasını ve bütünlüğünün korunmasını sağlayan temel sistemlerdir.

---

## 1. Relational Database (İlişkisel Veritabanı) Nedir?

**İlişkisel Veritabanı (RDBMS)**, verileri satırlar (kayıtlar) ve sütunlardan (alanlar) oluşan **tablolar** halinde saklayan ve bu tablolar arasında mantıksal ilişkiler kuran veritabanı modelidir.

* **Yapısal Düzen (Schema):** Her tablonun önceden tanımlanmış kesin bir şeması ve veri tipleri (tam sayı, metin, tarih vb.) vardır.
* **Veri Tekrarını Önleme (Normalizasyon):** Aynı veriyi birden fazla yerde tutmak yerine, veriler ayrı tablolara bölünür ve anahtarlar aracılığıyla birbirine bağlanır.
* **Popüler Örnekler:** PostgreSQL, MySQL, Microsoft SQL Server, Oracle, SQLite.

---

## 2. Primary Key ve Foreign Key

Tabloların kendi içindeki düzenini ve birbirleriyle olan bağlantılarını sağlayan iki temel anahtar kavramı vardır:

### Primary Key (Birincil Anahtar)
Bir tablodaki her bir satırı (kaydı) **benzersiz (unique)** olarak tanımlayan sütun veya sütun grubudur.
* Boş (`NULL`) değer alamaz ve tablo içinde aynı değerden iki tane bulunamaz.
* *Örnek:* Bir `Kullanicilar` tablosundaki `kullanici_id` sütunu.

### Foreign Key (Yabancı / İkincil Anahtar)
Bir tablodaki bir sütunun, başka bir tablodaki **Primary Key**'e referans vermesidir. İki tablo arasındaki ilişkiyi kuran köprüdür.
* Veri bütünlüğünü korur; örneğin var olmayan bir kullanıcıya ait sipariş kaydı oluşturulmasını engeller.
* *Örnek:* `Siparisler` tablosundaki `kullanici_id` sütunu, `Kullanicilar` tablosundaki `kullanici_id` alanına bağlanır.

---

## 3. Temel SQL Komutları: SELECT – JOIN – GROUP BY

**SQL (Structured Query Language)**, ilişkisel veritabanlarıyla iletişim kurmak ve verileri yönetmek için kullanılan standart sorgu dilidir.

### SELECT
Veritabanındaki bir veya birden fazla tablodan istenen verileri **okumak ve getirmek** için kullanılır.
```sql
SELECT ad, email FROM Kullanicilar WHERE aktif = true;
```

### JOIN
Aralarında ilişki (Foreign Key) bulunan iki veya daha fazla tabloyu ortak sütunları üzerinden **birleştirerek** tek bir sonuç kümesi halinde getirmeyi sağlar.
* **INNER JOIN:** Sadece her iki tabloda da eşleşen kayıtları getirir.
* **LEFT JOIN:** Sol tablodaki tüm kayıtları ve sağ tablodan eşleşenleri getirir.
```sql
SELECT Kullanicilar.ad, Siparisler.tutar
FROM Kullanicilar
INNER JOIN Siparisler ON Kullanicilar.kullanici_id = Siparisler.kullanici_id;
```

### GROUP BY
Belirli bir sütundaki aynı değerlere sahip satırları **gruplayarak** üzerinde toplama (`SUM`), sayma (`COUNT`), ortalama alma (`AVG`) gibi özet hesaplamalar yapmayı sağlar.
```sql
SELECT sehir, COUNT(*) AS kullanici_sayisi
FROM Kullanicilar
GROUP BY sehir;
```

---

## 4. Index (İndeks) Ne İşe Yarar?

**Index**, veritabanı tablolarında arama ve filtreleme (`WHERE`, `JOIN`) işlemlerini dramatik biçimde hızlandıran özel bir veri yapısıdır (genellikle B-Tree yapısındadır).

* **Çalışma Mantığı:** Kalın bir kitabın arkasındaki "kavram dizini" gibi düşünebilirsiniz. Aradığınız kelimeyi bulmak için kitabın tüm sayfalarını baştan sona okumak (Full Table Scan) yerine, dizinden sayfa numarasını bulup doğrudan o sayfaya gidersiniz.
* **Avantajı:** Okuma (`SELECT`) sorgularının performansını katlarca artırır.
* **Maliyeti:** Her indeks diskte ek alan kaplar ve tabloya yeni veri ekleme (`INSERT`), güncelleme (`UPDATE`) veya silme (`DELETE`) işlemlerinde indeksin de güncellenmesi gerektiği için yazma işlemlerini bir miktar yavaşlatabilir. Bu nedenle yalnızca sık sorgulanan sütunlara eklenmelidir.

---

## Kazanç: Yazılımcıya Ne Katar?
SQL ve ilişkisel veritabanı mantığını bilmek; verilerini tutarlı ve ölçeklenebilir bir mimaride modelleyebilmeni, karmaşık iş kurallarını tek bir sorguda verimli şekilde çözebilmeni ve milyonlarca satırlık verilerde yaşanan performans darboğazlarını doğru indeksleme stratejileriyle giderebilmeni sağlar.