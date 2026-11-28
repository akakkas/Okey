# 101 Okey · Bizim Masa

Dört arkadaşın kendi telefonundan oynadığı eşli 101 okey. Kurulum yok, hesap yok. Bağlantıyı açan oynar.

**Oyna:** https://akakkas.github.io/Okey/

Tarayıcı menüsünden **Ana ekrana ekle** dersen tam ekran, yatay, uygulama gibi açılır. Tarayıcıda oynarken üstteki ⛶ düğmesi tam ekran yapar.

## Nasıl oynanır
1. Biri **Masa kur**'a basar, 4 haneli kodu WhatsApp'tan atar.
2. Diğerleri kodu girip **Otur**'a basar, sandalye seçer (karşındaki eşin).
3. 4 kişi oturunca masayı kuran **Dağıt**'a basar.
4. İzlemek isteyen kodu girip **Yancı olarak izle**'ye basar (en fazla 3 kişi, 3 saniye geriden izler).
5. Kimse yoksa **🤖 Botlarla dene** ile tek başına masaya otur; diğer üç koltukta botlar oynar.

## Istaka
- Taşı parmağınla **sürükle** → bıraktığın yere girer, diğerleri kayar (uzun basmaya gerek yok). Dokunup seçip başka göze dokunmak da çalışır.
- Taşa **iki kez hızlı dokun** → taşı atar.
- **Okeye uzun bas** → ters döner (yazı görünmez); tekrar uzun basınca düzelir. Ters okeyi atmak engellenmez. Masaya inen okey de ters görünür.
- **Seri diz** en yüksek açma değerini verecek şekilde dizer; okeyi boşluğa yerleştirir. Pere girmeyen taşlar rakama göre sıralanır.
- Boşlukla ayrılmış taşlar bir per sayılır. **Aç · 96** düğmesi dizdiğin perlerin toplamını canlı gösterir.
- **İşle:** taşı seç → İşle → masadaki pere dokun.
- **Yerdeki okeyi almak:** okeyin yerine geçtiği taşı seç → İşle → o pere dokun. Okey eline gelir; per rakibinse rakibe 101 yazılır.
  - Çiftte (ör. mavi 9-okey) okeyi almak için ikizini, yani mavi 9'u işle.
  - Kütte (ör. 13-13-okey) okey ancak 4 renk tamamlanınca alınır: tek 13 işlersen sadece işlenir. Eksik iki 13 de elindeyse birine dokunman yeter, ikisi birden işlenir ve okey eline gelir.
- **At:** taşı seç → At.
- Desteden çekmek için desteye, soldakinin taşını almak için onun attığı taşa dokun.
- Yandan aldığın taşı kullanmadıysan **↩ Yandan aldığımı bırak** ile geri bırakıp desteden çekersin (ceza yok).
- **📋 Çetele:** bu turun her elinde kimin kaç yediği, bitiren 🏁; önceki turlar altta.

## Masa kuralları (kodda olanlar)
- Oyuna başlayan (22 taşlı) ilk turunda açamaz ve bitemez; bir tur geçmesi gerekir.
- Açma 101 ya da 5 çift. Çift açanın eli ×2.
- Masada biri çiftten açtıysa, seriyle açmış olan da elindeki çiftleri yere indirebilir (**Çift aç**).
- Normal bitiş: biten ekip −100, karşı eller sayılır, açmayan 200.
- Okeyle bitiş: karşı eller ×2, çift açan ×4, açmayan 400.
- Elden bitme 800 / okeyle 1600 (masada kimse açmamışsa, bir kez).
- 101 ceza: oyun içinde okey atmak, işlek taş atmak, masadaki okeyin yerine geçen taşı atmak, yerdeki okeyi rakibe kaptırmak.
- Açan oyuncunun elinde okey kalırsa okey başına 101 (bir okey 101, iki okey 202); bu ceza katlanmaz. Açmayan zaten 200/400 yer.
- Deste biterse: son taşı çeken bitiremezse taşını atar ve el kapanır; bu son atış işlek olsa da 101 yazılmaz. Herkes elini sayar, açamayan 200.
- **El yenilenir** (puan yazılmaz, aynı el, aynı dağıtan): dört oyuncu da çift açarsa ya da deste bittiğinde kimse açmamışsa.
- Tur 7 el; eşitlikte ek el. 5 tur alan maçı alır.

## Henüz olmayanlar
- 12-13-1 seri geçişi.

Bağlantı ücretsiz PeerJS sunucusuyla telefonlar arasında doğrudan kurulur. Oyunun durumu masayı kuranın telefonunda tutulur; o çıkarsa aynı kodla **Masa kur**'a basıp kaldığı yerden devam eder.
