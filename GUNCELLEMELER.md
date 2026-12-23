# Ada'nın Oyun Dünyası: Güncelleme Listesi

En yeni güncelleme en üstte. Yayındaki sürüm her zaman `index.html` dosyasıdır.

## 23 Aralık 2026 (akşam): Pamuk'un Sayı Bahçesi

### Yeni
- **Pamuk'un Sayı Bahçesi** (12. oyun): toplama ve çıkarma, aynı işlem üç yoldan: elle (çubuk), abaküs, sayı.
  - **Çubuklar**: çubukları Pamuk'tan sepete sürükle ya da dokun; her çubukta sayı sesli söylenir. 10 çubuk kurdeleyle deste olur. Çıkarmada çubuklar Pamuk'a geri verilir.
  - **Abaküs**: 2 sıra, sırada 10 boncuk; ilk 5 pembe, son 5 mavi. Boncuk parmakla kayar, yanındakileri iter, "tık" sesi çıkar. Soruda üstte "3 + 2" yazar (toplamı söylememek için), Serbest Abaküs'te o anki sayı büyük yazılır.
  - **Sayılarla**: 3 + 2 = ? ve 3 cevap balonu (doğru, bir eksik, bir fazla). 👀 "Göster" düğmesi işlemi abaküste ya da çubukla canlandırır.
  - **Hikâyeler**: balık, kelebek, arı, yıldız, balon, çiçek; nesneler ekranda görünür, gelir ya da gider.
  - **Bahçe**: her doğru cevapta bir çiçek açar, her 5 soruluk turda bir hayvan gelir (kelebek, arı, uğur böceği, kuş, salyangoz), her oyun gününde ağaç büyür. Kaydedilir.
  - **6 seviye**, kendiliğinden ilerler: son 10 sorunun 8'i ilk denemede doğruysa sonraki seviye açılır. Üst üste 2 yanlışta sonraki 2 soru küçük sayılarla ve çubuklarla gelir. Sonuç hiçbir zaman eksi değildir.
  - **Yanlış cevapta** "yanlış" denmez, puan düşmez, üzücü ses çalmaz: "Hadi birlikte sayalım", nesneler tek tek yanıp sayılır. İkinci kez yanlışta çubuklarla gösterilir, doğru balon parlar. Süre, can, geri sayım yok.
  - **Ebeveyn ekranı**: ⚙️ düğmesine 3 saniye basılı tutun. Seviye, çözülen soru, ilk denemede doğru oranı, zorlandığı işlemler; seviyeyi elle seçme, ilerlemeyi ya da bahçeyi sıfırlama. Veri yalnız cihazda (`ada_sayi_v1`).

### İyileştirme
- Menü sahnesi dışındaki kaydırılabilir ebeveyn ekranı için dokunmayla kaydırma istisnası eklendi.

### Test
- Her seviyede (ve küçük sayılı destek modunda) 100 rastgele soru: cevap doğru, sınır içinde, sonuç en az 1, 3 seçenek farklı ve yakın. Hepsi geçti.
- 11 eski oyun açılıyor, konsol hatası yok; diğer oyunların kayıtlarına dokunulmuyor.
- iPad yatay/dikey, telefon dikey/yatay ekran görüntüleri.

### Yayın öncesi düzeltmeler
- Doğru cevap artık hep ortadaki sayı değil; en küçük, ortanca ya da en büyük olabiliyor.
- Son 4 soruda sorulan işlem tekrar gelmiyor.
- Sayarken sayı sesleri yarıda kesilmiyor.
- Ebeveyn ekranından seçilen seviye bir tur sonra kendiliğinden değişmiyor.
- Bir süre dokunulmazsa ne yapılacağı sesle hatırlatılıyor.
- Telefon yerleşimi düzeltildi; çubuklu gösterim soruyu örtmüyor.

### Denenecek
- Gerçek iPad Safari'de Türkçe sesle sayma (hızlı dokunuşta ses birleştirme gerçek cihazda denenmedi).
- Ada ile bir tur: 5 soru yaklaşık 3 dakika tutuyor mu?

Önceki sürüm: `index6.html`

## 23 Aralık 2026

### Yeni
- **Yer Lav!** bölümü: kamerayla oynanır. Parlayan taşa kay ve zıpla. Dört aşama, dinlenme taşları, 8 saniyelik buz bonusu, kurtarma balonu. Lava düşünce oyun bitmez, yıldız eksilmez.
- **Hassasiyet düğmesi**: Kolay / Normal (Pamuk Koşusu ve Yer Lav).

### İyileştirme
- Hareket algılama yenilendi: omuz ve kalça birlikte izleniyor; zıplama, eğilme ve öne-arkaya yürüme birbirinden ayrılıyor.
- Pamuk Koşusu'nda emoji engeller yerine özgün çizimler, yeni Pamuk animasyonları, katmanlı arka plan.

### Düzeltme
- Vücut takibi geç yüklenince Pamuk'un kendi kendine zıplaması.
- Kamerasız modda (parmak ve klavye) zıplamanın çalışmaması.
- Telefonda ana menünün kaymaması.
- Harf Avı'nda yıldızların telefonda düğmelerin altında kalması.
- Kameralı oyunlarda telefonda müzik ve ses düğmelerinin üst üste binmesi.

### Düzeltme (öğleden sonra)
- Yer Lav: sağa sola küçük ve alçak sıçramalar algılanmıyordu. Artık yana kayma ve hafif yükselme yetiyor; taşın yönüne sıçramak yeterli, odada tam yerinde durmak gerekmiyor.
- Zıplama algılanınca kamera penceresinin çerçevesi sarı yanıyor.

### Denenecek
- Gerçek kamerada çocukla deneme (iPad ve TV yansıtma).
- 75 saniyelik Yer Lav turu 5 yaş için yorucu mu?

Önceki sürüm: `index5.html`

## 16 Ağustos 2026
- Kameralı iki bölüm yayında: Pamuk Koşusu ve Pamuk'un Odası.
