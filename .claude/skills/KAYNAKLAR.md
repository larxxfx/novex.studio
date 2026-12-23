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

## 22 Aralık 2026 eklemeleri (sosyal medya ve tarayıcı)

| Beceri | Kaynak | Sürüm (commit) | Lisans |
|---|---|---|---|
| playwright-cli | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) `skills/playwright-cli` | `e21cc1f` (2026-12-21) | Apache-2.0, `LICENSE-playwright-cli` |
| social-media-manager, social-media-analyzer | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) `marketing-skill/skills` | `40b19f3` (2026-12-03) | MIT, `LICENSE-claude-skills` |

- `playwright-cli` tarayıcıyı komut satırından açar, sayfada gezer, tıklar, form doldurur, ekran görüntüsü ve sayfa videosu alır. Komut `@playwright/cli` npm paketinden gelir; oturumda yoksa `npx -y @playwright/cli@0.1.27 <komut>` ile çalıştırılır. Chromium kurulu olmayan oturumda çalışmaz; o zaman `webapp-testing` veya oturumun kendi tarayıcı araçları kullanılır. 22 Aralık'ta denenen bulut makinesinde komut kuruldu ve çalıştı, tarayıcı olmadığı için sayfa açılamadı.
- `playwright-cli` ile bir hesaba giriş yapmadan, form göndermeden, paylaşım veya satın alma yapmadan önce Emir'e sorulur. Sosyal medya sitelerinde kazıma (toplu veri çekme) yapılmaz; rakamlar Emir'in verdiği dışa aktarımlardan veya vidIQ bağlantısından alınır.
- `social-media-manager` içerik takvimi, platform stratejisi ve takipçi büyütme planı çıkarır; `social-media-analyzer` etkileşim oranı, erişim ve platform karşılaştırması yapar. İkisinin betikleri yalnızca Python standart kütüphanesini kullanır, ağa çıkmaz, hiçbir şey paylaşmaz.
- Bu becerilerde başka bir düzenleme yapılmadı; güncellemek için aynı kaynaktan yeniden kopyalayın.

## Cook (22 Aralık 2026, yalnızca elle çağrılır)

| Beceri | Kaynak | Sürüm (commit) | Lisans |
|---|---|---|---|
| cook | [Leonxlnx/cook](https://github.com/Leonxlnx/cook) | `5e321f1` (2026-12-19) | MIT, `LICENSE-cook` |

- Tek değişiklik: `SKILL.md` ön bilgisine `disable-model-invocation: true` eklendi; beceri yalnızca `/cook` yazınca çalışır, Claude kendiliğinden başlatmaz.
- Referans görsellere karşı turlar halinde yapar, puanlar ve düzeltir; 10-40 saat çalışacak şekilde tasarlandı ve kullanım limitini hızlı harcar. `scripts/side-by-side.mjs` yalnızca yerel ffmpeg çalıştırır, ağa çıkmaz.
- Becerinin "intake sonrası soru sorma" ve BRIEF içindeki yayın izni kuralları bu deponun onay kurallarını değiştirmez: yayın, birleştirme, canlıya alma, ödeme ve silme yine Emir'in onayıyla olur.

## 23 Aralık 2026 eklemeleri (video araçları)

| Beceri | Kaynak | Sürüm (commit) | Lisans |
|---|---|---|---|
| brainstorming, writing-plans, executing-plans, subagent-driven-development, test-driven-development, systematic-debugging, verification-before-completion, requesting-code-review | [obra/superpowers](https://github.com/obra/superpowers) `skills/` | `522986d` (2026-12-22) | MIT, `LICENSE-superpowers` |
| graphify | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) `skills/graphify` | `2229fd5` (2026-12-20) | Apache-2.0 (eski katkılar MIT), `LICENSE-graphify` |
| caveman | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) `skills/caveman` | `95227c7` (2026-12-23) | Apache-2.0 (eski katkılar MIT), `LICENSE-caveman` |
| ponytail, ponytail-review | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) `skills/` | `c018488` (2026-12-14) | MIT, `LICENSE-ponytail` |
| andrej-karpathy-skills (eklenti, kopyalanmadı) | [larxxfx/andrej-karpathy-skills](https://github.com/larxxfx/andrej-karpathy-skills) (multica-ai kopyası) | `2c60614` sabit, `.claude/settings.json` | Kaynak depoda lisans yok; bu yüzden metni kopyalanmadı, eklenti olarak açıldı |

- Yalnızca beceri dosyaları alındı. Bu araçların eklenti sürümlerindeki kancalar (her oturum, her istem veya her araç çağrısında çalışan komutlar), graphify'ın MCP sunucusu ve ponytail'ın görev tablosu ile webhook özelliği alınmadı.
- Tek değişiklik: `graphify` ve `caveman` becerilerinin ön bilgisine `disable-model-invocation: true` eklendi; yalnızca `/graphify` ve `/caveman` ile çalışırlar. Diğer dosyalar değiştirilmedi.
- `graphify` ilk çalışmada `graphifyy` Python paketini (PyPI, Python 3.11+) kurar. Kod grafiği tamamen yereldir ve ücretsizdir; belge, PDF ve görsel için oturumun modelini kullanır. Çıktı `graphify-out/` klasörüne yazılır. Çıktıdaki Graphify Cloud önerisi ücretlidir ve kullanılmaz.
- `caveman` kapalıyken hiçbir etkisi yoktur; açıkken yanıtları kısaltır, kod ve hata metinlerini olduğu gibi bırakır.
- Superpowers becerileri kancasız kopyalandı; eklentinin oturum başında büyük harfli uyarı metni yükleyen kancası alınmadı. Becerilerdeki `superpowers:<ad>` atıfları bu klasördeki `<ad>` becerisini gösterir; burada olmayanlar (ör. `finishing-a-development-branch`) atlanır. `brainstorming` ve `writing-plans` belgelerini `docs/superpowers/` altına yazar.
- claude-mem kurulmadı: her araç çağrısında çalışan kancalar ve arka planda yerel bir sunucu ister, oturum özetleri için ek model kullanımı harcar; bulut oturumunda veritabanı oturumla silinir. Emir'in kararı bekleniyor.
