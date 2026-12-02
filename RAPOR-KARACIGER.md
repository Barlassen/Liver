# Karaciğer BT Tümör Segmentasyonu — Kapsamlı Rapor
*(Barlassen/Liver, 18–23 Eylül 2026)*

## 1. Çalışma tek paragrafta

Meta'nın internet videolarıyla eğittiği **V-JEPA 2** modelini (ViT-L, ~300 M parametre) hiç tıbbi görüntü göstermeden, ağırlıklarını **dondurarak** BT'ye uyguladık: 16 aksiyal kesitlik dilim grupları ("slab") modele video karesi gibi verildi, üzerine 4,6 M parametrelik küçük bir 3B çözücü eğitildi ve bu çözücü karaciğer (1) ile tümörü (2) voksel voksel işaretledi. Sorumuz: **videodan öğrenilmiş görsel bilgi BT'de tümör bulmaya aktarılıyor mu?** Cevabı ölçmek için aynı mimarinin kodlayıcısı rastgele sayılarla doldurulmuş bir kontrol kolu (Kol B) eğitildi; iki kol arasındaki tek fark ön eğitimdir. Sonuç: iç testte anlamlı fark var (tümör Dice +0,08, lezyon duyarlılığı +0,10), dış testte (LiTS) fark anlamlı değil.

## 2. Veri kaynakları ve kökenleri

| Kaynak | Nereden | Ne içerir | Bizim kullanımımız | Lisans |
|---|---|---|---|---|
| **AbdomenAtlas 3.0 Mini** | Hugging Face `AbdomenAtlas/AbdomenAtlas3.0Mini` (Johns Hopkins). ~9.000 karın BT'si; **yeni veri değil**, LiTS, MSD, FLARE, AbdomenCT-1K, KiTS, AMOS, TotalSegmentator, CT-ORG, WORD… gibi ~30 kamu setinin yeniden etiketlenmiş derlemesi | `ct.nii.gz` + organ maskeleri + `liver_lesion.nii.gz` (tümör; AI önerisi + radyolog düzeltmesi) + 37 sütunlu metadata | Eğitim, doğrulama, iç test. 0–21. parçalar (BDMAP 1–5104) | CC BY-NC-SA 4.0 (akademik serbest) |
| **LiTS = MSD Task03_Liver** | MSD `Task03_Liver.tar` (AWS). 131 hacim, 7 merkez (Münih, Nijmegen, Montreal, Tel Aviv, Strasbourg, Kudüs…), uzman tümör çizimi | CT + etiket (1 karaciğer, 2 tümör) | **Dış test** (131 hasta, 118 tümörlü, 861 lezyon) | CC BY-NC-ND / BY-SA (çelişkili) |
| **3D-IRCADb-01** | IRCAD Strasbourg, DICOM, 20 hasta | CT + organ/tümör maskeleri (kist ayrı) | Önce ikinci dış test sanıldı; **LiTS 28–47'nin kendisi** olduğu doğrulandı → bağımsız test olarak **çıkarıldı**; yalnız LiTS 28–47'nin gerçek voksel boyutunu kurtarmak için kullanıldı | araştırma |
| nnU-Net (Kol C) | Kendi eğitimimiz, küçük veri, 250 epoch | — | Yalnız referans; ekipte skorları olduğu için iş durduruldu | — |

**Sayılar (son hat):** eğitim **2.197**, doğrulama **387**, iç test **317** (129 tümörlü, 550 lezyon); dışlanan 236 LiTS kökenli kayıt + 3 çapraz-bölüm kopyası.

### 2.1 Veri sızıntısı önlemleri (neden gerekli)
AbdomenAtlas, LiTS'i içerir. AbdomenAtlas'la eğitip LiTS'te test etmek, sınav sorularını önceden vermektir. Yaptıklarımız:

