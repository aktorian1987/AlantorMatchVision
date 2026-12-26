# Alantor Match Vision (AMV) — Kullanıcı Kılavuzu (`1.1.0`)

**v1.1.0 — The Tactical Evolution Update**  
*Classic 2D. Reimagined.* — *New visuals. Deeper insights. A new match experience.*

Alantor Match Vision `v1.1.0`; hacimli **Alantor Solid** 3D oyuncu simgelerini, anlık **Oyuncu Simgesi Boyutu** (`%50`–`%150`) ve **Top Boyutu** (`%50`–`%200`) ayarlarını, yumuşak zemin gölgeli otomatik **Oyuncu Zıplama Animasyonu**nu, native üst çubuk entegrasyonunu ve **altı isteğe bağlı saha üzeri canlı analiz katmanını** sunar.

> **Yalnızca Görsel ve Analitik Sunum:** AMV yalnızca Classic 2D görsel sunumunu ve gözlemsel saha üzeri grafikleri üretir. Maç motoru simülasyonunu, oyuncu özelliklerini, taktik hesaplamalarını, maç sonuçlarını veya kayıt dosyalarını **değiştirmez**.

---

## 1. Sistem Gereksinimleri ve Doğrulanmış Uyumluluk

- **İşletim Sistemi:** Windows 11 64-bit (`x64`) *(canlı doğrulanmış referans; Windows 10 `x64` henüz canlı test edilmemiştir)*.
- **Oyun:** Football Manager 27 (`Windows x64` IL2CPP; Epic Games `27.2.1` / Unity `6000.3.18f1-custom2` üzerinde doğrulandı).
- **Mod Altyapısı (`BepInEx 6` IL2CPP x64):**
  - **Installer Tarafından Doğrulanmış Uyumlu Sürümler:** `BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` (Windows x64 IL2CPP). Temiz `Setup.exe` ve `Standalone ZIP` kurulumları resmî `BepInEx 6.0.0-be.794` (`commit 54792c7c`) içerir.
  - **Derleme ve AssemblyRef Uyumluluğu:** `AMV.Perspective.dll`, sabitlenmiş `Il2CppInterop.Runtime 1.5.3.0` referanslarıyla derlenir.
  - **Canlı vs. Fixture Ayrımı:** Final `v1.1.0` gerçek Setup yükseltmesi ve davranışsal olarak özdeş `v1.1.0-rc.1` canlı maç testi **Epic Games FM27 (Windows 11 x64) + `BepInEx 6.0.0-be.794`** ortamında doğrulanmıştır. `v1.1.0` için `be.785` ve `be.791` uyumluluğu installer fixture testleri ve sabit `AssemblyRef` kontrolüyle doğrulanmıştır (önceki `v1.0.2` sürümünde canlı test edilmiştir; `v1.1.0` ikilisiyle ayrı canlı çalıştırma yapılmamıştır).
  - **Canlı Test Edilmeyenler:** Steam Windows x64, Windows 10 x64, ultrawide/1440p/4K çözünürlükler, `%125`/`%150` DPI ölçekleme ve tüm üçüncü taraf mod kombinasyonları.
- **Desteklenmeyen Platformlar:** macOS, Linux/Proton, Steam Deck, Microsoft Store / Game Pass ve diğer Football Manager sürümleri.
- **Disk Alanı:** Temiz Standalone/Setup kurulumu (BepInEx + `.NET 6.0.7` dahil) ~`95 MB`; yalnızca Plugin-Only için `< 1 MB`.

---

## 2. Kurulum, Güncelleme ve Kaldırma

> **Önemli:** Kurulum, güncelleme, onarım veya kaldırma öncesinde Football Manager 27'yi tamamen kapatın. `BepInEx\plugins\` altında asla birden fazla `AMV.Perspective.dll` kopyası bırakmayın.

### 2.1 Önerilen Yöntem: Windows Kurulum Sihirbazı (`Setup.exe`)
1. Football Manager 27'yi kapatın.
2. `AlantorMatchVision-1.1.0-Windows-x64-Setup.exe` dosyasını resmî yayın sayfasından indirin ve `SHA256SUMS.txt` ile SHA-256 doğrulaması yapın.
3. `Setup.exe`'yi çalıştırın (Türkçe Windows'ta otomatik Türkçe, diğer dillerde İngilizce açılır).
4. Otomatik tespit edilen FM27 klasörünü doğrulayın (Epic Games ve Steam yol tespiti desteklenir; gerekirse **Gözat...** ile elle seçin).
5. **Kurulum Özeti** ekranını inceleyin:
   - **BepInEx yoksa:** Resmî `BepInEx 6.0.0-be.794` + AMV `v1.1.0` kurulur.
   - **Doğrulanmış Uyumlu BepInEx (`be.785`, `be.791`, `be.794`):** Yalnızca AMV kurulur veya güncellenir; mevcut BepInEx dosyaları, `.cfg` ayarları ve diğer modlar korunur.
   - **Doğrulanmamış BepInEx 6 IL2CPP:** Açık uyarı gösterilir ve yalnızca bilinçli onayınızla devam edilir (varsayılan güvenli iptal).
   - **Uyumsuz veya eksik loader (Mono, 32-bit, BepInEx 5, MelonLoader, bozuk kurulum):** Hiçbir dosyaya dokunulmadan güvenle engellenir.
   - **Çift proxy (`winhttp.dll` + `version.dll`):** Uyarı gösterilir; hiçbir proxy dosyası silinmez veya değiştirilmez.
