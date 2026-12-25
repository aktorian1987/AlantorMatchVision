# Alantor Match Vision (AMV) — Kullanıcı Kılavuzu (`1.0.2`)

**v1.0.2 — Uyumluluk Güncellemesi (Compatibility Update)**

`BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` (Windows x64 IL2CPP) sürümlerinde tek DLL uyumluluğu ekler ve mevcut BepInEx kurulumunuzu, ayarlarınızı ve üçüncü taraf modlarınızı koruyan dört katmanlı Kurulum Sihirbazı uyumluluk modelini sunar.

FM27'yi kapatın ve indirilen dosyayı `SHA256SUMS.txt` ile doğrulayın. Daha önce Setup kullandıysanız `1.0.2` kurucusunu çalıştırıp aynı FM27 klasörünü onaylayın. Uyumlu BepInEx (`be.785`, `be.791` veya `be.794`) üzerine manuel kurulumda `PluginOnly ZIP` içindeki `BepInEx/plugins/AMV/` klasöründeki iki dosyayı aynı konuma kopyalayın. Ayarlarınızı ve BepInEx dosyalarını koruyun. `Standalone ZIP` paketini yalnızca BepInEx bulunmayan temiz kurulumlarda kullanın.


## 1. Sistem Gereksinimleri ve Doğrulanmış Referans

- **İşletim Sistemi:** Windows 11 64-bit (x64) *(doğrulanmış referans; Windows 10 x64 henüz canlı doğrulanmamıştır)*.
- **Oyun:** Football Manager 27 (Windows x64 IL2CPP, `27.2.1` / Unity `6000.3.18f1-custom2` üzerinde doğrulandı).
- **Uyumlu Mod Altyapısı:** `BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` (Windows x64 IL2CPP) ile canlı doğrulandı. Temiz `Setup.exe` ve `Standalone ZIP` kurulumları resmî `BepInEx 6.0.0-be.794` (`commit 54792c7c`) içerir.
- **Disk Alanı:** Tam kurulum (BepInEx + `.NET 6.0.7` dahil) için ~`95 MB`; yalnızca AMV (Plugin-Only) için `< 1 MB`.
- **Desteklenmeyenler:** Microsoft Store / Game Pass, macOS, Linux/Proton ve diğer Football Manager sürümleri.

---

## 2. Kurulum Yöntemleri

> **Önemli:** Kurulum, güncelleme, onarım veya kaldırma öncesinde Football Manager 27'yi tamamen kapatın. `BepInEx\plugins\` altında asla birden fazla `AMV.Perspective.dll` kopyası bulundurmayın.

### 2.1 Önerilen Yöntem: Windows Kurulum Sihirbazı (`Setup.exe`)
1. `AlantorMatchVision-1.0.2-Windows-x64-Setup.exe` dosyasını resmi yayın kaynağından indirin ve SHA-256 değerini doğrulayın (`SHA256SUMS.txt`).
2. `Setup.exe`'yi çalıştırın (Türkçe Windows'ta otomatik Türkçe; İngilizce ve diğer tüm dillerde İngilizce açılır).
3. Lisans metnini onaylayın ve otomatik tespit edilen FM27 klasörünü kontrol edin (bulunamazsa **Gözat...** ile elle seçin).
4. **Kurulum Özeti** ekranını inceleyin:
   - **BepInEx yoksa:** `BepInEx 6.0.0-be.794` + AMV birlikte kurulur.
   - **Doğrulanmış Uyumlu BepInEx (`be.785`, `be.791`, `be.794`):** Yalnızca AMV kurulur veya güncellenir; mevcut BepInEx dosyalarınız ve diğer modlarınız korunur.
   - **Doğrulanmamış Uyumlu BepInEx 6 IL2CPP:** Sürümün canlı test edilmediği açıkça bildirilir; yalnızca açık onay kutusunu işaretlerseniz devam edilir (aksi halde hiçbir dosya değiştirilmeden güvenle iptal edilir).
   - **Uyumsuz veya eksik kurulum (Mono, 32-bit, BepInEx 5, MelonLoader, bozuk kurulum):** Dosyalarınızı korumak için kurulum güvenle durur.
   - **Çift proxy (`winhttp.dll` + `version.dll`):** İki proxy dosyasının birlikte bulunduğu bildirilir; hiçbir proxy dosyası silinmez veya değiştirilmez.
