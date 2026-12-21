# Bu klasördeki becerilerin kaynağı

Beceriler değiştirilmeden kopyalandı. Güncellemek için aynı kaynaktan yeniden kopyalayın; yerinde düzenlemeyin. Bu dosyalar `/plugin` gerektirmeden her Claude Code oturumunda (iPad bulut oturumu dahil) otomatik yüklenir.

| Beceri | Kaynak | Sürüm (commit) | Lisans |
|---|---|---|---|
| yt-package, yt-retention, yt-shorts, yt-viral, yt-script, yt-edit | [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | `a2feb21` (2026-09-16) | MIT, `LICENSE-youtube-agent-skill` |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer) | `772ddef` (2026-12-20) | MIT, `LICENSE-humanizer` |
| frontend-design, webapp-testing | [anthropics/skills](https://github.com/anthropics/skills) | `c82f95b` (2026-12-04) | Apache-2.0, her klasörde `LICENSE.txt` |
| claude-md-improver, `/revise-claude-md` komutu (`.claude/commands/`) | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) `plugins/claude-md-management` | `c9308d8` (2026-12-18) | Apache-2.0, `LICENSE-claude-md-management` |
| insecure-defaults (eklenti, kopyalanmadı) | [trailofbits/skills](https://github.com/trailofbits/skills) | `.claude/settings.json` içinde etkin | CC-BY-SA-4.0 |
| copywriting, social, product-marketing, offers | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `90606af` (2026-12-17) | MIT, `LICENSE-marketingskills` |

Notlar:
- YouTube becerileri yalnızca yazar ve analiz eder; hiçbir şey yüklemez, API anahtarı istemez. Python betikleri yalnızca standart kütüphaneyi kullanır.
- `yt-script` ve `yt-edit`, `yt-shorts`, `yt-viral` ve `yt-retention` bunların dosyalarını kullandığı için eklendi. Üretim akışı için asıl beceri hesaptaki NØVEX prodüksiyon becerisidir; `yt-script` onun yerine geçmez.
- `yt-viral` için veri herkese açık listelerden toplanır; giriş yapılmış oturum veya hesap bilgisi kullanılmaz (becerinin kendi kuralı).
- `humanizer` yalnızca İngilizce metin içindir: senaryo, başlık, açıklama.
- `insecure-defaults` `.claude/settings.json` ile eklenti olarak yükleniyor; iPad bulut oturumunda yüklendiği henüz denenmedi. Çok sayıda paralel tarama yaptığı için yalnızca güvenlik ayarlarına dokunan işlerde çalıştırılır.
- Pazarlama becerilerinin kaynak deposu ücretli araçlar da öneriyor; bunlar kullanılmadan önce Emir'e sorulur.
