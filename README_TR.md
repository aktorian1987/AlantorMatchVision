![Alantor Match Vision — Classic 2D. Reimagined.](images/cover.png)

# Alantor Match Vision (AMV)

**v1.0.2 — Uyumluluk Güncellemesi (Compatibility Update)**

Birleştirilmiş tek AMV eklenti DLL'i (`Il2CppInterop.Runtime 1.5.3.0`) ve dört katmanlı Kurulum Sihirbazı uyumluluk modeli ile `BepInEx 6.0.0-be.794` yanında `6.0.0-be.785` ve `6.0.0-be.791` sürümleri için doğrulanmış destek eklendi. Mevcut BepInEx dosyalarınız, ayarlarınız ve diğer kurulu modlarınız korunur. Mevcut tüm AMV görsel özellikleri ve `v1.0.1` Classic 2D zoom aktivasyon düzeltmesi aynen dahildir.

FM27'yi kapatın ve indirilen dosyayı `SHA256SUMS.txt` ile doğrulayın. Çoğu kullanıcı için **Setup** önerilir; mevcut uyumlu BepInEx çekirdek dosyalarını değiştirmeden yalnızca AMV'yi günceller. Uyumlu mevcut BepInEx (`be.785`, `be.791`, `be.794`) üzerine manuel kurulum için **PluginOnly ZIP** kullanın. **Standalone ZIP** paketini yalnızca BepInEx bulunmayan temiz kurulumlarda kullanın (temiz kurulumlar `BepInEx 6.0.0-be.794` ile devam eder).


### **Classic 2D. Reimagined.**

