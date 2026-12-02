# Veri Kaynakları Raporu — Karaciğer ve Pankreas BT Çalışmaları
*(18–23 Eylül 2026; her sayı çalışma anında ölçüldü, "⚠️" olanlar birincil kaynaktan doğrulanmadı)*

## 0. Okuma kılavuzu

Her kaynak için beş soru cevaplanır: **Nereden geldi** (kurum, erişim yolu, sürüm/bütünlük), **ne içerir** (görüntü, etiket anlamı, faz), **biz nasıl kullandık** (hangi bölüm, kaç vaka), **kalite kontrolünde ne bulduk**, **sızıntı ilişkisi** (başka hangi setlerle örtüşür). Sonda kullanılmayan kaynaklar ve gerekçeleri, en sonda bölünme sayıları özet tablosu.

---

# BÖLÜM A — KARACİĞER (Barlassen/Liver)

## A1. AbdomenAtlas 3.0 Mini — eğitim / doğrulama / iç test

| | |
|---|---|
| Kaynak | Hugging Face `AbdomenAtlas/AbdomenAtlas3.0Mini` (Johns Hopkins, Zongwei Zhou grubu). Parçalı `tar.gz` arşivler (`AbdomenAtlas3_images_BDMAP_…`, `…_masks_…`), her biri ~14 GB görüntü + ~0,3 GB maske |
| Erişim | `hf` CLI ile Lambda H100'e; 0–21. parçalar (BDMAP_00000001–00005104), toplam 339 GB ham |
| Lisans | CC BY-NC-SA 4.0 — akademik kullanım serbest, ticari değil |
| Ne olduğu | **Yeni veri değil**: ~30 kamu setinin (LiTS, MSD, FLARE23, AbdomenCT-1K, BTCV, CHAOS, AMOS, KiTS, TCIA-Pancreas, CT-ORG, WORD, TotalSegmentator, autoPET, Trauma…) yeniden etiketlenmiş derlemesi. Metadata CSV'sinde (37 sütun) **köken sütunu yok**; tam eşleme ayrı bir dosyada (`DeepTumorVQA_1.0/AbdomenAtlas_ID_mapping.csv`, 9.262 satır) |
| İçerik | `ct.nii.gz` + organ maskeleri + `liver_lesion.nii.gz` (tümör). Tümör maskeleri **DiffTumor AI önerisi + radyolog düzeltmesi**; DiffTumor MSD Task03 (= LiTS) ile eğitilmiş → etiket kısmen LiTS-türevi (Oktay repo L17). Kaç vakanın elle düzeltildiği makalede yok |
| Metadata (kullanılan 2.904 vaka) | Tarayıcı **%90 kayıtsız** (Siemens 260, Philips 22, GE 14); kontrast fazı **%70 kayıtsız** (venöz 455, arteriyel 273, kontrastsız 131, geç 26); metadata'ya göre lezyonlu 1.165 |
| Görüntü geometrisi | Hasta başına değişken (tipik 0,7×0,7×1–5 mm); yön kodları: RAS %45, LAS %25, LPS %20, **IPL %8** (sagital eksen sırası), LAI %2 → kanonik RAS'a çevrildi |
| QC bulguları | Maske hacmi vs metadata: ortanca fark %0,4; 36 vaka "incelenecek" (tümör metadata uyuşmazlığı 18, küçük/boş karaciğer 11…); oblik affine'li vakalarda köşegen okuması sıfır veriyordu → sütun normu; **kopya çiftlerinde aynı taramaya farklı tümör etiketi** (19 cm³ vs 1 cm³) |
| Bizim seçim kuralı (`08_veri_seti_kur.py`) | 5.104 kayıt → LiTS kökenli 230 dışlandı → bütün tümörlüler + tümörlü başına 1,5 tümörsüz → 2.904; iç test = AbdomenAtlas'ın hazır `IID_test` listesi; doğrulama eğitim havuzundan dengeli |
| Sızıntı işlemi | (1) LiTS geometri parmak izi: 131/131 eşleşti, tüm adaylar (236 kayıt) çıkarıldı. (2) İçerik parmak izi (16³ küçültme, kosinüs >0,9995): 10 kopya çifti, **3'ü eğitim↔iç test** → iç testten çıkarıldı. (3) RSNA Trauma bloğu (ID ≥ 5196) hiç alınmadı |
| Son sayılar | Eğitim **2.197** · doğrulama **387** · iç test **317** (129 tümörlü, 550 lezyon; 189 tümörsüz) |