| Adım | Yöntem | Sonuç |
|---|---|---|
| LiTS kopyalarını bulma | 131 LiTS hacminin **geometri parmak izi** (dizi boyutu + voksel aralığı) — tar'dan HTTP Range ile yalnız başlıklar okundu — AbdomenAtlas metadata'sıyla eşleştirildi | **131/131** eşleşti; 103'ünde 2–4 aday. **Bütün adaylar dışlandı** (236 kayıt) — temkinli seçim |
| AbdomenAtlas içi kopyalar | 16³'e küçültülmüş hacim parmak izi, kosinüs benzerliği >0,9995, birleşik-bul | 97 çiftin 92'sinde karaciğer hacmi farkı <%2; 10 çift büyük sette; **3'ü eğitim↔iç test arasında** → iç testten çıkarıldı (320→317) |
| Hasta düzeyi bölünme | Bir hastanın tüm taramaları aynı bölümde; iç test = AbdomenAtlas'ın hazır IID listesi | — |
| IRCAD | Kesit sayısı 20/20 birebir, hacim oranı gerçek voksel boyutundan hesaplanan oranla örtüşüyor | IRCAD *i* = LiTS 27+*i* |
| Sahte başlık | LiTS 28–47'nin NIfTI başlığı "1×1×1 mm" (sahte); 20 hasta 0,5–2,2× yanlış ölçekte hazırlanmıştı | IRCAD DICOM'undan gerçek aralık alınıp yeniden hazırlandı; tüm kollar yeniden ölçüldü |
| Kanıt düzeyi | Geometri/isim düzeyinde; piksel/hash düzeyinde değil | Abstract "fingerprinting ile tespit edilip dışlandı" der, "sızıntı yok kanıtlandı" **demez** |

