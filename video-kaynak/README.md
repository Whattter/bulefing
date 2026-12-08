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
