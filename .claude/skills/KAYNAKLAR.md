# Bu klasördeki becerilerin kaynağı

Beceriler değiştirilmeden kopyalandı. Güncellemek için aynı kaynaktan yeniden kopyalayın; yerinde düzenlemeyin. Bu dosyalar `/plugin` gerektirmeden her Claude Code oturumunda (iPad bulut oturumu dahil) otomatik yüklenir.

| Beceri | Kaynak | Sürüm (commit) | Lisans |
|---|---|---|---|
| yt-package, yt-retention, yt-shorts, yt-viral, yt-script, yt-edit | [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | `a2feb21` (2026-09-16) | MIT, `LICENSE-youtube-agent-skill` |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer) | `772ddef` (2026-12-20) | MIT, `LICENSE-humanizer` |

Notlar:
- YouTube becerileri yalnızca yazar ve analiz eder; hiçbir şey yüklemez, API anahtarı istemez. Python betikleri yalnızca standart kütüphaneyi kullanır.
- `yt-script` ve `yt-edit`, `yt-shorts`, `yt-viral` ve `yt-retention` bunların dosyalarını kullandığı için eklendi. Üretim akışı için asıl beceri hesaptaki NØVEX prodüksiyon becerisidir; `yt-script` onun yerine geçmez.
- `yt-viral` için veri herkese açık listelerden toplanır; giriş yapılmış oturum veya hesap bilgisi kullanılmaz (becerinin kendi kuralı).
- `humanizer` yalnızca İngilizce metin içindir: senaryo, başlık, açıklama.
