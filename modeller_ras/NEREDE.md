# Modeller depolamada (13 Ekim 2026)

Yerel kopyalar yer acmak icin silindi; silmeden once md5 ile depolamadaki kopyayla birebir ayni oldugu dogrulandi.
Lambda "Liver" depolamasi (Utah), /lambda/nfs/Liver/:

| yerel (eski) | depolama | not |
|---|---|---|
| modeller_ras/kol_a_vjepa_en_iyi.pt | cikti_ras/kol_a_vjepa/en_iyi.pt | **yerelde de duruyor** (55 MB), abstract'in nihai V-JEPA modeli |
| modeller_ras/kol_b_rastgele_en_iyi.pt | cikti_ras/kol_b_rastgele/en_iyi.pt | 1.36 GB, abstract'in nihai rastgele kontrol modeli |
| modeller/kol_a_vjepa/en_iyi.pt | cikti22/kol_a_vjepa/en_iyi.pt | eski hat (yon duzeltmesiz) |
| modeller/kol_b_rastgele/en_iyi.pt | cikti22/kol_b_rastgele/en_iyi.pt | eski hat |
| modeller/kol_a_k4/en_iyi.pt | cikti22/kol_a_k4/en_iyi.pt | eski hat |
| modeller/kol_d_inceayar/en_iyi.pt | cikti22/kol_d_inceayar/en_iyi.pt | eski hat |

Geri almak: depolamaya bagli bir Utah makinesinden `scp ubuntu@<ip>:/lambda/nfs/Liver/cikti_ras/kol_b_rastgele/en_iyi.pt modeller_ras/kol_b_rastgele_en_iyi.pt`
