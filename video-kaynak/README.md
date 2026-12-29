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
- Kullanılan bağlaçlar: although, unless, however, while, as soon as, whereas, in case, as long as, even though, provided that, because, until, since, so that, whether. Geçiş ifadeleri (#1 yapıldı, toplantı odası + iş kıyafeti, chars_b/chars2_b, bulef_5conj4): meanwhile, therefore, moreover, besides, instead. Kelime Avı/Günün kelimesi: ambitious, borrow, curious, discover, evidence, explore, hurry, improve, ingredient, mysterious, overcome, reckless, tidy, witness, confess, culprit, reluctant. Kelime tekrar edilmez.
- Sıradaki fikirler: 20 videoluk "5 li" listesi (2: 5 edat hatası, 3: telaffuz hataları, 4: false friends, 5: karışan fiil çiftleri, 6: phrasal verb ... ) + 5 edat hatası, "Türkler neden konuşamıyor" 2 bölümlük seri (bulef_5why, sesleri bekliyor).
- Ortam: bash'te internet kapalı olabilir (pip yok), ffmpeg + PIL var.

- 5 li video kalıbı: giriş ve kapanış Türkçe, kartlarda ortada İngilizce. Her videoda konu, arka plan ve kıyafet farklı olsun. Ses cümleleri önce kullanıcıya verilir, sesler gelince render edilir.

- 5 yanlış arkadaş (#4 yapıldı, kütüphane arka planı, krem kazak/bordo hırka, bulef_5conj5): actually, eventually, fabric, magazine, sympathetic.

- 5 modal verb (sahil gün batımı, sarı tişört/çiçekli gömlek, bulef_5conj6; numaralar ve açıklamalar Türkçe, sadece kelime ve örnek cümle İngilizce): must, mustn't, should, might, could.

## 5 Karisan Fiil Cifti (13 Aralik 2026)
make/do, say/tell, borrow/lend, bring/take, look/watch. Uzay istasyonu, turuncu/mavi uzay kiyafeti. Aria: intro, make/do, bring/take, outro; Mike: say/tell, borrow/lend, look/watch. Kaynak: bulef_5fiil.zip (TIMES elle ayarli).

## 5 Phrasal Verb (16 Aralik 2026)
give up, run out of, put off, come up with, get along with. Kafe arka plani, pembe kazak kiz / yesil hirka erkek. Tum sesler Aria (kiz konusur, erkek sessiz). Numaralar+Turkce anlam Turkce, ornek cumle Ingilizce. Kaynak: bulef_5phr.zip (TIMES elle).

## 5 Phrasal Verb #2 (17 Aralik 2026)
figure out, turn down, set up, take off, bump into. Sonbahar parki, mor sweatshirt kiz / turuncu ceket erkek. Tum sesler Aria. Kaynak: bulef_5phr2.zip.

## 5 Phrasal Verb #3 (19 Aralik 2026)
look up, break down, carry on, call off, fill in. Kis/kar sahnesi, kirmizi kaban kiz / lacivert kaban erkek. Tum sesler Aria. Kaynak: bulef_5phr3.zip.

## 5 Gunluk Kalip (22 Aralik 2026)
Its up to you, Im in, No worries, Im on my way, Take your time. Havalimani, sari yagmurluk kiz / gri takim erkek. Tum sesler Aria. Ornek cumle kalibi tekrarla basliyor (e = tekrar eden kalip). Kaynak: bulef_5kal.zip.

## 5 Kibar Rica/Reddetme Kalibi (25 Aralik 2026)
Could you help me, Would you mind, Id rather not, Maybe next time, Im afraid I cant. Restoran, lacivert kazak kiz / bordo yelek erkek. Tum sesler Aria. Kaynak: bulef_5rica.zip.

## 5 Cok Demenin Yolu (29 Aralik 2026)
extremely, incredibly, absolutely, totally, pretty. Muze galerisi, yesil ceket kiz / kahverengi ceket erkek. Tum sesler Aria. Kaynak: bulef_cok.zip (chars_c yok; chars_g/chars2_g hazir, chars_f/chars2_f ile birlikte).