## A2. LiTS = MSD Task03_Liver — dış test

| | |
|---|---|
| Kaynak | MSD `Task03_Liver.tar` (AWS S3, msd-for-monai). LiTS MICCAI 2017 yarışmasıyla **aynı görüntüler**, iki isim |
| Kurumlar | 7 merkez: Münih, Nijmegen, Montreal, Tel Aviv, Strasbourg (IRCAD), Kudüs… |
| Lisans | ⚠️ Çelişkili: CodaLab CC BY-NC-ND, MSD CC BY-SA |
| İçerik | 131 etiketli hacim (imagesTr), 70 etiketsiz (imagesTs, kullanılmadı); etiket 1 karaciğer, 2 tümör; **uzman çizimi** |
| Bizim kullanım | Dış test: 131 hasta, 118 tümörlü, 861 lezyon (1,5 mm ızgarada 26-komşuluk; orijinal çözünürlükte 819 — rapora hangisi yazıldı belirtildi), 13 tümörsüz |
| QC bulgusu | **Sahte başlık:** 28–47 numaralı 20 hacmin NIfTI başlığı 1×1×1 mm (gerçek 0,56–0,87 × 1,0–4,0 mm) → 20 hasta 0,5–2,2× yanlış ölçekte hazırlanmıştı; IRCAD DICOM'undan gerçek aralık alınıp yeniden hazırlandı (karaciğer hacim oranı 20/20'de 1,00) |
| Sızıntı ilişkisi | AbdomenAtlas ⊃ LiTS (239 satır: LiTS 58 + MSD-Liver 78 + Decathlon 39 + CT-ORG 64) · CT-ORG ⊃ LiTS · AbdomenCT-1K ⊃ LiTS · FLARE22/23 ⊃ LiTS · ULS23 ⊃ LiTS · M3D-Seg ⊃ LiTS · **3D-IRCADb = LiTS 28–47** |

## A3. 3D-IRCADb-01 — kullanılmadı (test olarak)

| | |
|---|---|
| Kaynak | IRCAD Strasbourg, zip içinde hasta başına DICOM (`PATIENT_DICOM`, `MASKS_DICOM/liver`, `livertumor*`, `liverkyst*`) |
| Bizim işlem | DICOM→HU (RescaleSlope/Intercept), `livertumor*` = tümör, kist tümör sayılmadı; 20 hasta, 15 tümörlü, 113 lezyon |
| Bulgu | Kesit sayısı 20/20 LiTS 28–47 ile birebir; hacim oranı gerçek voksel boyutuyla örtüşüyor → **aynı hastalar**. İlk başta "bağımsız dış test" sanılıp ölçüldü; sonra abstract'tan çıkarıldı. Tek kalıcı faydası: LiTS 28–47'nin gerçek voksel boyutu |

## A4. Model ağırlıkları

`facebook/vjepa2-vitl-fpc64-256` (Meta, MIT lisansı): 1 M+ saat internet videosu, etiketsiz. Tıbbi görüntü içermiyor → ön eğitim korpusu ile test setleri arasında sızıntı sorusu **yok**. (Rad-JEPA 3D `huyquoctrinh/Rad-Jepa-3D` incelendi, kullanılmadı: M3D-Cap ~120k BT, Radiopaedia; içerik düzeyinde denetlenemez.)

## A5. Karaciğer veri akışı

```
AbdomenAtlas 0–21. parça (339 GB) ──► 02_donustur (maske birleştirme 0/1/2)
        │                                    │
        │  07_lits_eslesme (HTTP Range ile   ▼
        │  MSD başlıkları) ──► 236 dışla   03_kalite_kontrol (hacim/HU/kopya)
        ▼                                    │
08_veri_seti_kur (manifest: 2197/387/320) ◄──┘
        ▼
18_ras_yeniden_hazirla (RAS + kırpma 2 cm + 1,5×1,5×2 mm + int16 npz)
        ▼                                    LiTS tar ──► 09_lits_hazirla (+ gerçek aralık tablosu) ──► harici_lits15
egitim ─► kollar A/B/D/k4 ─► tahmin ─► 04_degerlendir ─► 16_kol_karsilastir (bootstrap + Wilcoxon)
```

---

# BÖLÜM B — PANKREAS (D0ktay/Liver-CT-JEPA, pankreas kolu)

