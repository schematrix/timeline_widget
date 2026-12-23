# İş Çizelgesi

iPhone ana ekranı için bir zaman çizgisi widget'ı. Google Sheets tablosuna yazdığın işleri, kıvrılarak geleceğe uzanan tek bir çizginin üstünde gösterir.

Claude uygulamasının içinde çalışır. Tek başına bir uygulama değildir.

İşleri liste halinde değil, zaman içinde nerede durduklarına göre görmek için yapıldı. Çizginin solunda geçmiş, sağında ve aşağısında gelecek var, kırmızı nokta bugün. Yaklaşan bir işi, bir ödemeyi ya da bir bayramı tek bakışta görürsün. İşleri widget'tan değil tablodan yönetirsin, widget yalnızca okur.

## Görünüm

Büyük boy

<img src="gorseller/buyuk.png" width="340" alt="Büyük boy widget">

Orta boy

<img src="gorseller/orta.png" width="340" alt="Orta boy widget">

Küçük boy ve çok büyük boy

<img src="gorseller/kucuk.png" width="165" alt="Küçük boy widget"> <img src="gorseller/cok-buyuk.png" width="340" alt="Çok büyük boy widget">

Görseller önizlemeden alındı, içlerindeki işler örnektir.

## Ne yapar

- Her iş çizgide bir nokta. Geçmiş şeftali, gelecek açık mavi, bugün kırmızı.
- Aynı güne düşen işler tek noktanın altında madde madde yazar.
- Oklarla 6 ay geriye ve 6 ay ileriye gidersin, hedef düğmesi bugüne döndürür.
- Her hafta, her ay ya da her yıl tekrarlayan işleri tek satırdan kendisi çoğaltır.
- Türkiye'nin resmi ve dini bayramlarını küçük resimlerle gösterir (yılbaşında çam, Ramazan Bayramı'nda şeker, Kurban Bayramı'nda koyun, milli bayramlarda bayrak).
- Tarihi olmayan işlerin sayısını sol üstte noktalı bir halkayla gösterir.
- Widget'a dokununca tablo açılır.

## Gerekenler

- iPhone ya da iPad, iOS 26.4 veya üstü
- En yeni Claude uygulaması ve bir Claude hesabı
- Bir Google hesabı
- Claude'da Google Sheets ve Google Drive bağlantısı

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `widget.js` | Widget'ın kodu |
| `widget.json` | Widget'ın ayarları ve izinleri |
| `sablon.csv` | Tablonun boş şablonu |
| `gorseller/` | Bu sayfadaki görseller |

## Kurulum

Bütün kurulumu Claude'a yaptırırsın. Kendin kod yazmazsın.

1. Bu üç dosyayı indir.
2. Claude'da Google Sheets ve Google Drive bağlantılarını aç.
3. Claude'da yeni bir sohbet başlat, üç dosyayı ekle ve aşağıdaki metni yapıştır.

```
Ekteki dosyalarla bana bir iPhone ana ekran widget'ı kur.

1. Google Drive'ımda "İş Çizelgesi" adında bir Google Sheets tablosu oluştur.
   Sayfanın adı "İşler" olsun. İçeriği ekteki sablon.csv ile aynı olsun.
   Sütunlar sırasıyla Tarih, İş, Tekrar, Not.
   Tarih sütunu gün.ay.yıl biçiminde tarih olsun (örnek 05.01.2027).
   Tekrar sütununa açılır liste koy. Seçenekler şunlar olsun.
   Tek sefer, Her hafta, Her ay, Her yıl.
2. widget.js içindeki TABLO_KIMLIGINI_BURAYA_YAZ yazısını bu yeni tablonun
   kimliğiyle değiştir. Kodda başka hiçbir şeyi değiştirme.
3. widget.js ve widget.json dosyalarını iPhone widget'ı olarak kur.
   Görünüşünü ve davranışını değiştirme, olduğu gibi kur.
```

4. Claude widget'ı hazırlayınca sohbeti iPhone'daki Claude uygulamasında aç.
5. Widget kartına dokun. İncele ya da İzin Ver çıkarsa dokun.
6. Ana ekranda boş bir yere basılı tut, Düzenle, Widget Ekle, Claude, "Widgets" öğesini ekle.
7. Eklediğin widget'a basılı tut, Widget'ı Düzenle, "İş Çizelgesi" seç.

## Kullanım

Widget'a dokunmana gerek yok, her şeyi tablodan yaparsın.

- **Tarih** Hücreye çift tıkla, takvimden seç. Boş bırakırsan iş "tarih bekleyenler"e girer.
- **İş** Kısa yaz. Widget'ta bu ad görünür.
- **Tekrar** Listeden seç. Boş bırakırsan tek sefer sayılır. Tekrar, yazdığın tarihten başlar.
- **Not** İstediğin ayrıntıyı yaz. Widget göstermez.

Satır sırası önemli değil, widget tarihe göre kendisi dizer.

Tablodaki değişiklik widget'a yaklaşık yarım saatte gelir. Hemen görmek için widget'taki yenile düğmesine bas.

## Bilinmesi gerekenler

- Claude uygulamasını haftada en az bir kez aç. 7 gün hiç açılmazsa widget yeni veri almayı bırakır.
- Dini bayram tarihleri 2027'ye kadar hazır. Sonraki yıllar için tabloya "Kurban Bayramı" ya da "Ramazan Bayramı" adında bir satır yaz, widget aynı resmi çizer.
- Widget sayfa adının "İşler" ve ilk başlığın "Tarih" olmasını bekler. Bunları değiştirme.
- Widget'ı değiştirmek istersen kurduğun sohbete dön ve Claude'a ne istediğini yaz.
- Bu kurulum yolu henüz başka bir hesapta denenmedi. Claude kurarken bir yerde takılırsa hata mesajını ona olduğu gibi göster.
