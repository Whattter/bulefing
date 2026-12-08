# Bulefing video kaynak yedeği

Her zip bir videonun çalışma klasörü: karakter çizimleri (chars = kız, chars2 = erkek, chars_n/chars2_n = Noel kıyafetli),
ses dosyaları (aud/), part1.py (ses/zaman çizelgesi/müzik), bg_part.py (arka plan), part2.py (sahneler), helpers.
Ham ses wav, contact sheet ve birleştirilmiş build dosyaları yedeğe alınmadı (yeniden üretilir).

Çalıştırma: klasörü /home/claude/<ad> altına aç, sonra
  cat part1.py bg_part.py part2.py > build.py   (bulef_quiz ve bulef_5why için base2.py da: part1 bg_part base2 part2)
  python3 build.py sheet   # önizleme
  python3 build.py full cikti.mp4

Önemli kalıp: bulef_5conj3 (erkek+kız, Noel), bulef_5phr (tek karakter), bulef_quiz (quiz formatı), bulef_5why (açıklama serisi).
Bitmiş videolar bu yedekte yok (indirilmiş olmalı). Siyah saçlı gözlüklü Jale, sitedeki index.html içindeki .idle SVG'sinden türetildi.

## Çalışma notları (yeni sohbette ilk bunu oku)
- Marka: Bulefing, Türkçe İngilizce öğretimi. @Bulefing YT, @bulefing TikTok, @bulefingg IG, site bulefing.com. Odak Instagram.
- Kullanıcı Türkçe yazar, telefondan çalışır. Cevaplar kısa ve net. Her videodan sonra YouTube Shorts / Instagram / TikTok açıklaması (3-5 hashtag, Shorts'ta #shorts) + sabit yorum.
- Sesleri ElevenLabs'ten kullanıcı üretir (Aria kadın, Mike erkek). Ses dosyalarını dinleyemem: oluşturma saatine ve süreye göre eşleştir, eşleştirmeyi kullanıcıya yaz.
- Karakterler: kız (kahverengi saç, sarı bant, yeşil tişört BULEFING), erkek (bıyıklı, mavi tulum). Jale = sitedeki siyah saçlı gözlüklü kız (index.html .idle SVG).
- Format: kanca metni, numaralı kartlar (Türkçe karşılık + İngilizce örnek + çeviri), "Hangisini biliyordun? Numarasını yoruma yaz!", bulefing.com yeşil bitiş kartı.
- Kullanılan bağlaçlar: although, unless, however, while, as soon as, whereas, in case, as long as, even though, provided that, because, until, since, so that, whether. Kelime Avı/Günün kelimesi: ambitious, borrow, curious, discover, evidence, explore, hurry, improve, ingredient, mysterious, overcome, reckless, tidy, witness, confess, culprit, reluctant. Kelime tekrar edilmez.
- Sıradaki fikirler: 5 geçiş ifadesi, 5 edat hatası, "Türkler neden konuşamıyor" 2 bölümlük seri (bulef_5why, sesleri bekliyor).
- Ortam: bash'te internet kapalı olabilir (pip yok), ffmpeg + PIL var.