## B1. MSD Task07 Pancreas — iç test + ince ayar + korpus

| | |
|---|---|
| Kaynak | `msd-for-monai` S3 `Task07_Pancreas.tar` (11,8 GB); indirme Lambda'da 43 MB/s, 5 dk |
| Kurum / faz | Memorial Sloan Kettering (NY); portal venöz; pankreas kitlesi rezeksiyonu hastaları (PMC9287542) |
| Lisans | CC BY-SA 4.0 |
| Etiketler | `dataset.json` (tar içinden okundu): **1 = pancreas, 2 = cancer**; 281 etiketli, 139 etiketsiz test görüntüsü. tar'da AppleDouble `._*` dosyaları vardı (`._dataset.json` dahil) → silindi |
| Bizim kullanım | **Dondurulmuş iç test 57** (`frozen_test`, k=5 fold 0 seed 0, tümörlü/tümörsüz tabakalı; 281/281 tümörlü olduğu için tabaka tek) · ince ayar **224** (organ + tümör) · ön eğitim korpusu **363** (224 + 139 etiketsiz; 57 test hariç) |
| QC (281 vaka, `pankreas_etiket_qc.py`) | Yön hepsi RAS; CT = etiket ızgarası (şekil + affine) 281/281; etiket değerleri yalnız {0,1,2}; tümör organa ≤1 mm bitişik 281/281; organ maskesi tümörü **kapsamıyor** (kapalı delik 0); organ HU medyanı p5/p50/p95 = **30 / 89 / 133**, 14 vaka <30 HU (yağlı/atrofik ya da faz sapması), test vakası `pancreas_393` −18 HU; organ hacmi 33–147 cm³ (p5–p95); tümör 1,2–39 cm³ (p5–p95), 732 cm³'lük bir dev kitle (`pancreas_415`); kesit kalınlığı ağırlıkla 2,5 mm |
| Sızıntı ilişkisi | PANORAMA ⊃ Task07 (194) · AbdomenAtlas ⊃ Task07 (MSD-Pancreas 216 + Decathlon_pancreas 89) · AbdomenCT-1K ⊃ Task07 · ULS23 ⊃ Task07 · ⚠️ PancancerCTSeg ⊃ Task07 (doğrulanmadı) · Task08/09/10 aynı kurum (hasta tekrarı denetlenmedi, L10) · **Oktay'ın karaciğer kodlayıcısı bu seti gördü** (kullanılmadı) |

## B2. TotalSegmentator v2 — organ-yalnız + korpus

