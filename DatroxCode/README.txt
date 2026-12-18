Репозиторий сборки IPA: https://github.com/GamoreOne/Iparim
(только CI / исходники iOS, НЕ хранилище базы)

База запчастей (parts.enc) — в репозитории GamoreOne/Bithlam.

КАК СОБРАТЬ IPA БЕЗ MAC
-----------------------
1. Залейте содержимое этой папки в https://github.com/GamoreOne/Iparim
     DatroxCode/
     .github/workflows/build-ipa.yml
     README.txt
2. Actions → Build unsigned IPA → Run workflow
3. Artifacts → скачайте DatroxCode-unsigned-ipa
4. Подпишите на iPhone своим сертификатом (ESign / Scarlet / GBox)

ОБНОВЛЕНИЕ
----------
Замените DatroxCode/DatroxCode/index.html → push → новый IPA.

Bundle ID: com.datrox.code
