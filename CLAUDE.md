# CLAUDE.md — novex.studio

Bu depo NØVEX'in (Türkçe, sinematik, belgesel tarzı dikey video kanalı) Claude × ChatGPT ortak üretim alanıdır.
Önce `README.md` ve `CALISMA_DUZENI.md` dosyalarını izle; bu dosya yalnızca Claude'a özgü kuralları özetler.

## Rol
Claude üretim ve teknik tarafı yürütür: senaryo taslağı, görsel/video, ses işleme ve hizalama, kurgu, ses tasarımı,
render, teknik QC ve yayın paketi. ChatGPT eleştirir ve doğrular (`inceleme_chatgpt.md`). Son onay Emir'dedir.

## Kesin kurallar
- **Yayın yok:** YouTube, TikTok, Instagram'a yükleme, paylaşım, silme veya değiştirme Emir'in açık onayı olmadan yapılmaz.
- **Gizli bilgi yok:** API anahtarı, token, parola, imzalı bağlantı (`Signature=`, `oobCode=`) depoya yazılmaz. Commit'ten önce tara.
- **Büyük dosya yok:** MP4/WAV/MP3/MOV depoya girmez (`.gitignore`). Depoda QC raporu, kontrol kareleri ve SHA-256 durur.
- **Doğruluk:** Her rakamın `02_kaynaklar.md`'de kaynağı olur; doğrulanmamış iddia ⚠️ ile işaretlenir; varsayım gerçek gibi sunulmaz.
- **Ödeme yok:** Ücretli servis, kredi veya abonelik Emir'in izni olmadan kullanılmaz; Descript yükseltme bağlantısı açılmaz. Descript dışa aktarımları `private`. ElevenLabs askıda (`marka/SESLENDIRME.md`).
- **Ses lisansı:** Ana anlatıcılar YUSUF (bilim/teknoloji/tarih/doğa/keşif) ve ZEYNEP (gizem/hikâye/SON SİNYAL), Descript AI Speech; Emir'in sesi yalnızca yedek. Bir videoda anlatıcı sebepsiz değişmez; hata olursa diğer sese geçmeden raporla. Ticari lisans doğrulanana kadar Yusuf/Zeynep yayına uygun değil. Yerel TTS yalnızca taslaktır; `ses/LISANS.txt` `yayin_uygun: evet` olmadan video yayına hazır sayılmaz (`qc.py --lisans`).
- **Dürüst rapor:** Yapılmayan render, yükleme veya kontrol yapılmış gibi yazılmaz.

## Teknik standart (kısa)
1080×1920 · 30 FPS · H.264 High · yuv420p · Rec.709 etiketli · AAC 48 kHz · −14 LUFS · true peak ≤ −1 dBTP ·
metinler x 140–940, y < 1520 · konuşma fonun ≥ 12 dB üstünde · siyah/donuk kare yok. Kontrol: `python3 araclar/qc.py <video.mp4>`.

## Beceriler
`.claude/skills/` altında YouTube paketleme ve analiz becerileri (`yt-package`, `yt-retention`, `yt-shorts`, `yt-viral`, `yt-script`, `yt-edit`) ile İngilizce metin düzeltme becerisi `humanizer` var. Kaynak ve lisanslar: `.claude/skills/KAYNAKLAR.md`. Ayrıca `frontend-design`, `webapp-testing`, `claude-md-improver`, `/insecure-defaults:audit` ve pazarlama becerileri (`copywriting`, `social`, `product-marketing`, `offers`) var. 22 Aralık'ta `playwright-cli` (tarayıcı) ile `social-media-manager` ve `social-media-analyzer` (sosyal medya takvimi ve rakam analizi) eklendi. Bu beceriler hiçbir şey yayınlamaz; yayın kuralı aynen geçerlidir.
- Bu depodaki hazır beceriler sormadan kullanılır. İş bir beceriye uyuyorsa çağır, kullanıcıdan ayrıca izin isteme: arayüz için `frontend-design`, tarayıcıda kontrol için `webapp-testing`, CLAUDE.md bakımı için `claude-md-improver` ve `/revise-claude-md`, varsayılan ayar güvenliği için `/insecure-defaults:audit`, YouTube paketleme ve analiz için `yt-*`, İngilizce metin için `humanizer`, pazarlama metni için `copywriting`, `social`, `product-marketing`, `offers`, tarayıcıda gezinme, ekran görüntüsü ve sayfa kaydı için `playwright-cli`, sosyal medya takvimi ve stratejisi için `social-media-manager`, sosyal medya rakamlarını değerlendirmek için `social-media-analyzer`. Bu, yukarıdaki onay kurallarını (birleştirme, canlıya alma, migration, yayın, ödeme) değiştirmez.

## Commit
- Doğrudan `main`; küçük ve ayrık commit'ler; mesaj biçimi `[claude] <video veya alan>: <ne>`.
- Her oturum sonunda `GUNLUK.md`'ye bir satır.
- ChatGPT/Codex dalları (`chatgpt/...`) Claude tarafından birleştirilmez; Emir birleştirir.

- `cook` yalnızca Emir `/cook` yazınca çalışır; sormadan kullanılan beceriler listesinde değildir. Uzun ve pahalı çalıştığı için kendiliğinden başlatma ya da önerme. Yayın, birleştirme ve canlıya alma için onay kuralları Cook çalışırken de geçerli.

## Video araçları (23 Aralık 2026)
Kaynak ve lisanslar `.claude/skills/KAYNAKLAR.md` dosyasında. Bunlar da temel setin parçası; iş uyuyorsa sormadan kullanılır (graphify ve caveman hariç, onlar yalnızca Emir yazınca çalışır).
- Superpowers akışı: yeni özellik veya büyük değişiklikte `brainstorming` → `writing-plans` → `test-driven-development` → `executing-plans` → `requesting-code-review` → `verification-before-completion`; hata ayıklamada `systematic-debugging`. Küçük işte akış atlanır. `subagent-driven-development` iş gerçekten paralel bölünebiliyorsa kullanılır; alt ajan zorunlu değil. Bitmiş iş projenin kendi test veya kontrol komutuyla bir kez denetlenir.
- `ponytail`: kod yazmadan önce aynı işi yapan kod projede var mı bak, varsa onu kullan; istenmeyen özellik, ayar ve soyutlama ekleme. `ponytail-review` gereksiz ve tekrar eden kodu bulmak için.
- `graphify`: dosyalar arası bağımlılık grafiği. Yalnızca Emir `/graphify` yazınca çalışır, çünkü `graphifyy` Python paketini kurar ve büyük projede uzun sürer. `graphify-out/` klasörü varsa "X neye bağlı", "Y'yi kim çağırıyor" gibi sorularda önce oradaki `GRAPH_REPORT.md` ve `graph.json` kullanılır.
- `caveman`: yalnızca Emir `/caveman` yazınca açılır, "stop caveman" ya da "normal mode" ile kapanır. Kapalıyken yanıtlar her zamanki gibi tam Türkçe cümlelerle yazılır.
- Çalışma kuralları (Karpathy): önce düşün, varsayımı söyle, belirsizse sor; en basit çözümü seç; yalnızca işin gerektirdiği satırlara dokun, çevredeki kodu düzeltmeye kalkma; başarı ölçütünü baştan yaz ve test ya da kontrol komutuyla doğrula. Ayrıntı `andrej-karpathy-skills` eklentisinde (`.claude/settings.json`).
- Bu araçlar onay kurallarını (birleştirme, canlıya alma, yayın, ödeme, silme) değiştirmez.