| | |
|---|---|
| Kaynak | Zenodo 10047292 `Totalsegmentator_dataset_v201.zip` 23,6 GB, **md5 doğrulandı** (`fe250e57…`) |
| Kurum | Basel Üniversite Hastanesi rutin klinik (Wasserthal 2023); politravma, abdomen-pelvis vb. çeşitli protokoller (`meta.csv`: yaş, cinsiyet, cihaz, kVp, patoloji) |
| Lisans | CC BY 4.0 |
| İçerik | 1.228 vaka, 1,5 mm izotropik, `sXXXX/ct.nii.gz` + `segmentations/<organ>.nii.gz` (ikili). Pankreas = `pancreas.nii.gz` (sınıf 7, `map_to_binary.py`) |
| Bulgular | `pancreas.nii.gz` 1.228/1.228'de var; **811 dolu, 417 boş** (FOV dışı); dolu olanlarda hacim p5/p50/p95 = 3 / 60 / 107 cm³; 111'i <20 cm³ (kısmen FOV'da) |
| Bizim kullanım | `data/raw/ts_pancreas/` = pankreas ≥ 20 cm³ olan **700** vaka (sembolik bağ, `ts_pancreas_hacim.csv`); organ-yalnız ince ayar + korpus; ROI kırpma **yok** (yönerge: karaciğerde 60 mm kırpık uzak negatifleri yok etmişti) |
| QC (önbellek) | 11 red (organ eşiği), 4 spacing sapması >%0,5 (`s0237, s0520, s0740, s1346`) → korpustan düşürüldü |
| Sızıntı ilişkisi | AbdomenAtlas ⊃ TotalSegmentator (485 satır) — AbdomenAtlas kullanılmadığı için sorun değil; Task07/PANORAMA ile kurum düzeyinde ayrık (**içerik karşılaştırması yapılmadı**) |
| Not | Bu set, TS `liver_lesions` modelinin eğitim seti (Zenodo 20272572, 842 vaka) **değildir** |

## B3. AMOS22 — organ-yalnız + korpus

| | |
|---|---|
| Kaynak | Zenodo 7155725 `amos22.zip` 24,2 GB, **md5 doğrulandı** (`67717b2a…`) |
| Kurum | Longgang Bölge Halk Hastanesi + Merkez Hastanesi, Shenzhen; çok tarayıcı (CT+MRI) |
| Lisans | CC BY 4.0 |
| İçerik | 600 etiketli (500 CT = 0001–0500, 100 MRI = 0501–0600, MRI alınmadı); 15 organ; CT'lerde ham değerler ≥0 (ofsetli) → `--hu-offset-auto` (−1024) |
| Etiket teyidi | Dokümanda indeks listesi yok; organ sırası (spleen, R/L kidney, gallbladder, esophagus, **liver=6**, stomach, aorta, IVC, **pancreas=10**, …). Dosyada teyit (amos_0001/0004/0005): değerler 0–15; etiket 10 karaciğer (6) ile dalak (1) arasında, orta hattın solunda, 29–50 cm³ → pankreas ✓ |
| Bizim kullanım | Organ-yalnız ince ayar **300** (labelsTr 200 + labelsVa 100) + etiketsiz korpus **200** |
| QC (önbellek) | 3 red (pankreas <20 cm³, ör. amos_0067 19 cm³) |
| Sızıntı ilişkisi | FLARE23 ⊃ AMOS, AbdomenAtlas ⊃ AMOS (ikisi de kullanılmadı); Task07/NIH ile kurum ayrık, içerik karşılaştırması yok |

## B4. KiTS23 — etiketsiz korpus

| | |
|---|---|
| Kaynak | Hugging Face `neheller/KiTS-Challenge-Imaging` (1.280 dosya; `images/`, `segmentations/`, `interpolated/`); `hf download` ~160 MB/s, 7 dk; 89 GB (interpolated 49 GB silindi) |
| Kurum | University of Minnesota Medical Center + M Health Fairview; böbrek tümörü nefrektomi kohortu |
| Lisans | CC BY-NC-SA 4.0 (akademik) |
| Bizim kullanım | 489 CT, yalnız etiketsiz ön eğitim (böbrek etiketleri kullanılmadı) |
| QC (önbellek) | 1 red (`case_00464`: gövde medyanı 56 → HU ölçeği/ofset şüphesi) |
| Not | Kaggle aynaları KiTS19'dur, kullanılmadı |

## B5. Pankreas ön eğitim korpusu — sayım

| Adım | Sayı |
|---|---|
| Manifest (Task07 363 + TS 700 + AMOS 500 + KiTS 489) | 2.052 |
| − dondurulmuş test | zaten hariç (57) |
| − önbellek QC reddi (TS 11, AMOS 3, KiTS 1) | 2.037 |
| − spacing sapması >%0,5 (TS 4) | **2.033** (ön eğitimde kullanılan) |

Denetim (`split_audit.json`): `eğitim∩test` 0 · `pretrain∩test` 0 · `pretrain∩iç_test` 0 · `pretrain∩eğitim_dışı` 0 · boş küme: `eğitim∩doğrulama` (doğrulama split'i eğitim içinden 8 vaka, tabloda yok) ve `pretrain∩dış_test` (dış test tanımsız). `audited_level: name_only`; tüm checksum'lar `pending`.

## B6. Pankreas veri akışı

```
Task07 tar ─► frozen_test (57) ─┐
TS-v2 zip (md5) ─► ts_pancreas (700, ≥20 cm³)      │
AMOS zip (md5) ─► CT 500 / etiket 300              ├─► pankreas_splits.py (splits.csv: test 57, train 2.052)
KiTS23 HF ─► images 489                            │        │
                                                   ▼        ▼
                                pretrain_manifest --exclude-ids/--eval-ids --require-sources-covered
                                (içerme grafiği + eval_family + yasak listesi) ─► split_audit.json (clean)
                                                   ▼
                                pankreas_cache.py ─► 1 mm izotropik npz: full 281 / organ 986 / unlab 827
                                                   ▼
                                qc_cache (organ eşikleri 20–400 cm³) ─► manifest_pre (2.037)
                                                   ▼
                    pre_jepa (12k) ─► ft_jepa (20k) ┐
                    ft_none (20k, rastgele)          ├─► make_pairs / evaluate / bootstrap / compare
```

---

# BÖLÜM C — Kullanılmayan kaynaklar ve gerekçeleri

| Kaynak | Proje | Neden kullanılmadı |
|---|---|---|
| **NIH Pancreas-CT** (TCIA, 80 sağlıklı, portal venöz, CC BY 3.0; #25/#70 = #2 kopyası kaldırılmış) | Pankreas | Karar bekliyor: tümörsüz test seti (özgüllük/FP) önerildi; korpusa alınmadı |
| **PANORAMA** (Zenodo 11034178, 2.512 CT, Radboud/UMCG, CC BY-NC 4.0) | Pankreas | 194 Task07 + 80 NIH vakası içeriyor, dosya adları anonim → iç testi kirletebilir; parankim/damar etiketleri AI üretimi, PDAC'ın 194'ü otomatik. Dış test için ancak elle etiketli 482 + içerik dedup'ı sonrası |
| **AbdomenAtlas 3.0** | Pankreas | Task07 (305 satır) + NIH içeren derleme, adla ayıklanamaz |
| AbdomenCT-1K, FLARE22/23, ULS23, PancancerCTSeg | İkisi | LiTS ve/veya Task07/NIH/HCC-TACE içeren derlemeler; dosyalar anonim → denetim kör |
| CT-ORG | İkisi | TCIA sayfası "çoğu hacim LiTS'ten ödünç" diyor, eşleme tablosu yok |
| MSD Task08 / Task10 / Task09 | Pankreas | Task07 ile aynı kurum (MSK), hasta tekrarı dedup'sız |
| LiTS | Pankreas | Pankreas testiyle ilgisi yok; LiTS zinciri yasak listesinde tutuldu |
| 3D-IRCADb | Karaciğer | = LiTS 28–47 |
| PaNSegNet / PanSegData | Pankreas | MRI (T1/T2); bu kol BT |
| Rad-JEPA 3D, CT-FM, VoCo, SuPreM ağırlıkları | İkisi | Ön eğitim korpusları test setlerimize karşı denetlenemiyor (CT-FM ⊃ HCC-TACE, SuPreM ⊃ AbdomenAtlas 1.1 ⊃ LiTS) |
| Oktay'ın karaciğer kodlayıcısı | Pankreas | Korpusunda Task07 var → pankreas testi için sızıntılı |

---

# BÖLÜM D — Bölünme özeti

| Proje | Eğitim | Doğrulama | İç test | Dış test | Ön eğitim korpusu | Tümörsüz test |
|---|---|---|---|---|---|---|
| Karaciğer | 2.197 (AbdomenAtlas) | 387 | 317 (129 tümörlü) | LiTS 131 (118 tümörlü) | — (V-JEPA 2: doğal video) | iç test 189 + LiTS 13 |
| Pankreas | 224 etiketli + 986 organ-yalnız | 8 (eğitimden) | 57 (hepsi tümörlü) | yok | 2.033 (Task07 363, TS 700, AMOS 500, KiTS 489 − QC) | yok |

# BÖLÜM E — Kanıt düzeyi ve açık kalanlar

| | Karaciğer | Pankreas |
|---|---|---|
| Kimlik/geometri düzeyi ayrıklık | ✅ | ✅ |
| İçerik (hash / `match_crop`) düzeyi | ❌ yapılmadı | ❌ yapılmadı (`name_only`) |
| Etiket sızıntısı | ⚠️ AbdomenAtlas tümör maskeleri LiTS-türevi AI (L17) | ✅ Task07 uzman etiketi; PANORAMA AI etiketleri kullanılmadı |
| Dış test | LiTS (tek) | yok (K2 boş geçiyor) |
| Tümörsüz / özgüllük | ✅ | ❌ |
| Kurum düzeyi ayrıklık beyanı | AbdomenAtlas'ta kurum bilinmiyor (%90 tarayıcı kayıtsız) | TS Basel / AMOS Shenzhen / KiTS Minnesota / Task07 MSK — beyan, içerik teyidi yok |

Bir sonraki adım (her iki proje, ~1 saat, Lambda açıkken): 131 LiTS ve 57 Task07 hacminin içerik parmak izini eğitim/korpus hacimlerine karşı taramak (`src/provenance/match_crop.py`) → `audited_level: hash_confirmed`.
