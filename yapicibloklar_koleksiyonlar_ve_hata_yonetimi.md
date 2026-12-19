# 12–15) Yapıcı Bloklar, Değer/Referans Tipler, Koleksiyonlar ve Hata Yönetimi

Bu doküman; nesnelerin bellekte nasıl oluşturulduğunu ve taşındığını, verilerin koleksiyonlarda nasıl organize edildiğini ve çalışma zamanındaki hataların güvenli biçimde nasıl yönetildiğini özetler.

---

## 12. Yapıcı Bloklar, Değer ve Referans Tipler

* **Yapıcı Bloklar (Constructors / Initializers):** Bir sınıftan veya yapıdan nesne oluşturulurken ilk değer atamalarını ve zorunlu hazırlıkları yapan özel bloklardır. Nesnenin tutarsız bir başlangıç durumuyla oluşmasını engeller.
* **Değer Tipleri (Value Types):** Verinin kendisini doğrudan tutar (örneğin `int`, `bool`, `struct`). Atama yapıldığında veya fonksiyona gönderildiğinde **kopyası** oluşturulur; bir kopyada yapılan değişiklik diğerini etkilemez. Genellikle **Stack** bellekte tutulur.
* **Referans Tipleri (Reference Types):** Verinin bellekteki **adresini** tutar (örneğin `class`, nesne örnekleri). Atama yapıldığında aynı adrese işaret eden ikinci bir referans oluşur; bir üzerinden yapılan değişiklik diğerinden de görünür. Verinin kendisi genellikle **Heap** bellekte yer alır.

---

## 13. Koleksiyonlar

Birden fazla veriyi gruplayarak saklamayı, gezmeyi, eklemeyi ve silmeyi sağlayan temel veri yapılarıdır:

* **Diziler (Arrays):** Sabit boyutlu, ardışık bellek alanlarında tutulan aynı tipteki elemanların listesidir. İndeksle erişim çok hızlıdır.
* **Listeler (Lists / Dynamic Arrays):** Boyutu çalışma zamanında dinamik olarak büyüyüp küçülebilen sıralı yapılardır.
* **Kümeler (Sets):** Tekrarlayan elemanlara izin vermeyen, üyelik kontrolü (`içeriyor mu?`) hızlı olan yapılardır.

---

## 14. Koleksiyonlar (2)

İlk seviye koleksiyonların üzerine inşa edilen, erişim sırası veya eşleme mantığıyla öne çıkan yapılardır:

* **Sözlükler / Haritalar (Dictionaries / Maps / Hash Tables):** Veriyi `anahtar -> değer` (key-value) çiftleri halinde tutar; anahtar üzerinden ortalama $O(1)$ zamanda arama/erişim sağlar.
* **Kuyruklar (Queues - FIFO):** İlk giren ilk çıkar (*First-In, First-Out*) mantığıyla çalışır (istek sıralama, arka plan işleri).
* **Yığınlar (Stacks - LIFO):** Son giren ilk çıkar (*Last-In, First-Out*) mantığıyla çalışır (geri alma işlemleri, çağrı yığını / call stack).

---

## 15. Hata Yönetimi

Program çalışırken ortaya çıkan beklenmeyen durumların (ağ kopması, geçersiz girdi, `null` erişimi, dosya bulunamaması) uygulamayı çökertmeden yakalanması ve kontrollü biçimde işlenmesidir:

* **Try / Catch / Finally:** Riskli kod `try` içinde çalıştırılır; hata oluşursa `catch` ile yakalanıp anlamlı loglama veya kullanıcı mesajı üretilir; `finally` ise kaynak temizliği (dosya/bağlantı kapatma) için kullanılır.
* **Exceptions vs. Beklenen Hatalar:** Programatik/sistemik arızalar istisna (`exception`) olarak ele alınırken, doğrulama (validation) gibi beklenen durumlar açık dönüş tipleri veya durum kodlarıyla yönetilebilir.
* **Observability (Gözlemlenebilirlik):** Hataları yutup gizlemek yerine bağlam bilgisiyle (trace/request ID) loglamak, üretim ortamındaki arızaların kök nedenini bulmayı sağlar.