### 2.2 Ön işleme
1. Karaciğer + lezyon maskeleri tek etikete (0/1/2) birleştirildi.
2. **Yön (RAS) düzeltmesi** — sonradan eklendi: eğitim verisinin %45'i RAS, %25 LAS (ayna), %20 LPS (baş aşağı), %8 IPL (**sagital** kesit "aksiyal" sanılıyordu). `nib.as_closest_canonical` ile hepsi RAS'a çevrildi; bölünme korundu.
3. Karaciğer çevresine 2 cm payla kırpma; **1,5 × 1,5 × 2,0 mm** yeniden örnekleme (görüntü doğrusal, maske en yakın komşu).
4. HU pencereleri: (−140, 260) ve (−1000, 1000) iki kanal.
5. Voksel aralığı affine köşegeninden değil **sütun normundan** (oblik affine'lerde köşegen sıfır çıkıyordu).

## 3. Model ve kollar

| Bileşen | Ayrıntı |
|---|---|
| Kodlayıcı | `facebook/vjepa2-vitl-fpc64-256`, 24 blok, yama 16×16, tubelet 2 → token = 24×24×4 mm |
| Çözücü | ~4,6 M parametre, U-Net benzeri; ham görüntüden yüksek çözünürlüklü atlama bağlantıları |
| Kayıp | Dice + ağırlıklı CE (tümör ×3) |
| Eğitim | 60 epoch × 400 adım × 8 slab; slab'lerin %50'si tümörlü bölgeden; sol-sağ ayna + parlaklık artırma; H100 |
| Checkpoint seçimi | Doğrulama setinde **tam hacim** tümör Dice (eğitim içi 200 slab'lık ölçüm iki kez yanılttı) |
| Tahmin | Örtüşen slab'ler, logit ortalaması; TTA (sağ-sol ayna) + örtüşme 8 doğrulamada **önceden** seçildi |

| Kol | Ne | Amaç |
|---|---|---|
| **A** | V-JEPA 2 donuk | Ana yöntem |
| **B** | Aynı mimari, rastgele kodlayıcı (tohum 0, checkpoint'e kaydedildi) | Ablasyon: ön eğitimin katkısı |
| **D** | Son 4 blok ince ayar (50 M parametre, kodlayıcı LR/10) | İnce ayar işe yarıyor mu |
| **k4** | Blok 6/12/18/24 çıktıları birleştirildi (5,3 M çözücü) | Ara katman bilgisi |
| Sonda | Her bloğa lojistik regresyon (80 eğitim / 40 doğrulama hastası, token düzeyi) | Bilgi hangi katmanda |

## 4. Skorlar

### 4.1 Nihai (RAS hattı, sızıntısız iç test 317, TTA'lı — abstract'taki sayılar)

| Metrik | **Kol A (V-JEPA)** | **Kol B (rastgele)** | Δ [%95 GA] | p |
|---|---|---|---|---|
| İç test tümör Dice (hasta başına) | **0,429** | 0,352 | +0,077 [+0,045, +0,110] | <0,0001 |
| İç test global Dice | 0,560 | 0,419 | | |
| İç test lezyon duyarlılığı | **0,511** | 0,413 | +0,098 [+0,055, +0,139] | |
| İç test yanlış pozitif / hasta | 1,17 | 1,26 | anlamlı değil | |
| İç test karaciğer Dice | 0,967 | 0,963 | | |
| İç test hasta düzeyi AUC | 0,838 | 0,819 | anlamlı değil | |
| Boyuta göre duyarlılık ≥2 / 1–2 / <1 cm | 0,75 / 0,61 / 0,29 | 0,68 / 0,50 / 0,19 | | |
| **LiTS** tümör Dice | 0,464 | 0,450 | +0,014 [−0,018, +0,047] | 0,41 |
| LiTS global Dice | 0,619 | 0,596 | | |
| LiTS lezyon duyarlılığı | 0,506 | 0,503 | anlamlı değil | |

TTA'sız duyarlılık analizi aynı yönü verdi (iç test Δ +0,085 ✅, LiTS +0,013 ❌).

### 4.2 Yön düzeltmesi öncesi hat (arşiv, raporlanmayacak)

| | A | B | k4 | D |
|---|---|---|---|---|
| İç test (320) tümör Dice | 0,427 | 0,337 | **0,456** | 0,406 |
| LiTS tümör Dice | 0,475 | 0,416 | **0,506** | 0,446 |
| LiTS FP/hasta | 1,70 | 2,49 | 1,14 | 2,23 |

Yön düzeltmesi Kol B'yi LiTS'te 0,416→0,450'ye çıkardı, Kol A'yı değiştirmedi → eski dış test avantajının bir kısmı "ön eğitimli özelliklerin bozuk yönlü veriye dayanıklılığı"ydı.

### 4.3 Küçük veri (651 hasta, ilk gün)
Kol A 0,368 / Kol D 0,343 / **nnU-Net 0,624** (iç test 153). Veri 3,4× büyüyünce Kol A 0,427'ye çıktı; duyarlılık neredeyse değişmedi.

### 4.4 Doğrusal sonda (RAS verisi, AP: tam tümör token'ı vs karaciğer)

| Nereden okunuyor | V-JEPA | Rastgele |
|---|---|---|
| Blok 6 / 9 / **12** / 15 | 0,73 / 0,77 / **0,81** / 0,76 | ~0,41 |
| Blok 24 / son çıktı (Kol A'nın kullandığı) | 0,55 / 0,52 | 0,42 |
| 4 blok birleşik (k4) | 0,86 | 0,42 |
| Dar HU penceresi (−20…180), k4 | 0,88 | — |
| 2× yakınlaştırma (token 12 mm), küçük lezyon AUC | 0,84 (standart 0,78) | — |

## 5. Skorlar neden düşük?

1. **Tümör bilgisi yanlış katmandan okundu.** Sonda: son katmanda tümör/karaciğer ayrımı rastgele ağ düzeyinde (0,52 vs 0,42), ara katmanlarda iki kat (0,81). Kol A son katmanı kullanıyor. k4 bunu kısmen düzeltti (+0,03) ama çözücü ezberlemeye başladı.
2. **Token çözünürlüğü.** 1 token = 24×24×4 mm; medyan lezyon çapı ~10 mm → tek token içinde kayboluyor. ≤1 cm lezyonlarda duyarlılık 0,29; ≥2 cm'de 0,75. Yakınlaştırma sondada küçük lezyon ayrımını en çok artıran şeydi, hesap maliyeti 4× olduğu için denenmedi.
3. **Model temkinli, eksik boyuyor.** Tahmin/gerçek tümör hacmi medyanı 0,33; kaçırılan lezyonların %84'üne hiç dokunmuyor, orayı "karaciğer" sayıyor. Eğitim hastalarında bile Dice 0,61 → **yetersiz öğrenme (underfitting)**, ezber değil. Eşik ayarı (+3 puan duyarlılık) sorunu çözmedi.
4. **Donuk kodlayıcı kapasitesi.** Eğitilen tek şey 4,6 M parametrelik çözücü; kodlayıcı doğal video için özelleşmiş. Son 4 bloğu açmak (Kol D) yetmedi, yanlış pozitifi artırdı — açılması gereken bloklar erken bloklardı.
5. **Etiket gürültüsü.** AbdomenAtlas tümör maskeleri AI önerili; kopya çiftlerinde aynı taramaya 19 cm³ vs 1 cm³ tümör etiketi görüldü. Uzman etiketli LiTS'te skorlar iç testten yüksek — iç test etiketleri gürültülü olabilir.
6. **Test seti küçük tümör ağırlıklı.** İç test lezyonlarının %41'i <1 cm; hasta başına Dice küçük tümörlü hastayı eşit ağırlıkla sayar (global Dice 0,56 vs hasta başına 0,43).
7. **Sol-sağ ayna artırması**, yönü düzeltilmiş veride anatomik olarak gerçekçi değil (TTA iç testte Dice'ı 0,443→0,429 düşürdü). Önceden sabitlendiği için kural gereği korundu.

## 6. Nasıl iyileştirilir (etki sırasına göre)

| # | Değişiklik | Beklenen kazanç | Maliyet | Kanıt |
|---|---|---|---|---|
| 1 | **Tam ince ayar** (24 blok + çözücü), katman başına azalan LR; kontrol olarak rastgele başlatmalı tam eğitim | Büyük; literatürde donuktan +0,1 Dice sık | ~8–10 GPU-saat / kol | Kol D'nin ezber işareti → düzenleme şart |
| 2 | **Ara katman okuma + tam ince ayar birlikte**; k4'e dropout/erken durdurma | Orta | küçük | Sonda 0,52→0,86 |
| 3 | **Girdi çözünürlüğü**: 1,0 mm veri (hazır: `veri10`) + 320–384 px giriş (RoPE destekler) → token 16 mm | Küçük lezyonda büyük | hesap ~2–4× | Sonda: yakınlaştırma küçük lezyon AUC 0,78→0,84 |
| 4 | **Ayna artırmasını kaldır**, dar HU penceresi (−20…180) | Küçük ama tutarlı (+0,02 AP) | sıfır | Sonda |
| 5 | **Rastgele kodlayıcı 3 tohum** | Güven aralığı daralır | 3× Kol B | B'nin geçersiz ilk koşusu farklı eğri verdi |
| 6 | BT üzerinde **JEPA ön eğitimi** (Oktay'ın hattı gibi) ya da Rad-JEPA 3D ile karşılaştırma kolu | "JEPA'ya özgü mü" sorusunu cevaplar | günler | Rad-JEPA açık, Apache 2.0 |
| 7 | Uzman etiketli eğitim verisi payını artırmak (LiTS'i eğitime alıp AbdomenAtlas'ı test yapmak da bir seçenek) | Etiket gürültüsünü azaltır | — | LiTS>iç test farkı |
| 8 | Piksel düzeyinde (hash) sızıntı kanıtı; PANORAMA benzeri dış set | Yöntem sağlamlığı | ~1 saat | — |

## 7. Süreçte bulunup düzeltilen hatalar (kayıt)
Passphrase'li SSH anahtarı · numpy 2 / Lambda torch uyumsuzluğu · `huggingface-cli` → `hf` · oblik affine → sıfır voksel aralığı → boş hacimler · tahminde ölçekleme (karaciğer Dice 0,95→0,30) · eksen sırası · 40 slab'lık checkpoint seçimi · agresif son işleme (duyarlılık 0,51→0,45) · `pkill -f` kendi oturumunu öldürdü · 500 vaka Kaggle sınırı Lambda'ya taşındı · 7 hasta bölüm değiştirdi · `04_degerlendir` yalnız `.nii.gz` okuyordu · **Kol B kodlayıcısı kaydedilmiyordu** (ilk B sonucu geçersiz) · LiTS 28–47 sahte başlık · IRCAD = LiTS · 3 çapraz-bölüm kopyası · görüntü yönü.

## 8. Dosyalar
`ABSTRACT-TASLAK.md` (son sürüm), `sonuclar/RAS_A_vs_B.md`, `sonuclar/RAS_SONUCLAR.md`, `sonuclar/dogrusal_sonda_ras.json`, `sonuclar/ABSTRACT-eski-hat-yon-duzeltmesiz.md`, `veri_seti/sizinti_dislanan_test.csv`, `veri_seti/lits_2847_gercek_aralik.csv`, `modeller/` (eski hat modelleri, 3 GB; RAS modelleri Lambda'da).
