## emmaandtheo.ee – kohustuslik enne igat tööd

See plugin töötab päris e-poes emmaandtheo.ee. Enne esimest käsku loe kaustast
`C:\Users\User\OneDrive - Wonom Digital OÜ\Wonom juhendid\`:

1. `wonom-pluginad-serveri-koormuse-reeglid.md` – eriti punkt 3.5 (live'i kontroll väljast)
2. `wonom-woocommerce-plugin-alus.md`
3. `wonom-dev-testkeskkond.md`
4. `pluginate-tooplaan-ja-jarjekord.md` – kas sinu plugin on järjekorras ja mis on lubatud
5. `vestluste-kaivitus-ja-raport.md` – kuidas tööd alustada ja RAPORT lõpus
6. `live-tegevuste-logi.md` – viimased read

Reeglid, mida ei tohi kunagi rikkuda:
- Live'i (emmaandtheo.ee) ei kontrollita tsüklitega ega küsita sealt pluginate/teema faile (readme.txt jms).
- Versiooni vaata lehe HTML-ist (`?ver=`), kuni 3 kontrolli vähemalt 60 s vahega. Oota Erki sõna „uuendatud“, ära küsi järele.
- Kui live vastab veaga (403, 429 või keelamise teade) → lõpeta kohe kõik päringud ja ütle Erkile.
- Iga uus versioon läheb enne testkeskkonda (dev). Live'i paigaldab Erki.
- Enne iga live'i puudutavat sammu kirjuta rida faili `live-tegevuste-logi.md` (alustatud) ja pärast (lõpetatud või PROBLEEM).
- Kui midagi läheb valesti, kirjuta logisse PROBLEEM, peatu ja ütle Erkile: „anna serveri vestlusele teada“.
- Laosüsteemi, maksete, tarne ja serveri seadeid ei puututa. Vahemälu täistühjendust ei tehta.
- Paroole ja võtmeid ei sisestata ega kirjutata repo'sse. Serveri andmeid, testkeskkonna aadressi ega turvatarkvara infot repo'sse ei panda (hoidla on avalik).
- Töö lõpus kirjuta RAPORT ja ära alusta järgmist etappi ise.

Kui hook „WONOM LIVE GUARD“ käsu blokeerib, ära proovi seda teise kujuga. Ütle Erkile, mida tahtsid kontrollida.

# Wonom kampaaniad (wonom-kampaaniariba)

Enne tööd loe läbi juhendid kaustast C:\Users\User\OneDrive - Wonom Digital OÜ\Wonom juhendid (wonom-woocommerce-plugin-alus.md, wonom-pluginad-serveri-koormuse-reeglid.md ja wonom-dev-testkeskkond.md). Need failid ei tohi sattuda reposse ega GitHubi ja neid ei tohi sellest kaustast mujale tõsta ega kopeerida.

## Väljalase

Väljalaske skript asub plugina kaustast üks tase kõrgemal (väljaspool hoidlat). Enne väljalaset lisa `CHANGELOG.md`-sse sektsioon `## X.Y.Z - AAAA-KK-PP` ja `readme.txt`-sse sama versiooni kirje.

    ..\build-release.ps1 -Version X.Y.Z -Release

Skript tõstab versiooni, ehitab ZIP-i (ilma `*.md` ja arendusfailideta), teeb commiti, pushib ja loob GitHubi väljalaske, mille märkmete esimene rida on „TESTIMATA”. Üks versioon korraga. Testis ja live'is uuendab ainult Erki, alati enne testis.
