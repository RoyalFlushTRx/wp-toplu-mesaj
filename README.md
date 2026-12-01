# WP Toplu Mesaj

Kendi WhatsApp Web (Business) hesabınızdan, Excel veya CSV listenizdeki numaralara sırayla, aralarda bekleyerek ve kişiye özel mesaj gönderen Windows uygulaması.

**Sürüm 1.2.0** · Windows 10 / 11 (64 bit) · Türkçe arayüz · **[İndirme sayfası](https://github.com/RoyalFlushTRx/wp-toplu-mesaj/releases/latest)**

---

## Ekran görüntüleri

![Hazırlık ekranı: kişi listesi, telefon ve isim sütunları, özet kutusu](ekran-goruntuleri/01-hazirlik.png)

*Kişi listenizi seçin: telefon ve isim sütunları kendiliğinden bulunur, hatalı ve tekrar eden numaralar özet kutusunda listelenir. Panel WhatsApp'ın sağında durur, sohbetlerinizi örtmez.*

![İki mesaj kutusu: Türkiye (+90) ve diğer ülkeler](ekran-goruntuleri/02-iki-mesaj.png)

*+90 numaralara Türkçe, diğer ülkelerdeki numaralara ayrı mesaj. Her grubun kişi sayısı ve o gruptaki ilk kişiye gidecek mesajın önizlemesi görünür.*

![Gönderim ekranı: ilerleme çubuğu, sayaçlar ve kayıt listesi](ekran-goruntuleri/03-gonderim.png)

*Gönderim sırasında ilerleme çubuğu, sayaçlar, sıradaki mesaja kalan süre ve kayıt listesi görünür. Duraklat, Devam et ve Durdur düğmeleri her an kullanılabilir.*

![Gönderim bitti: özet ve Raporu indir](ekran-goruntuleri/04-rapor.png)

*Gönderim bitti: özet, sonuç listesi ve "Raporu indir" düğmesi. Raporda her numaranın sonucu (Gönderildi, WhatsApp yok, Hata, Atlandı), hangi mesajın gittiği (Türkçe / Yabancı) ve Excel'deki satırı yazar.*

![Gönderim hızı kartı: ⚡ Turbo seçili, Turbo hızı kaydırıcısı, tahmin ve uyarı](ekran-goruntuleri/05-turbo.png)

*İsteğe bağlı ⚡ Turbo mod: "Turbo hızı" kaydırıcısıyla 1–5 arasında bir seviye seçilir; panel mesajlar arası bekleme süresini ve saatte yaklaşık kaç mesaj gideceğini gösterir. Turbo, hesabın kısıtlanma riskini belirgin biçimde artırır; Turbo seçiliyken bu uyarı kartta hep görünür.*

> Ekran görüntülerindeki isimler ve numaralar örnektir; gerçek kişilere ait değildir.

---

## İndir

Son sürüm her zaman **[Releases (Sürümler) sayfasındadır](https://github.com/RoyalFlushTRx/wp-toplu-mesaj/releases/latest)**.

| Dosya | Kimin için? |
|---|---|
| **[WP-Toplu-Mesaj-Kurulum-1.2.0.exe](https://github.com/RoyalFlushTRx/wp-toplu-mesaj/releases/latest/download/WP-Toplu-Mesaj-Kurulum-1.2.0.exe)** | **Önerilen.** Uygulamayı bilgisayarınıza kurar; masaüstüne ve Başlat menüsüne kısayol ekler. |
| [WP-Toplu-Mesaj-Tasinabilir-1.2.0.exe](https://github.com/RoyalFlushTRx/wp-toplu-mesaj/releases/latest/download/WP-Toplu-Mesaj-Tasinabilir-1.2.0.exe) | **Kurulumsuz (taşınabilir).** Kurulum yapmadan, çift tıklayınca açılır. Her açılışta kendini geçici olarak açtığı için biraz daha geç başlar. |

İkisi de aynı uygulamadır; **birini indirmeniz yeterli.**

**Gerekenler:** Windows 10 veya 11 (64 bit), internet bağlantısı ve telefonunuzda WhatsApp ya da WhatsApp Business. Ayrıca bir tarayıcı veya eklenti kurmanız gerekmez.

> Uygulamayı yalnızca bu sayfadan indirin. Başka yerlerden indirilen kopyaların değiştirilmemiş olduğu garanti edilemez.

---

## Özellikler

### Kişi listesi
- **Excel (.xlsx) ve CSV** dosyalarını okur. İsterseniz numaraları Excel'den kopyalayıp doğrudan yapıştırabilirsiniz.
- **Sütunları kendisi bulur:** telefon ve isim sütunları otomatik seçilir; yanlışsa listeden elle değiştirirsiniz. T.C. kimlik, vergi no, sipariş no gibi sütunlar telefon sütunu sanılmaz.
- **Numaraları düzeltir:** `0532…`, `532…`, `+90 532…`, `90532…` yazımlarının hepsi doğru biçime çevrilir. Yabancı numaralar başında `+` ve ülke koduyla yazılır (`+44…`, `+49…`).
- **Tekrar eden ve hatalı numaraları ayıklar**; hangilerinin neden çıkarıldığı özet kutusunda listelenir.
- Excel'de **gizlenmiş veya filtrelenmiş satırlar ve gizli sayfalar gönderilmez.** Birden fazla sayfa varsa "Tüm görünür sayfalar" seçeneğiyle hepsi birleştirilebilir.

### Mesaj
- **Kişiye özel mesaj:** `{ad}` yazdığınız yere kişinin adı gelir. `{ad|Değerli müşterimiz}` yazarsanız ismi boş olanlara "Değerli müşterimiz" yazılır. `{Şehir}`, `{Firma}` gibi yazımlar Excel'deki aynı başlıklı sütunun değeriyle doldurulur.
- **Önizleme:** listedeki ilk kişiye gidecek mesajı göndermeden önce görürsünüz.
- **+90 numaralara ayrı Türkçe mesaj:** "🇹🇷 +90 numaralara ayrı (Türkçe) mesaj gönder" seçeneği açıkken (varsayılan) iki mesaj kutusu olur: biri **🇹🇷 Türkiye (+90)** numaralarına, diğeri **🌍 diğer ülkelerdeki** numaralara gider. Her grubun kişi sayısı ve ayrı önizlemesi görünür. Bir kutuyu boş bırakırsanız o gruptaki kişilere hiçbir şey gönderilmez. Seçeneği kapatırsanız tek mesaj herkese gider.
- Emoji ve satır atlama kullanılabilir.
- **İsteğe bağlı görsel** (JPG, PNG, WebP, GIF): görsel seçerseniz mesajınız görselin açıklaması olarak gider (en fazla 1024 karakter).

### Güvenli gönderim
- **Rastgele bekleme, mola ve günlük sınır.** Önerilen ayarlar hazır gelir: mesajlar arası 25–45 saniye, her 20 mesajda 5 dakika mola, günde en fazla 200 mesaj. Günlük sınır dolunca gönderim duraklar, ertesi gün "Devam et" ile sürer.
- **⚡ Turbo mod (isteğe bağlı):** "Gönderim hızı" kartında **🐢 Normal (önerilen)** yerine **⚡ Turbo** seçilirse mesajlar çok daha seri gider. "Turbo hızı" kaydırıcısıyla 5 seviye seçilir: 1 Hızlı (mesajlar arası 10–15 sn), 2 Daha hızlı (6–10 sn), 3 Çok hızlı (3–6 sn), 4 Aşırı hızlı (1–3 sn), 5 En hızlı (0–1 sn). Panel saatte yaklaşık kaç mesaj gideceğini gösterir. Turbo yalnızca beklemeleri kısaltır; aşağıdaki doğrulamaların hiçbiri atlanmaz. Sohbet başlığında numara yerine isim görünen (rehberde kayıtlı) kişilerde numara doğrulanamadığı için o mesaj Normal'deki gibi hazırlanır; yalnızca mesajlar arası bekleme kısalır. Mola ve günlük sınır Turbo'da da geçerlidir. **Hesabın kısıtlanma riski çok daha yüksektir** (bkz. [Önemli uyarılar](#önemli-uyarılar)).
- **Daha önce gönderilenleri atlar:** "Aynı mesajı daha önce gönderdiğim numaraları atla" açıkken aynı kişiye aynı mesaj iki kez gitmez. Türkçe ve yabancı mesaj ayrı izlenir.
- **Test gönderimi:** gerçek gönderimden önce mesajı kendi numaranıza denersiniz. Ayrı mesaj açıksa iki mesaj gelir: önce Türkçe, sonra yabancı mesaj.
- **Başlamadan önce özet:** kaç kişiye hangi mesajın gideceği, kaç kişinin atlanacağı ve tahmini süre gösterilir; siz onaylayınca başlar.
- **Her mesajdan önce doğrulama:** açılan sohbetin gerçekten o numaraya ait olduğu ve mesaj kutusundaki metnin sizin mesajınızla aynı olduğu kontrol edilir. Şüphe varsa o kişiye **gönderilmez**, raporda nedeni yazar.
- **Çift gönderim olmaz:** sayfa yenilense ya da uygulama kapansa bile, o an gönderilmekte olan mesaj ikinci kez gönderilmez.
- **Kendiliğinden duraklama:** üst üste 3 hata olursa veya WhatsApp ekranında hesap uyarısı görünürse gönderim durur.

### Gönderim sırasında
- İlerleme çubuğu, sayaçlar (Gönderildi / WhatsApp yok / Hata / Kalan), sıradaki mesaja kalan süre ve kayıt listesi.
- İlerleme görev çubuğundaki simgede ve pencere başlığında da görünür (ör. "Gönderiliyor 12/41").
- **Duraklat / Devam et / Durdur** düğmeleri her an kullanılabilir.
- **Hızı gönderim sırasında değiştirme:** "Hız" kutusundan Normal ile Turbo 1–5 arasında geçebilirsiniz. Yeni hız bir sonraki beklemeden itibaren geçerlidir; o an gönderilen mesaj kesilmez ve iki kez gitmez. Kutuya tıkladığınızda, seçiminizi yapana kadar (en çok 20 saniye) sıradaki numaraya geçilmez. Turbo açıkken panelde ve pencere başlığında "⚡ Turbo 3" gibi bir işaret görünür.
- **Kapatsanız da kaybolmaz:** gönderim sürerken uygulamayı kapatırsanız önce onay sorulur ve gönderim duraklatılır. Uygulamayı yeniden açıp "Devam et"e bastığınızda kaldığı yerden sürer; mesaj gönderilmiş kişilere tekrar gönderilmez.
- Gönderim sürerken bilgisayar uyku moduna geçmez.

### Rapor
- **"Raporu indir"** ile her numaranın sonucunu Excel'de açılabilen bir dosyaya kaydedersiniz; kaydedilecek yeri siz seçersiniz (varsayılan: Belgeler).
- Sütunlar: Sıra, Telefon, İsim, **Mesaj** (Türkçe (+90) / Yabancı / Tek mesaj), Durum, Açıklama, Zaman, Excel konumu. Turbo kullanılan gönderimlerde sonda **Hız** sütunu da olur (Normal / Turbo 1–5).

### Kullanım kolaylığı
- Toplu Mesaj paneli **WhatsApp'ın yanında**, pencerenin sağında durur. "»" ile daraltılır; sağdaki ince şeride tıklayınca veya **Ctrl+B** ile yeniden açılır.
- WhatsApp Web uygulamanın kendi penceresinde açılır; tarayıcı veya eklenti gerekmez.
- Tamamen Türkçe arayüz ve uygulama içinde kullanım kılavuzu (Yardım → Kullanım kılavuzu, **F1**).

### Gizlilik
- Kişi listeniz, ayarlarınız, gönderim geçmişiniz ve WhatsApp oturumunuz **yalnızca kendi bilgisayarınızda** (`%APPDATA%\WP Toplu Mesaj`) saklanır.
- Uygulama bu bilgileri hiçbir sunucuya göndermez. Mesajlarınız yalnızca WhatsApp üzerinden, kendi hesabınızdan gider.

---

## Kurulum

1. Yukarıdan **WP-Toplu-Mesaj-Kurulum-1.2.0.exe** dosyasını indirin.
   Tarayıcınız indirirken "bu dosya yaygın olarak indirilmiyor" gibi bir uyarı gösterirse, indirilenler listesinde dosyanın yanındaki menüden **Sakla** / **Koru** seçeneğini seçin.
2. İndirdiğiniz dosyaya çift tıklayın.
3. Mavi bir **"Windows bilgisayarınızı korudu"** penceresi çıkabilir. Bu durumda:
   1. Penceredeki **Ek bilgi** yazısına tıklayın.
   2. Altta beliren **Yine de çalıştır** düğmesine basın.
4. Kurulum sihirbazındaki adımları izleyin (isterseniz kurulum klasörünü değiştirebilirsiniz).
5. Kurulum bitince masaüstündeki **WP Toplu Mesaj** simgesiyle uygulamayı açın.

> [!NOTE]
> **Bu uyarı neden çıkıyor?** Uygulama bir dijital imza (kod imzalama sertifikası) ile imzalanmamıştır. Windows, imzasız ve henüz az indirilmiş programlarda bu uyarıyı gösterir; bu, uygulamanın zararlı olduğu anlamına gelmez. Yine de yalnızca bu sayfadan indirdiğiniz dosyayı çalıştırın.

**Taşınabilir sürüm:** Kurulum yoktur. Dosyayı istediğiniz bir klasöre koyup çift tıklayın; aynı Windows uyarısını yukarıdaki gibi geçin. Taşınabilir sürüm de ayarlarını ve WhatsApp oturumunu bilgisayardaki aynı klasörde (`%APPDATA%\WP Toplu Mesaj`) tutar; başka bir bilgisayarda yeniden QR okutmanız gerekir.

**Güncelleme:** Yeni sürümü indirip kurmanız yeterlidir; ayarlarınız, gönderim geçmişiniz ve WhatsApp oturumunuz korunur. Gönderim sürüyorsa önce duraklatın. Uygulamadaki **Yardım → Güncellemeleri denetle / İndirme sayfası** bu sayfayı açar (güncelleme kendiliğinden yapılmaz).

**Kaldırma:** Windows Ayarlar → Uygulamalar → Yüklü uygulamalar → **WP Toplu Mesaj** → Kaldır. Verileriniz bilgisayarda kalır. Hepsini silmek için `%APPDATA%\WP Toplu Mesaj` klasörünü de silin ve telefonunuzda WhatsApp → **Bağlı cihazlar** listesinden bu bilgisayarın oturumunu kapatın.

---

## İlk kullanım

**1. WhatsApp'a bağlanın (yalnızca bir kez)**
Uygulama açılınca WhatsApp Web'in QR kodu görünür. Telefonunuzda WhatsApp → **Ayarlar → Bağlı cihazlar → Cihaz bağla**'ya dokunun ve ekrandaki QR kodu okutun. Giriş bir kez yapılır; uygulamayı kapatıp açsanız da oturumunuz açık kalır.

**2. Kişi listenizi hazırlayın**
İlk satırda sütun başlıkları olan sıradan bir Excel dosyası yeterlidir. Örnek:

| Telefon | Ad | Şehir |
|---|---|---|
| 0532 xxx xx xx | Ayşe | İzmir |
| +49 15x xxxxxxx | Hans | Berlin |

**3. Paneldeki beş adımı doldurun**
Toplu Mesaj paneli pencerenin sağındadır (kapalıysa sağdaki ince şeride tıklayın veya **Ctrl+B**'ye basın).

1. **Kişi listesi:** "Excel / CSV dosyası seç" ile dosyanızı seçin. Özet kutusunda telefon ve isim sütununun doğru seçildiğini, kaç numaranın geçerli olduğunu kontrol edin.
2. **Mesaj:** Mesajınızı yazın, örneğin: `Merhaba {ad|Değerli müşterimiz}, {Şehir} mağazamızda…` "+90 numaralara ayrı (Türkçe) mesaj gönder" işaretliyse iki kutu vardır: üstteki Türkiye (+90) numaralarına, alttaki diğer ülkelere gider. Önizlemeye göz atın.
3. **Görsel (isteğe bağlı):** Görsel seçerseniz mesajınız görselin açıklaması olur.
4. **Gönderim hızı:** **🐢 Normal (önerilen)** seçili ve önerilen ayarlar hazır gelir. Değiştirmemenizi öneririz. **⚡ Turbo** çok daha hızlı gönderir ama hesabın kısıtlanma riskini belirgin biçimde artırır.
5. **Gönder:** Önce kendi numaranızı yazıp **Test gönder**'e basın. Mesajlar telefonunuza doğru geldiyse **Tamam, ayarlara dön**'e, ardından **Gönderimi başlat**'a basın. Çıkan özeti okuyup onaylayın.

**4. Gönderimi izleyin**
Panelde ilerlemeyi takip edin. Gerekirse **Duraklat** ile ara verin, **Devam et** ile sürdürün. Bitince **Raporu indir** ile sonuçları kaydedin.

> [!TIP]
> Gönderim boyunca uygulamayı açık tutun. Pencereyi başka pencerelerin arkasında bırakabilirsiniz, ancak simge durumuna küçültmemeniz ve dizüstü bilgisayarın kapağını kapatmamanız önerilir.

---

## Önemli uyarılar

> [!WARNING]
> **Yalnızca size izin vermiş kişilere gönderin.** WhatsApp, istenmeyen toplu mesajları ve otomasyonla yapılan gönderimi kurallarına aykırı sayabilir. Çok şikâyet alan veya olağandışı yoğunlukta mesaj gönderen hesaplar **geçici ya da kalıcı olarak kısıtlanabilir.** Bu risk kullanıcıya aittir.

- **İzin:** Yalnızca sizden mesaj almayı kabul etmiş müşterilerinize gönderin.
- **Türkiye'deki yasal kurallar:** Ticari elektronik iletiler için kural olarak alıcının önceden onayı gerekir ve alıcı her zaman reddetme hakkına sahiptir (**6563 sayılı** Elektronik Ticaretin Düzenlenmesi Hakkında Kanun). Onayların **İYS**'ye (İleti Yönetim Sistemi) kaydedilmesi gerekebilir. İsim ve telefon gibi kişisel verileri **KVKK**'ya (6698 sayılı Kanun) uygun işlemelisiniz. Mesajın sonuna "Almak istemiyorsanız RET yazın" gibi bir satır eklemeniz önerilir. Yurt dışındaki kişiler için o ülkenin kuralları da geçerli olabilir.
- **Varsayılan bekleme sürelerini koruyun:** Mesajlar arası bekleme süresini ve molaları kısaltmayın, günlük sınırı yükseltmeyin. Hızlı ve yoğun gönderim, hesabınızın kısıtlanma riskini artırır.
- **⚡ Turbo mod:** Turbo mod çok hızlı gönderir. WhatsApp bunu otomasyon/spam sayıp hesabınızı **geçici ya da kalıcı olarak kısıtlayabilir.** Yalnızca mesaj almayı kabul etmiş kişilere, kendi riskinizle kullanın. Önce küçük bir listeyle ve düşük seviyeyle (1–2) deneyin; molayı ve günlük sınırı kapatmamanız önerilir.
- **Önce test edin:** Her yeni mesajı önce "Test gönder" ile kendi numaranıza deneyin.
- **Gönderim kendiliğinden durursa** (üst üste hata veya hesap uyarısı), devam etmeden önce WhatsApp'ı kontrol edin.

*Bu bölüm genel bilgi amaçlıdır, hukuki danışmanlık değildir.*

---

## Sık sorulan sorular

**Normal WhatsApp hesabıyla da çalışır mı?**
Evet. WhatsApp Web'e bağlanabilen hem normal WhatsApp hem WhatsApp Business hesaplarıyla çalışır.

**Numaraları nasıl yazmalıyım?**
Türkiye numaralarını istediğiniz gibi yazabilirsiniz (`0532…`, `532…`, `+90 532…`). Yabancı numaraları başında `+` ve ülke koduyla yazın (`+44…`, `+49…`).

**Hangi numaralar "Türkiye" sayılır?**
Ülke kodu 90 olan bütün numaralar; `0532…` ve `532…` diye yazılanlar da dahil. Diğer tüm numaralar "diğer ülkeler" mesajını alır.

**Mesaj kutularından birini boş bırakırsam ne olur?**
O gruptaki kişilere hiçbir şey gönderilmez (öteki grubun mesajı da gitmez); raporda "Atlandı" ve nedeni yazar. Herkese tek mesaj göndermek istiyorsanız "+90 numaralara ayrı (Türkçe) mesaj gönder" seçeneğinin işaretini kaldırın.

**Uygulama gönderim sırasında kapanırsa ne olur?**
Gönderim duraklatılmış olarak bekler. Uygulamayı açıp "Devam et"e basın; kaldığı yerden sürer. Mesaj gönderilmiş kişilere tekrar gönderilmez. Tam o anda gönderilmekte olan mesaj da ikinci kez gönderilmez; raporda "Gönderildi (onay görülmedi)" yazar.

**Aynı kişiye iki kez mesaj gider mi?**
Listedeki tekrar eden numaralar ayıklanır. "Aynı mesajı daha önce gönderdiğim numaraları atla" açık kaldıkça, aynı mesaj daha önce gönderildiği kişilere tekrar gitmez.

**Raporda "WhatsApp yok" ya da "Atlandı" ne demek?**
"WhatsApp yok / geçersiz": numara WhatsApp kullanmıyor veya hatalı. "Atlandı": o kişi için mesaj boş kalıyor (ör. kullandığınız sütun o satırda boş), grubunun mesajı yazılmamış ya da aynı mesajı daha önce almış. Nedeni raporun "Açıklama" sütununda yazar.

**Günde kaç mesaj gönderebilirim?**
Varsayılan sınır 200'dür. Sınır dolunca gönderim duraklar; ertesi gün "Devam et" ile sürdürürsünüz. Sınırı yükseltmek hesabınızın kısıtlanma riskini artırır.

**Turbo mod nedir, Turbo 5'te mesajlar neden 0–1 saniye arayla gitmiyor?**
Turbo, mesajlar arasındaki bekleme süresini kısaltan isteğe bağlı bir hız kipidir (1 Hızlı … 5 En hızlı). Yalnızca mesajlar ARASINDAKİ beklemeyi kısaltır: her mesajda WhatsApp sohbeti yeniden açar ve doğru numara / doğru metin doğrulamaları yine yapılır, bu da mesaj başına yaklaşık 10 saniye sürer (rehberde kayıtlı, başlıkta isim görünen kişilerde birkaç saniye daha). Paneldeki "saatte ~N mesaj" tahmini bunu ve molaları hesaba katar. Turbo hesabınızın kısıtlanma riskini belirgin biçimde artırır; bir uyarı görürseniz gönderim sırasında "Hız" kutusundan Normal'e dönün.

**Mesajlar kutuya yazılıyor ama gitmiyor ya da görsel eklenmiyor.**
WhatsApp arayüzünü değiştirmiş olabilir; Releases sayfasında yeni sürüm olup olmadığına bakın. Gönderim ekranındaki **Tanı bilgisini kopyala** düğmesi sorunu anlatan teknik bilgiyi panoya kopyalar (hiçbir yere göndermez). Bu metin ve rapor kişi bilgisi içerebileceğinden herkese açık yerlerde paylaşmayın.

**Verilerim nerede?**
Yalnızca bilgisayarınızda: `%APPDATA%\WP Toplu Mesaj`. Uygulama bu bilgileri hiçbir sunucuya göndermez.

---

## Sorumluluk reddi

WP Toplu Mesaj **bağımsız bir araçtır.** WhatsApp LLC veya Meta Platforms, Inc. ile hiçbir bağlantısı yoktur; onlar tarafından geliştirilmemiş, onaylanmamış, desteklenmemiş veya sponsor edilmemiştir. "WhatsApp" ve "WhatsApp Business" adları Meta Platforms, Inc.'in ticari markalarıdır ve burada yalnızca uygulamanın birlikte çalıştığı hizmeti belirtmek için anılmaktadır.

Uygulama "olduğu gibi" sunulur. Gönderilen mesajların içeriği, kime gönderildiği, gerekli izinlerin alınması ve WhatsApp hesabınızın durumu (kısıtlamalar dahil) tamamen kullanıcının sorumluluğundadır.

---

## Lisans

© 2026 WP Toplu Mesaj. Tüm hakları saklıdır. Kaynak kodu paylaşılmamaktadır.