**[Son Sürümü İndir (`v1.0.2`)](https://github.com/aktorian1987/AlantorMatchVision/releases/latest)** · [Hata Bildir (Issues)](https://github.com/aktorian1987/AlantorMatchVision/issues)

*[English](README.md) | Türkçe*

**Alantor Match Vision (AMV)**, **Football Manager 27** (Windows x64) için geliştirilmiş ücretsiz, kapalı kaynaklı bir görsel moddur. Classic 2D maç kamerasını açılı 2.5D stadyum perspektifine dönüştürür; hacimli oyuncu simgeleri, aktif maç formalarına otomatik uyum sağlayan oyuncu ve yedek simgesi renkleri, yayın kalitesinde çim görünümü ve canlı oyun içi ayarlar paneli sunar.

> **Yalnızca Görsel Mod:** AMV yalnızca Classic 2D görünümünün çizim ve sunum katmanına müdahale eder. Maç motoru hesaplamalarını, oyuncu konumlarını, taktikleri, simülasyon sonuçlarını, kayıt dosyalarını veya 3D / Taktik görünümlerini **değiştirmez**.

---

## Önce & Sonra

![Alantor Match Vision Önce ve Sonra Karşılaştırması](images/before-after.png)

---

## Temel Özellikler

- **Açılı 2.5D Stadyum Kamerası (`20°`–`90°`):** Ayarlanabilir kamera eğimi (varsayılan `35°`), **Perspektif** ve **Ortografik** projeksiyon, **Orijinal** ve **Karşı Taraf** kenar açısı ve çatı kırpma korumalı otomatik saha kadrajı.
- **Hacimli Oyuncu Simgeleri ve Otomatik Forma Renkleri:** **Orijinal**, **Dengeli** veya **Dairesel** simge şekilleri ile **Düz** veya **Hacimli** derinlik gölgelendirmesi. Saha oyuncuları, kaleciler ve yedek kulübesindeki oyuncular, renk çakışması koruması ve okunaklı numara kontrastıyla aktif maç formalarına otomatik olarak uyum sağlar — ek ayar veya kullanıcı müdahalesi gerekmez. Hakemler, teknik direktörler ve sağlık ekibi özgün FM27 renklerini korur.
- **Yayın Kalitesinde Saha Görünümü:** Özgün FM27 saha çizgilerini koruyarak **Orijinal** ve **Yayın (Broadcast)** çim görünümü arasında anında geçiş.
- **Otomatik Görsel Hizalama:** Classic 2D görünümünde otomatik seyirci görünürlüğü hizalaması, teknik alan / yedek kulübesi hizalaması ve iyileştirilmiş yer/hava topu görsel hizalaması.
- **Oyun İçi Ayarlar Paneli (TR / EN):** Maç sırasında ekranı kilitlemeden tüm ayarları anında değiştirme, otomatik kayıt, tek tıkla **Varsayılanları Geri Yükle** ve otomatik oyun dili algılama (Türkçe → TR; İngilizce ve diğer tüm diller → EN).
- **Temiz Özgün Görünüm Geri Yüklemesi:** AMV kapatıldığında veya 3D / Taktik görünümlerine geçildiğinde özgün FM27 çizimi eksiksiz geri yüklenir.

---

## Oyun İçi Ayarlar Paneli

![Alantor Match Vision Oyun İçi Ayarlar Paneli](images/settings.png)

---

## Görsel Detay Karşılaştırması

![Alantor Match Vision Görsel Detay Karşılaştırması](images/visual-details.png)

---

## İndirme Seçenekleri (`v1.0.2`)

Tüm resmi yayın paketleri [Releases (`v1.0.2`)](https://github.com/aktorian1987/AlantorMatchVision/releases/tag/v1.0.2) sayfasında (`Alantor Match Vision v1.0.2 — Compatibility Update`) sunulur:

| Paket | Kimler İçin | İçerik |
|---|---|---|
| `AlantorMatchVision-1.0.2-Windows-x64-Setup.exe` | **Çoğu kullanıcı için önerilen** | Markalı Windows Kurulum Sihirbazı (TR/EN), otomatik FM27 ve dört katmanlı BepInEx tespiti (`be.785` / `be.791` / `be.794` doğrulanmış), güvenli geri alma (rollback) ve ayar koruyan kaldırma yöneticisi |
| `AlantorMatchVision-1.0.2-Windows-x64-Standalone.zip` | Taşınabilir manuel kurulum (henüz BepInEx yoksa) | AMV eklentisi + `BepInEx 6.0.0-be.794` (Windows x64 IL2CPP) + dokümantasyon ve lisanslar |
| `AlantorMatchVision-1.0.2-Windows-x64-PluginOnly.zip` | Uyumlu BepInEx (`be.785`, `be.791` veya `be.794`) kurulu kullanıcılar | Yalnızca AMV eklenti dosyaları (`AMV.Perspective.dll`, `amvmarker`) + dokümantasyon |
| `AlantorMatchVision-1.0.2-ThirdParty-Sources.zip` | LGPL uyumluluğu / açık kaynak doğrulaması | Paketlenen LGPL bileşenlerinin (`BepInEx`, `Il2CppInterop`, `UnityDoorstop`) eşleşen kaynak arşivleri |
| `SHA256SUMS.txt` | Bütünlük doğrulaması | Tüm `v1.0.2` yayın dosyalarının resmi SHA-256 doğrulama kodları |

---

## Kurulum ve Kaldırma

### Seçenek 1 — Windows Kurulum Sihirbazı (Önerilen)
1. Football Manager 27 açıksa kapatın.
2. `AlantorMatchVision-1.0.2-Windows-x64-Setup.exe` dosyasını çalıştırın.
3. Sihirbazı izleyin (FM27 ve mevcut BepInEx kurulumunu otomatik algılar, doğrulanmış `be.785` / `be.791` / `be.794` kurulumlarını ve diğer modları korur, doğrulanmamış BepInEx 6 IL2CPP sürümlerinde açık uyarı verir veya FM27 klasörünü elle seçmenize izin verir).
4. FM27'yi başlatın, **Classic 2D** görünümünde maça girin ve sağ üstteki **AMV** düğmesine tıklayarak ayarlarınızı yapın.

### Seçenek 2 — Taşınabilir ZIP (`Standalone` veya `PluginOnly`)
1. Football Manager 27'yi kapatın.
2. `Standalone ZIP` paketini mevcut bir BepInEx kurulumunun üzerine doğrudan **çıkarmayın**. Bilgisayarınızda zaten uyumlu `BepInEx 6.0.0-be.785`, `6.0.0-be.791` veya `6.0.0-be.794` (IL2CPP x64) kuruluysa **`PluginOnly ZIP`** paketini kullanın.
3. Seçtiğiniz ZIP arşivini doğrudan Football Manager 27 kurulum dizinine (`fm.exe` dosyasının bulunduğu klasöre) çıkarın.
4. FM27'yi açın ve **Classic 2D** görünümüne geçin.

### Kaldırma
- **Kurulum Sihirbazı:** Windows *Uygulamalar ve Özellikler* üzerinden (`Alantor Match Vision 1.0.2`) kaldırın. Ayar dosyanız (`com.alantor.matchvision.perspective.cfg`), FM27 dosyaları, ortak BepInEx altyapısı ve diğer modlar varsayılan olarak korunur. Ayar dosyasını silmek yalnızca açıkça onaylanan ayrı bir ikinci adımdır.
- **Manuel ZIP:** Yalnızca `BepInEx\plugins\AMV\` klasörünü silin. Ortak `BepInEx` altyapısını, diğer modları ve yapılandırma (config) dosyalarını korumanız önerilir.

Ayrıntılı kontroller, klavye kısayolları ve sorun giderme için [Kullanım Kılavuzu (TR)](docs/USER_GUIDE_TR.md) veya [User Guide (EN)](docs/USER_GUIDE_EN.md) belgesine bakın.

---

## Doğrulanmış Uyumluluk

- **Doğrulanmış Ortam:** **Windows 11 x64** — **Epic Games Football Manager 27** (`BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` IL2CPP x64, Direct3D 11, `1920×1080` `16:9`).
- **Canlı Test Edilmemiş Ortamlar (`NOT LIVE-TESTED`):**
  - **İşletim Sistemi / Mağaza:** Windows 10 x64, Steam Windows x64 (gerçek Steam + `be.785` + 15 modlu çoklu eklenti kullanıcı ortamları dahil).
  - **Üçüncü Taraf Mod Kombinasyonları:** Test edilen üç BepInEx sürümüyle uyumluluk, tüm üçüncü taraf mod kombinasyonlarının canlı test edildiği anlamına gelmez; ancak AMV mevcut BepInEx ve üçüncü taraf mod dosyalarını korur.
  - **Ekran Çözünürlükleri:** `1440p` ve `4K` ekranlar.
  - **Ekran Oranları:** `16:9` dışı ekran oranları (ör. `21:9` ultrawide).
  - **Diğer Yapılandırmalar:** FMAE ile eşzamanlı canlı kullanım ve `%125`/`%150` Windows DPI ölçekleme.
  - Doğrulanmamış ortamlar için kesin uyumluluk garantisi verilmez.
- **Desteklenmeyen Platformlar:** macOS, Linux ve Steam Deck desteklenmemektedir.

---

## Bilinen Sınırlamalar

- `Hacimli (Strong)` simge gölgelendirmesi `amvmarker` AssetBundle dosyasını gerektirir; dosya eksik veya okunamazsa AMV güvenli biçimde `Düz (Flat)` moda düşer.
- `BallPreview` hizalaması `Dengeli (Balanced)` simge şekli modunda çalışır (`GroundBall` yer topu hizalaması tüm şekillerde aktiftir).
- Oyuncu tıklama seçimi düzeltmesi saha dikdörtgeniyle sınırlıdır; saha dışındaki tıklamalara müdahale edilmez.
- Canlı doğrulamalar Epic Games Windows x64 (1920×1080) üzerinde gerçekleştirilmiştir; test edilmemiş ekran çözünürlükleri, özel stadyum geometrileri veya diğer mağaza sürümlerinde davranış farklılık gösterebilir.

---

## Destek ve Hata Bildirimi

Bir hata veya görsel sorunla karşılaşırsanız [GitHub Issues](https://github.com/aktorian1987/AlantorMatchVision/issues) üzerinden bildirebilirsiniz. Hata bildiriminde lütfen şu bilgileri paylaşın:

- **FM27 sürümü ve mağaza bilgisi** (ör. Epic Games veya Steam).
- **AMV sürümü** (oyun içi AMV panelinin sol alt köşesinde görünür).
- **Sorunun açıklaması ve tekrar adımları**.
- Gerekiyorsa **ilgili ekran görüntüsü** ve **kişisel bilgilerden (kullanıcı adı/yerel dizin yolları) arındırılmış `BepInEx\LogOutput.log` bölümü**.

---

## Lisans ve Üçüncü Taraf Bildirimleri

- **Alantor Match Vision**, **Copyright © 2026 Alantor** lisansına sahiptir. DRM ve obfuscation içermeyen ücretsiz, kapalı kaynaklı bir yazılımdır.
- AMV içeren ekran görüntüleri, videolar ve canlı yayınlar (reklam gelirli ve sponsorlu içerikler dahil) açıkça serbesttir. AMV'nin kendisinin izinsiz satılması, yeniden paketlenmesi, aynalanması veya değiştirilmiş sürümlerinin dağıtılması yasaktır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
- Paketlenen açık kaynaklı üçüncü taraf bileşenler (`BepInEx`, `Il2CppInterop`, `UnityDoorstop`, `HarmonyX`, `MonoMod` ve çalışma zamanı kütüphaneleri) kendi açık kaynak lisanslarına tabidir. Ayrıntılar için [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) dosyasına ve `v1.0.1` yayını içindeki `AlantorMatchVision-1.0.1-ThirdParty-Sources.zip` arşivine bakın.

---

## Sorumluluk Reddi (Gayriresmî Mod)

Alantor Match Vision, bağımsız ve gayriresmî bir topluluk modudur. **Sports Interactive Limited**, **SEGA** veya **Unity Technologies** tarafından geliştirilmemiştir; bu kuruluşlarla herhangi bir bağlantısı veya resmi onayı bulunmamaktadır. *Football Manager* ve *Sports Interactive*, Sports Interactive Limited'in tescilli markalarıdır. Bu depoda veya yayın paketlerinde hiçbir özgün Football Manager oyun dosyası dağıtılmaz.
