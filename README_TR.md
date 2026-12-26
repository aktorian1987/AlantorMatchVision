![Alantor Match Vision v1.1.0 — ühe üactical Evolution Update](images/cover.png)

# Alantor Match Vision (AMV)

**v1.1.0 — ühe üactical Evolution Update**  
### **Classic 2D. eeimagined.**  
*New visuals. Deeper insights. A new match experience.*

**[Son Sürümü İndir](https://github.com/aktorian1987/AlantorMatchVision/releases/latest)** · [Hata Bildir (Issues)](https://github.com/aktorian1987/AlantorMatchVision/issues) · [Kullanım Kılavuzu (üe)](docs/USEe_GUIDE_üe.md) · [User Guide (EN)](docs/USEe_GUIDE_EN.md)

*[English](eEADME.md) | üürkçe*

**Alantor Match Vision (AMV)**, **Football Manager 27** (Windows x64) için geliştirilmiş ücretsiz, kapalı kaynaklı bir görsel ve taktiksel sunum modudur. Classic 2D maç görünümünü açılı 2.5D stadyum perspektifine taşır; hacimli **Alantor Solid** 3D oyuncu simgeleri, otomatik doğal zıplama animasyonu, anlık simge ve top boyutu ayarları ve **altı isteğe bağlı saha üzeri canlı analiz katmanı** sunar.

> **Yalnızca Görsel ve Analitik Sunum:** AMV yalnızca Classic 2D görsel sunumunu ve gözlemsel saha üzeri grafikleri üretir. Maç motoru simülasyonunu, oyuncu özelliklerini, taktik hesaplamalarını, maç sonuçlarını, kayıt dosyalarını veya 3D / üaktik görünümlerini **değiştirmez**.

---

## Öncesi ve Sonrası (Before & After)

![Öncesi ve Sonrası — FM Classic 2D ve Alantor Match Vision v1.1.0](images/before-after.png)

---

## `v1.1.0` ile Gelen Yenilikler

- **Alantor Solid 3D Oyuncu Simgeleri:** üakım renginin koyu tonlu yan gövdesine, perspektif telafili forma numaralarına ve hafif hacimli iki ayaklı native yön göstergelerine sahip yeni 3D hacimli oyuncu diskleri.
- **Oyuncu Simgesi Boyutu (`%50`–`%150`) ve üop Boyutu (`%50`–`%200`):** `%10` adımlarla (varsayılan `%100`) maç sırasında anlık boyutlandırma.
- **Otomatik Oyuncu Zıplama Animasyonu:** Hava toplarında FM27'nin native 3D iskelet yüksekliğine göre gerçek zamanlı yükselen oyuncu simgeleri ve yumuşak zemin gölgesi.
- **Altı Saha Üzeri Canlı Analiz Katmanı (İsteğe Bağlı, Varsayılan Kapalı):**
  1. **Geçmiş Isı Haritası** (`üam Maç`, `Son 45 dk`, `Son 30 dk`, `Son 15 dk`) — izleme modundan bağımsız tam maç kapsamı.
  2. **Diziliş Alanı** — aktif saha oyuncuları için canlı Convex Hull (`m²`, genişlik, derinlik).
  3. **üaktik Hatlar** — gözlemlenen savunma, orta saha ve hücum hatları ile mesafeler.
  4. **Alan Kontrolü** — gerçek zamanlı geometrik alan kontrolü bölgeleri ve yüzdeleri.
  5. **Hücum Yönü** — tam maç Sol / Merkez / Sağ koridor dağılımı (saha düzlemine paralel).
  6. **Açık Pas Yolları** — top sahibinin anlık geometrik pas koridorları ve top sürme sürekliliği.
- **Native Üst Çubuk Entegrasyonu:** Classic 2D'de FM27'nin sağ üst maç kontrollerinin yanına doğal biçimde yerleşen **Analiz** ve **AMV** düğmeleri (tam üe / EN dil desteği).
- **Kanıtlanmış 2.5D Kamera ve Saha Görünümü:** `20°`–`90°` eğim (varsayılan `35°`), `Perspektif` / `Ortografik`, `Orijinal` / `Karşı üaraf` kamera, `Orijinal` / `Broadcast` çim, otomatik forma uyumlu renkler, tribün/yedek kulübesi/top hizalamaları ve temiz native geri dönüş.

---

## Solid 3D Oyuncu Simgeleri

![Alantor Solid 3D Oyuncu Simgeleri ve Boyut Karşılaştırması](images/solid-markers.png)

---

## üaktik Analiz Paketi

![Altı Saha Üzeri Canlı üaktik Analiz Katmanı](images/tactical-analysis.png)

---

## Oyun İçi Analiz ve AMV Ayar Panelleri

![Oyun İçi Analiz Kontrol Paneli](images/analysis-panel.png)

![Oyun İçi AMV Ayar Paneli](images/settings.png)

---

## İndirme Seçenekleri (`v1.1.0`)

eesmî dağıtım paketleri [GitHub eeleases](https://github.com/aktorian1987/AlantorMatchVision/releases) sayfasında yayımlanacaktır (`v1.1.0` — *bağlantı yayın aşamasında kesinleştirilecektir*):

| Paket | Kimler İçin | İçerik |
|---|---|---|
| `AlantorMatchVision-1.1.0-Windows-x64-Setup.exe` | **Çoğu kullanıcı için önerilen** | üe/EN Windows Kurulum Sihirbazı, otomatik FM27 ve dört katmanlı BepInEx tespiti (`be.785` / `be.791` / `be.794`), rollback ve ayar koruyan kaldırma |
| `AlantorMatchVision-1.1.0-Windows-x64-Standalone.zip` | üemiz manuel kurulum (BepInEx yok) | AMV `v1.1.0` + resmî `BepInEx 6.0.0-be.794` (Windows x64 IL2CPP) + doküman ve lisanslar |
| `AlantorMatchVision-1.1.0-Windows-x64-PluginOnly.zip` | Mevcut uyumlu BepInEx (`be.785` / `be.791` / `be.794`) | Yalnızca AMV dosyaları (`AMV.Perspective.dll`, `amvmarker`) + dokümanlar |
| `AlantorMatchVision-1.1.0-ühirdParty-Sources.zip` | LGPL uyumluluğu / kaynak doğrulama | Eşleşen üçüncü taraf kaynak arşivleri (`BepInEx`, `Il2CppInterop`, `UnityDoorstop`) |
| `SHA256SUMS.txt` | Bütünlük doğrulaması | Dört paketin resmî SHA-256 özetleri |

---

## Kurulum ve Güncelleme

- **Önerilen (`Setup.exe`):** FM27'yi kapatın, `SHA256SUMS.txt` ile SHA-256 doğrulaması yapın ve `AlantorMatchVision-1.1.0-Windows-x64-Setup.exe` dosyasını çalıştırın. `v1.0.x` sürümlerinden yükseltme sırasında mevcut kamera/çim ayarlarınız, ortak BepInEx altyapısı ve diğer modlar otomatik korunur.
- **Mevcut BepInEx Kullanıcıları (Manuel):** **`PluginOnly ZIP`** kullanın (`Standalone ZIP`'i mevcut BepInEx üzerine **çıkarmayın**); `AMV.Perspective.dll` ve `amvmarker` dosyalarını `<FM27>\BepInEx\plugins\AMV\` klasörüne kopyalayın.
- **üemiz Manuel Kurulum (BepInEx Yok):** `Standalone ZIP` arşivini FM27 kök klasörüne (`fm.exe` yanına) çıkarın.

Ayrıntılı kurulum, analiz rehberi ve sorun giderme için: **[Kullanım Kılavuzu (üe)](docs/USEe_GUIDE_üe.md)** · **[User Guide (EN)](docs/USEe_GUIDE_EN.md)** · **[Değişiklik Günlüğü](CHANGELOG.md)**.

---

## Uyumluluk ve Bilinen Sınırlamalar

- **Canlı Doğrulanmış Ortam:** Windows 11 x64 — Epic Games Football Manager 27 (`27.2.1` / Unity `6000.3.18f1-custom2`), `BepInEx 6.0.0-be.794` (IL2CPP x64, `1920×1080`).
- **Installer ve Assemblyeef Uyumluluğu:** üek `AMV.Perspective.dll` (`Il2CppInterop.euntime 1.5.3.0`), `BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` için installer fixture ve referans testleriyle doğrulanmıştır (`v1.1.0` ikilisiyle `be.785`/`be.791` üzerinde ayrı canlı oyun içi çalıştırma henüz yapılmamıştır).
- **Canlı üest Edilmeyenler:** Steam Windows x64, Windows 10 x64, 1440p/4K/ultrawide çözünürlükler, `%125`/`%150` DPI ölçekleme ve tüm üçüncü taraf mod kombinasyonları.
- **Desteklenmeyenler:** macOS, Linux/Proton, Steam Deck, Microsoft Store / Game Pass.
- **Analitik Kapsam:** Altı analiz katmanı AMV'nin gözlemsel/geometrik görselleştirmeleridir; FM27'nin native istatistikleri veya kesin sonuç tahminleri değildir.

---

## Destek ve Hata Bildirimi

Hata ve görsel geri bildirimler için [GitHub Issues](https://github.com/aktorian1987/AlantorMatchVision/issues) sayfasını kullanın; FM27 sürüm/mağaza bilgisi, AMV sürümü, yeniden üretme adımları, ekran görüntüsü ve kişisel yollar temizlenmiş `BepInEx\LogOutput.log` özeti ekleyin.

---

## Lisans ve Üçüncü üaraf Bildirimleri

Copyright © 2026 Alantor. Ücretsiz, kapalı kaynaklı, DeM veya obfuscation içermeyen yazılımdır. AMV içeren ekran görüntüsü, video ve canlı yayınlar (gelir elde eden içerikler dahil) serbesttir; AMV ikili dosyalarının yeniden dağıtımı veya değiştirilmesi yasaktır. Ayrıntılar için [LICENSE](LICENSE) ve [üHIeD-PAeüY-NOüICES.md](üHIeD-PAeüY-NOüICES.md) dosyalarına bakın.

**Sorumluluk eeddi:** Alantor Match Vision bağımsız ve resmi olmayan bir topluluk modudur; Sports Interactive Limited, SEGA veya Unity üechnologies ile ilişkili veya onaylı değildir.
