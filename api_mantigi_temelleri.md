 API Mantığı (REST & JSON Temelleri)

   Modern yazılımlarda uygulamalar tek başına çalışmaz; mobil uygulamalar, web arayüzleri, veritabanları ve dış servisler birbiriyle sürekli veri alışverişi yapar. 
    API (Application Programming Interface), farklı yazılımların birbirleriyle standart kurallar üzerinden konuşmasını sağlayan arayüzdür.

 1. API Nedir, Neden Var?
    API, bir sistemin sunduğu işlevleri ve verileri dış dünyaya güvenli ve düzenli biçimde açan "garson" veya "priz" gibidir. Arka plandaki karmaşık işleyişi (veritabanı sorguları, iş mantığı vb.) gizleyerek yalnızca gerekli isteği alıp yanıt döndürür.
     
        Modülerlik ve Ayrışma: Arayüz (Frontend) ile arka plan (Backend) birbirinden bağımsız geliştirilebilir; aynı API'yi hem web sitesi hem de mobil uygulama kullanabilir.

        Yeniden Kullanılabilirlik: Ödeme alma, harita gösterme veya kimlik doğrulama gibi özellikler sıfırdan yazılmak yerine hazır API'ler üzerinden entegre edilir.

        Güvenlik ve Kontrol: Veritabanına doğrudan erişim vermek yerine, hangi verinin kim tarafından nasıl okunup değiştirileceği API katmanında denetlenir

2. HTTP Metotları: GET – POST – PUT – DELETE
    REST (Representational State Transfer) mimarisinde kaynaklar (kullanıcılar, ürünler, notlar vb.) üzerinde yapılacak işlemler HTTP metotlarıyla ifade edilir:

        GET: Kaynaktan veri okumak / listelemek için kullanılır. Sistemdeki veriyi değiştirmez (Örn: tüm kullanıcıları veya tek bir kullanıcıyı getirme).

        POST: Sunucuda yeni bir kaynak oluşturmak için kullanılır (Örn: yeni kullanıcı kaydı yapma, yeni gönderi ekleme).

        PUT: Var olan bir kaynağı tamamen güncellemek için kullanılır (Örn: mevcut kullanıcının bilgilerini güncelleme). (Kısmi güncellemelerde PATCH metodu da sıkça kullanılır.)

        DELETE: Var olan bir kaynağı silmek için kullanılır (Örn: bir hesabı veya kaydı silme).

3. JSON Yapısı
    JSON (JavaScript Object Notation), istemci ve sunucu arasında veri taşımak için en yaygın kullanılan, insan tarafından kolay okunabilen hafif metin formatıdır. Anahtar-Değer (key: value) çiftleri üzerine kuruludur.

        Nesne (Object): Süslü parantez { } ile gösterilir.

        Dizi (Array): Köşeli parantez [ ] ile gösterilir.

        Desteklenen Tipler: Metin (string), sayı (number), mantıksal (true/false), dizi (array), iç içe nesne (object) ve null.

4. Basit Bir Endpoint Nasıl Tasarlanır?
    Endpoint, API'nin erişilebilir olduğu spesifik URL adresidir. İyi bir REST endpoint tasarımında temel prensip, adreslerde fiil yerine isim (çoğul kaynak adı) kullanmak ve işlemi HTTP metoduyla belirtmektir.

        Koleksiyon (Tüm kayıtlar): GET /api/v1/notes → Tüm notları getirir.

        Yeni kayıt ekleme: POST /api/v1/notes → Gövdedeki (body) JSON verisiyle yeni not oluşturur.

        Tekil kayıt okuma: GET /api/v1/notes/42 → 42 ID'li notu getirir.

        Tekil kayıt güncelleme: PUT /api/v1/notes/42 → 42 ID'li notu günceller.

        Tekil kayıt silme: DELETE /api/v1/notes/42 → 42 ID'li notu siler.

        Tasarım İpuçları: /api/v1/ gibi bir versiyon ön eki eklemek geriye dönük uyumluluğu korur; sorgu parametreleri (?category=cs&limit=10) ise filtreleme ve sayfalama için idealdir.