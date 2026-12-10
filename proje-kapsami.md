# Öğrenci Mentorluk Eşleştirmesi — Proje Kapsamı

## 1. Amaç ve Kapsam Özeti
Bu proje, üniversite bünyesindeki mentorluk sürecini düzenlemek amacıyla C# ve .NET (Windows Forms) ile geliştirilen ve verilerini SQL Server veri tabanında saklayan masaüstü uygulamasıdır. Sistem; 3 öğretim elemanı (mentor) ve 15 öğrenciden (menti) oluşan örnek veri seti üzerinde kapasite ve tekil eşleştirme kurallarına uygun olarak mentor-öğrenci atamalarını yapmayı, görüşme/ilerleme sürecini takip etmeyi ve eşleştirmeleri sonlandırmayı hedefler.

## 2. Uygulama Kullanıcıları ve Roller
* **Mentorluk Koordinatörü / Program Sorumlusu:** Uygulamayı doğrudan kullanan ana kullanıcıdır; öğretmen ve öğrenci kayıtlarını yönetir, eşleştirme oluşturur, görüşme kayıtlarını işler ve eşleştirme durumlarını günceller.
* **Mentor (Öğretmen — 3 Kayıt):** Öğrencilere rehberlik eden öğretim elemanlarıdır; her birinin en fazla 5 aktif öğrenci kontenjanı bulunur.
* **Menti (Öğrenci — 15 Kayıt):** Mentorluk desteği alan öğrencilerdir; her öğrencinin aynı anda yalnızca 1 aktif mentor seçme/atanma hakkı vardır.

## 3. Ekranlar ve İş Akışı
* **Mentor ve Öğrenci Yönetim Ekranı:** 3 öğretmen ve 15 öğrenci kaydının eklenmesi, listelenmesi, güncellenmesi ve aktif/pasif durumlarının yönetilmesi; her öğretmenin mevcut aktif öğrenci sayısı ile kalan kontenjanının görüntülenmesi.
* **Eşleştirme Oluşturma ve Takip Ekranı:** Uygun mentor ve öğrencinin seçilerek eşleştirme kaydı açılması, aktif/tamamlanmış/iptal edilmiş eşleştirmelerin filtrelenmesi ve aranması.
* **Görüşme ve Tamamlama Ekranı:** Seçili aktif eşleştirmeye ait mentorluk görüşme notlarının/tarihlerinin kaydedilmesi ve süreci biten eşleştirmenin Tamamlandı (veya gerekli hâlde İptal Edildi) durumuna alınması.

**İşlemin Tamamlanma Ölçütü:** Seçilen öğretmen ve öğrenci için belirlenen kurallar (kapasite ve tek mentor kuralı) kontrol edilip onaylandığında, eşleştirme bilgisi veri tabanına kaydedildiğinde ve ekrandaki liste ile öğretmenin kalan kontenjan sayısı güncellendiğinde işlem tamamlanmış sayılır.

## 4. Somut İş Kuralları ve Örnek Senaryolar
* **Kural 1 — Öğretmen Başına Maksimum 5 Öğrenci Kapasitesi:** Bir öğretmenin aynı anda sahip olabileceği Aktif durumdaki öğrenci sayısı 5 ile sınırlıdır.
  * *Başarılı Örnek:* Aktif 4 öğrencisi bulunan Öğretmen-1'e 5. öğrenci atanır; sistem kaydı onaylar ve Öğretmen-1'in aktif kontenjanı 5/5 olarak güncellenir.
  * *Reddedilen Örnek:* Aktif 5 öğrencisi dolu olan Öğretmen-1'e 6. öğrenci atanmaya çalışılır; sistem kapasite uyarısı verir, işlemi reddeder ve veri tabanına kayıt eklemez.
* **Kural 2 — Öğrenci Başına Yalnızca 1 Aktif Mentor Hakkı:** Bir öğrencinin aynı anda en fazla 1 Aktif mentorluk eşleştirmesi bulunabilir; aktif eşleştirmesi süren öğrenci ikinci bir mentor seçemez.
  * *Başarılı Örnek:* Aktif mentoru bulunmayan Öğrenci-10 için Öğretmen-2 ile yeni eşleştirme açılır; kayıt Aktif olarak oluşturulur.
  * *Reddedilen Örnek:* Halihazırda Öğretmen-2 ile Aktif eşleştirmesi bulunan Öğrenci-10, Öğretmen-3 için de eşleştirme listesine eklenmek istenir; sistem öğrencinin mevcut aktif eşleştirmesi olduğunu bildirir ve ikinci kaydı engeller.
* **Kural 3 — Geçersiz Durum Geçişinin Engellenmesi:** Bir eşleştirme kaydı yalnızca Aktif durumdayken Tamamlandı veya İptal Edildi durumuna geçirilebilir; kapanmış bir eşleştirme üzerinde yeniden tamamlama ya da doğrudan tekrar aktifleştirme işlemi yapılamaz.
  * *Reddedilen Örnek:* Tamamlandı durumuna alınmış bir eşleştirme kaydı tekrar kapatılmaya veya yeniden aktif yapılmaya çalışılır; sınıf metodu mevcut durumu kontrol ederek işlemi reddeder.