5. **Kur** ve ardından **Bitti** düğmesine tıklayın.

### 2.2 Alternatif: Standalone ZIP (BepInEx Kurulu Olmayanlar)
1. `AlantorMatchVision-1.0.2-Windows-x64-Standalone.zip` dosyasını indirin ve SHA-256 değerini doğrulayın (`SHA256SUMS.txt`).
2. Farklı bir mevcut BepInEx kurulumunun üzerine körlemesine çıkarmayın.
3. Arşivi FM27 kök klasörüne (`fm.exe` dosyasının bulunduğu dizin) çıkarın; `winhttp.dll`, `doorstop_config.ini`, `dotnet\`, `BepInEx\core\` ve `BepInEx\plugins\AMV\` doğrudan `fm.exe` yanında yer almalıdır.

### 2.3 Alternatif: Plugin-Only ZIP (Uyumlu BepInEx Kurulu Olanlar)
1. FM27 klasörünüzde uyumlu `BepInEx 6.0.0-be.785`, `6.0.0-be.791` veya `6.0.0-be.794` (Windows x64 IL2CPP) kurulu olduğundan emin olun.
2. `AlantorMatchVision-1.0.2-Windows-x64-PluginOnly.zip` dosyasını indirin ve SHA-256 değerini doğrulayın (`SHA256SUMS.txt`).
3. Aşağıdaki iki dosya FM27 klasörünüzde yer alacak şekilde çıkarın:
   - `<FM27>\BepInEx\plugins\AMV\AMV.Perspective.dll`
   - `<FM27>\BepInEx\plugins\AMV\amvmarker`

### 2.4 Güvenlik ve İmzasız Kurulum Notu
`Setup.exe` şu anda dijital imzasızdır; bu nedenle Windows SmartScreen bilinmeyen yayıncı uyarısı gösterebilir. Windows Defender, SmartScreen veya antivirüs korumasını **devre dışı bırakmayın**. İndirdiğiniz dosyaları PowerShell'de `Get-FileHash <dosya> -Algorithm SHA256` komutuyla yayınlanan SHA-256 değerleriyle doğrulayın.

---

## 3. İlk Çalıştırma ve Oyunda AMV Kullanımı

1. Football Manager 27'yi başlatın. *(BepInEx ilk kez kurulduysa ilk açılışta `BepInEx\interop\` otomatik üretileceğinden açılış birkaç saniye daha uzun sürebilir.)*
2. Bir maça girin ve **Classic 2D** maç görünümünü seçin.
3. AMV otomatik başlar. Ayar panelini açmak veya kapatmak için maç ekranının sağ üstündeki **AMV** düğmesine tıklayın.
4. Panel yalnızca **Classic 2D** görünümünde görünür; **3D**, **Taktik** ve maç dışı ekranlarda otomatik gizlenir.

### 3.1 Oyun İçi Ayarlar ve Varsayılan Değerler

| Ayar | Seçenekler | Varsayılan |
|---|---|---|
| **AMV'yi etkinleştir** | `AÇIK` / `KAPALI` | `AÇIK` |
| **Kamera açısı** | `20°` – `90°` (kaydırıcı veya `-5°`/`+5°` ile `5°` adımlar) | `35°` |
| **Projeksiyon** | `Perspektif` / `Ortografik` | `Perspektif` |
| **Kamera tarafı** | `Orijinal` / `Karşı taraf` | `Karşı taraf` |
| **Simge şekli** | `Orijinal` / `Dengeli` / `Dairesel` | `Dengeli` |
| **Simge derinliği** | `Düz` / `Hacimli` | `Hacimli` |
| **Çim görünümü** | `Orijinal` / `TV yayını (Broadcast)` | `TV yayını` |

**Otomatik Görsel İyileştirmeler (AMV İle Otomatik Çalışır):** Tribün/seyirci görünümü düzeltmesi, teknik alan/yedek kulübesi hizalaması ve yer/hava topu görsel hizalaması Classic 2D'de AMV aktifken otomatik çalışır; ayrı ayar gerektirmez.

### 3.2 Otomatik Kayıt ve Varsayılanlara Dönme
- Panelde yapılan her değişiklik anında uygulanır ve `<FM27>\BepInEx\config\com.alantor.matchvision.perspective.cfg` dosyasına otomatik kaydedilir (`.cfg` dosyasını elle düzenlemeniz gerekmez).
- Panel altındaki **Varsayılanları geri yükle** düğmesine basıp onaylayarak 7 ayarın tamamını varsayılana döndürebilirsiniz.

### 3.3 Klavye Kısayolları (İsteğe Bağlı)
Temel kullanım yöntemi oyun içi AMV panelidir. İsteğe bağlı olarak FM27 odaktayken kullanılabilen kısayollar:
- `Ctrl+Shift+F6` — AMV Açık/Kapalı
- `Ctrl+Shift+F7` / `Ctrl+Shift+F8` — Kamera açısını azalt / artır
- `Ctrl+Shift+F9` — Perspektif / Ortografik projeksiyon geçişi
- `Ctrl+Alt+F11` — Orijinal / Karşı taraf kamera geçişi
- `Ctrl+Alt+F7` — Simge şekli geçişi (`Orijinal` / `Dengeli` / `Dairesel`)
- `Ctrl+Alt+F8` — Simge derinliği geçişi (`Düz` / `Hacimli`)
- `Ctrl+Shift+F11` / `Ctrl+Shift+F12` — Görüş açısını (FOV) azalt / artır
- `Ctrl+Shift+F10` — Orijinal FM kamerasını geçici geri yükle
- `Ctrl+Alt+F10` — Varsayılan AMV ayarlarına dön

---

## 4. Güncelleme, Onarım ve Manuel ZIP Kurulumunu Aktarma

- **Güncelleme:** FM27'yi kapatıp yeni `Setup.exe`'yi çalıştırın. Mevcut AMV dosyaları otomatik yedeklenir ve `.cfg` ayarlarınız korunur.
- **Onarım:** `amvmarker` veya `AMV.Perspective.dll` eksik/değiştirilmişse `Setup.exe` bunu tespit edip **AMV Onarımı** sunar (AMV güncelken isteğe bağlı onarım kutucuğuyla da doğrulanabilir).
- **Manuel ZIP Kurulumunu Kurulum Yöneticisine Aktarma:** AMV'yi daha önce ZIP ile kurduysanız `Setup.exe` doğrulanmış dosyalarınızı algılar ve **"Mevcut AMV kurulumunu kurulum yöneticisine aktar (BepInEx ortak kalır)"** seçeneğini sunar. Bu işlem ayarlarınıza ve ortak BepInEx sahipliğine dokunmadan sahiplik kaydı ve Windows kaldırma girişini oluşturur.

---

## 5. AMV'yi Kaldırma

### 5.1 Kurulum Yöneticisi ile Kaldırma (Önerilen)
1. Football Manager 27'yi kapatın.
2. Windows **Ayarlar → Uygulamalar → Yüklü Uygulamalar** altından **Alantor Match Vision**'ı kaldırın.
3. **Adım 1 (Kaldırma Onayı):** AMV'yi kaldırmak için **Evet**, hiçbir dosyayı değiştirmeden iptal etmek için **Hayır** seçeneğine tıklayın.
4. **Adım 2 (İsteğe Bağlı Ayar Silme):** `.cfg` dosyasını da silmek isteyip istemediğiniz ayrı olarak sorulur — varsayılan seçenek **Hayır (ayarları koru)** olarak gelir.
5. **Korunanlar:** Football Manager 27 dosyaları, ortak `BepInEx` altyapısı, diğer kurulu modlar ve (varsayılan olarak) `.cfg` kullanıcı ayar dosyanız.

### 5.2 Manuel ZIP Kurulumunu Kaldırma
1. Football Manager 27'yi kapatın.
2. `<FM27>\BepInEx\plugins\AMV\` klasörünü (`AMV.Perspective.dll` ve `amvmarker`) silin.
3. Kayıtlı ayarlarınızı tutmak istemiyorsanız isteğe bağlı olarak `<FM27>\BepInEx\config\com.alantor.matchvision.perspective.cfg` dosyasını silin.
4. Başka modlar kullanıyorsanız `BepInEx\`, `dotnet\` ve `winhttp.dll` dosyalarına dokunmayın.

---

## 6. Bilinen Sınırlamalar

- **Doğrulanmış Kapsam:** Epic Games FM27 (Windows 11 x64, `27.2.1` / Unity `6000.3.18f1-custom2`) üzerinde `BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` ile canlı doğrulanmıştır. Steam Windows x64, Windows 10 x64, üçüncü taraf mod paketi kombinasyonları, FMAE eşzamanlı canlı kullanım ve `125%`/`150%` canlı Windows DPI ölçekleme henüz canlı doğrulanmamıştır.
- **Stadyum ve Çözünürlük Çeşitliliği:** `1920×1080` (`16:9`) çözünürlükte iki farklı stadyumda doğrulanmıştır; küçük/açık üçüncü stadyum ve ultrawide/4K canlı UI doğrulaması beklenmektedir.
- **Eksik `amvmarker` Yedek Davranışı:** `amvmarker` eksik veya gelecekteki bir Unity sürümüyle uyumsuz olursa AMV güvenli şekilde `Düz` simge profiline düşer; kamera ve arayüz çalışmaya devam eder.
- **Görsel Kapsam Sınırı:** Tıklama düzeltmesi saha dikdörtgeni içinde uygulanır; `BallPreview` yalnızca `Dengeli` simge şeklinde etkindir (`GroundBallAlignment` tüm şekillerde çalışır).

---

## 7. Sorun Giderme ve SSS

- **Maç ekranında AMV düğmesi görünmüyor:** **Classic 2D** görünümünde olduğunuzdan emin olun (3D veya Taktik değil) ve `<FM27>\BepInEx\LogOutput.log` dosyasında `Loading [AMV Perspective 1.0.2]` satırını kontrol edin.
- **Kurulum Sihirbazı doğrulanmamış BepInEx uyarısı veriyor veya kurulumu engelliyor:** AMV, `BepInEx 6.0.0-be.785`, `6.0.0-be.791` ve `6.0.0-be.794` (x64 IL2CPP) ile canlı doğrulanmıştır. Teknik ön koşulları sağlayan diğer BepInEx 6 x64 IL2CPP sürümlerinde kurulum yalnızca açık onayınızla devam eder; Mono, 32-bit, BepInEx 5, MelonLoader ve eksik/bozuk kurulumlar dosyalarınızı korumak için engellenir.
- **Çift proxy uyarısı (`winhttp.dll` ve `version.dll`):** FM27 klasöründe her iki proxy dosyası da bulunmaktadır (çoklu mod ortamlarında görülebilir). AMV hiçbir proxy dosyasını silmez veya değiştirmez; yükleyici çakışması yaşarsanız mevcut modlarınızın hangi proxy dosyasını beklediğini kontrol edin.
- **Kurulum Sihirbazı FM27 çalışıyor diyor:** Football Manager 27'yi normal şekilde kapatıp birkaç saniye bekledikten sonra tekrar deneyin.
- **AMV kayıt dosyalarını veya maç sonuçlarını etkiler mi?** Hayır. AMV yalnızca Classic 2D görsel çizimini değiştirir; kayıt dosyalarına ve maç simülasyonuna müdahale etmez.
- **AMV için FMAE gerekli mi?** Hayır. AMV, FMAE'den tamamen bağımsızdır.
- **Hata bildirirken hangi bilgiler gerekir?** FM27 platformu ve sürümü, Windows sürümü, BepInEx sürümü, AMV sürümü (`1.0.2`), hatanın yeniden üretim adımları, görsel bir sorunsa ekran görüntüsü ve `<FM27>\BepInEx\LogOutput.log` dosyası.