6. **Kur** ve ardından **Bitti** düğmesine tıklayın.

### 2.2 Alternatif: Standalone ZIP (BepInEx Kurulu Olmayan Temiz Kurulum)
1. `AlantorMatchVision-1.1.0-Windows-x64-Standalone.zip` dosyasını indirin ve SHA-256 doğrulaması yapın (`SHA256SUMS.txt`).
2. Mevcut bir BepInEx kurulumunun üzerine **çıkarmayın** — bunun yerine `PluginOnly ZIP` veya `Setup.exe` kullanın.
3. Arşivi FM27 kök klasörüne (`fm.exe` yanına) çıkarın (`winhttp.dll`, `doorstop_config.ini`, `dotnet\`, `BepInEx\core\` ve `BepInEx\plugins\AMV\` doğrudan `fm.exe` ile aynı dizinde olmalıdır).

### 2.3 Alternatif: Plugin-Only ZIP (Uyumlu BepInEx Kurulu Olanlar)
1. FM27 klasörünüzde uyumlu `BepInEx 6.0.0-be.785`, `6.0.0-be.791` veya `6.0.0-be.794` (Windows x64 IL2CPP) bulunduğunu doğrulayın.
2. `AlantorMatchVision-1.1.0-Windows-x64-PluginOnly.zip` dosyasını indirin ve SHA-256 doğrulaması yapın (`SHA256SUMS.txt`).
3. Aşağıdaki iki dosya tam olarak şu konuma gelecek şekilde çıkarın:
   - `<FM27>\BepInEx\plugins\AMV\AMV.Perspective.dll`
   - `<FM27>\BepInEx\plugins\AMV\amvmarker`

### 2.4 Eski AMV Sürümlerinden Güncelleme (`v1.0.0` / `v1.0.1` / `v1.0.2`)
- FM27'yi kapatıp `AlantorMatchVision-1.1.0-Windows-x64-Setup.exe` dosyasını çalıştırın (veya `PluginOnly ZIP` içindeki iki dosyayı `BepInEx\plugins\AMV\` konumuna kopyalayın).
- Mevcut kamera açısı, projeksiyon, kamera tarafı, çim görünümü ve AMV etkinlik ayarlarınız otomatik korunur.
- Yeni `v1.1.0` ayarları güvenli varsayılanlarıyla başlar (`Oyuncu Simgesi Boyutu: %100`, `Top Boyutu: %100`, altı analiz katmanı `Kapalı`). Eski `Shape` ve `Depth` anahtarları yeni Solid simgeleri etkilemez.

### 2.5 SHA-256 Doğrulaması ve İmzasız Kurulum Bildirimi
`Setup.exe` dijital olarak imzalanmadığından Windows SmartScreen bilinmeyen yayıncı uyarısı gösterebilir. Windows Defender veya SmartScreen'i **devre dışı bırakmayın**. İndirilen dosyaları PowerShell ile doğrulayın:
```powershell
Get-FileHash .\AlantorMatchVision-1.1.0-Windows-x64-Setup.exe -Algorithm SHA256
```
Çıktıyı `SHA256SUMS.txt` ile karşılaştırın.

### 2.6 Kaldırma (Uninstall)
- **Kurulum Yöneticisi ile (Önerilen):** Windows **Ayarlar → Uygulamalar → Yüklü Uygulamalar → Alantor Match Vision** → **Kaldır**. Kaldırmayı onaylayın; `.cfg` ayar dosyanızı silme seçeneği ayrı bir adımda sorulur (varsayılan **Hayır / Ayarları koru**). FM27 dosyaları, ortak BepInEx ve diğer modlar korunur.
- **Manuel ZIP:** Yalnızca `<FM27>\BepInEx\plugins\AMV\` klasörünü silin. Başka modlar kullanıyorsanız ortak `BepInEx\`, `dotnet\` ve `winhttp.dll` dosyalarına dokunmayın.

---

## 3. AMV Ayar Paneli

Classic 2D maç görünümünde üst sağdaki native FM27 maç kontrollerinin hemen solunda **Analiz** ve **AMV** düğmeleri yer alır. İki düğme de 3D, Taktik ve maç dışı ekranlarda otomatik gizlenir.

| Ayar | Aralık / Seçenekler | Varsayılan |
|---|---|---|
| **AMV'yi Etkinleştir** | `AÇIK` / `KAPALI` | `AÇIK` |
| **Kamera Açısı** | `20°` – `90°` (`5°` adımlar) | `35°` |
| **Projeksiyon** | `Perspektif` / `Ortografik` | `Perspektif` |
| **Kamera Tarafı** | `Orijinal` / `Karşı Taraf` | `Karşı Taraf` |
| **Oyuncu Simgesi Boyutu** | `%50` – `%150` (`%10` adımlar, 11 kademe) | `%100` |
| **Top Boyutu** | `%50` – `%200` (`%10` adımlar) | `%100` |
| **Çim Görünümü** | `Orijinal` / `TV Yayını (Broadcast)` | `TV Yayını` |

### Otomatik Özellikler (Ayrı Anahtar Gerektirmez)
- **Alantor Solid 3D Oyuncu Simgeleri:** Takım renginin koyu tonlu yan gövdesine, perspektif telafili forma numaralarına ve hafif hacimli iki ayaklı native yön göstergelerine sahip Solid görünümü AMV açıkken otomatik uygulanır.
- **Otomatik Forma Uyumlu Renkler:** Saha oyuncuları, kaleciler ve yedekler aktif maç formalarına otomatik uyum sağlar; hakemler ve teknik ekip özgün FM27 renklerini korur.
- **Otomatik Oyuncu Zıplama Animasyonu:** Hava topları ve kafa vuruşlarında oyuncu simgeleri FM27'nin native 3D iskelet yüksekliğine göre gerçek zamanlı yükselir ve yumuşak dairesel zemin gölgesi oluşturur. Yapay zıplama üretilmez.
- **Otomatik Görsel Hizalamalar:** Tribün görünümü, teknik alan / yedek kulübesi ve yer/hava topu hizalamaları otomatik çalışır.

### Otomatik Kayıt ve Varsayılanlara Dönme
- Her değişiklik maç sırasında anlık uygulanır ve `<FM27>\BepInEx\config\com.alantor.matchvision.perspective.cfg` dosyasına otomatik kaydedilir.
- Tüm AMV görsel ayarlarını sıfırlamak için paneldeki **Varsayılanlara Dön** düğmesini kullanın.

---

## 4. Saha Üzeri Canlı Analiz Paneli

Bağımsız canlı analiz panelini açmak için üst sağ maç çubuğundaki **Analiz** düğmesine tıklayın. Altı analiz katmanının tamamı varsayılan olarak **Kapalı** başlar, bağımsız olarak açılıp kapatılabilir, katman bazlı **Opaklık** ayarına sahiptir ve **Analiz Varsayılanlarına Dön** ile sıfırlanabilir.

> **Önemli Analitik Not:** Altı katmanın tamamı AMV tarafından canlı/geçmiş FM27 saha koordinatları ve maç olaylarından hesaplanan gözlemsel veya geometrik görselleştirmelerdir. FM27'nin resmî native istatistikleri, gizli taktik talimatları veya kesin sonuç tahminleri değildir ve kesinlikle gelecekteki maç verilerini kullanmaz.

### 4.1 Geçmiş Isı Haritası (`Tam Maç` / `Son 45 dk` / `Son 30 dk` / `Son 15 dk`)
- **Ne gösterir:** Ev Sahibi, Deplasman veya İki Takım için birikimli oyuncu yoğunluğunu P98 yumuşak normalizasyonuyla doğrudan saha üzerinde gösterir (kaleci yoğunluğunun saha oyuncularının hareket bölgelerini bastırmasını önler).
- **Veri kapsamı:** İzleme modundan bağımsız olarak (Önemli Anlar, Genişletilmiş, Kapsamlı veya Tam Maç) başlama vuruşundan mevcut açıklanmış maç dakikasına kadar **tüm maç geçmişini** kapsar — katman maç ortasında açılsa bile geçmiş veriyi gösterir.
- **Zaman aralığı:** **Tam Maç** (varsayılan), **Son 45 dk**, **Son 30 dk** ve **Son 15 dk** (maç dakikası cinsinden) arasında geçiş yapılabilir. Maçın ilk dakikalarında mevcut gerçekleşen süre esas alınır.

### 4.2 Diziliş Alanı (Convex Hull)
- **Ne gösterir:** Takımın aktif saha oyuncularını (kaleci, yedek, hakem ve teknik ekip hariç) çevreleyen canlı geometrik poligonu, kaplanan alanı (`m²`), genişliği ve derinliği gösterir.
- **Nasıl yorumlanır:** Takımın anlık sıkışıklığını ve sahaya yayılımını gösterir; topa sahip olma veya alan kontrolü yüzdesi değildir.

### 4.3 Taktik Hatlar
- **Ne gösterir:** Savunma, orta saha ve hücum hatlarını hücum yönüne dik çizgilerle, takım blok uzunluğu ve hatlar arası mesafelerle birlikte gösterir.
- **Nasıl yorumlanır:** Oyuncuları sabit bir formasyona (4-4-2, 4-3-3 vb.) zorlamadan anlık saha konumlarına göre gruplar. Gözlemlenen konumsal hatlardır; gizli FM taktik talimatları değildir.

### 4.4 Alan Kontrolü (Pitch Control)
- **Ne gösterir:** Ev sahibi (sıcak kırmızı) ve deplasman (soğuk mavi/camgöbeği) için organik sınırlı, ince çapraz taramalı anlık geometrik alan kontrolü bölgelerini ve yüzdelerini gösterir.
- **Nasıl yorumlanır:** Saha üzerindeki bölgelerin o an hangi takımın oyuncuları tarafından geometrik olarak daha yakın/etkin kontrol edildiğini tahmin eder.

### 4.5 Hücum Yönü (Attack Direction)
- **Ne gösterir:** Maç geneli Sol Kanat / Merkez / Sağ Kanat hücum koridoru yüzdelerini saha düzlemine paralel oklar ve perspektif hizalı yüzdelerle gösterir.
- **Veri kapsamı:** İzleme modundan bağımsız olarak açıklanmış FM27 maç olayları, geçmiş top konumları ve devre arası yön normalizasyonu ile hesaplanır. Maç başında henüz yeterli hücum örneği oluşmadıysa yanıltıcı yüzde yerine kompakt veri bekleniyor göstergesi sunulur.

### 4.6 Açık Pas Yolları (Open Passing Lanes)
- **Ne gösterir:** Topa sahip oyuncudan uygun takım arkadaşlarına uzanan en fazla dört anlık geometrik pas koridorunu top sürme sürekliliğiyle birlikte gösterir.
- **Nasıl yorumlanır:** Rakip oyuncuların pas segmentine yakınlığına göre geometrik koridor açıklığını görselleştirir. Kesin pas başarı olasılığı veya FM maç motoru kararı değildir; top boştayken, havadayken, oyun dışındayken veya ikili mücadelede belirsizken çizgiler otomatik gizlenir.

---

## 5. Sorun Giderme

- **AMV veya Analiz düğmesi görünmüyor:** Maç içinde **Classic 2D** görünümünde olduğunuzdan emin olun (3D veya Taktik görünümünde gizlenir) ve `BepInEx\plugins\AMV\AMV.Perspective.dll` dosyasının tek kopya olduğunu doğrulayın.
- **Yanlış maç görünümü:** Maç içi kamera seçicisinden **Classic 2D** görünümüne geçin.
- **Uyumsuz veya eksik BepInEx:** `Setup.exe` ile FM27 klasörünüzü kontrol edin; temiz oyunda resmî `BepInEx 6.0.0-be.794` kurun veya `be.785` / `be.791` / `be.794` x64 IL2CPP kullandığınızı doğrulayın.
- **Diğer modlarla olası çakışmalar:** AMV diğer modlara veya ortak BepInEx dosyalarına müdahale etmez. Görsel/UI çakışması şüphesinde geçici olarak yalnızca AMV ile test ederek kaynağı izole edebilirsiniz.
- **Analiz verisi henüz oluşmadı:** Maçın başlangıcında veya henüz hücum olayı gerçekleşmeden önce Hücum Yönü veya Geçmiş Isı Haritası kısa süre veri birikmesini bekleyebilir.
- **Performans hassasiyeti:** Altı analiz katmanı birbirinden bağımsızdır ve kapalıyken hesaplama yapmaz. Sisteminizde performans hassasiyeti olursa kullanmadığınız katmanları tek tek kapatabilirsiniz.
- **Güvenli yeniden kurulum ve onarım:** FM27'yi kapatıp `Setup.exe`'yi tekrar çalıştırarak ayarlarınızı kaybetmeden `AMV.Perspective.dll` ve `amvmarker` dosyalarını onarabilirsiniz.
- **Sorun bildirimi:** [GitHub Issues](https://github.com/aktorian1987/AlantorMatchVision/issues) üzerinden FM27 sürüm/platform bilginiz, AMV sürümünüz, yeniden üretme adımları, ekran görüntüsü ve kişisel yollar temizlenmiş `BepInEx\LogOutput.log` özeti ile bildirim açabilirsiniz.
