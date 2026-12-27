3D Scanner Pro 0.4.1 - korjattu PWA-testiversio

Korjaukset:
- HTML-sivulle lisätty puuttuvat laaduntarkistus-, mitta-, canvas- ja STL-elementit.
- 3D-laatikkomallia voi pyörittää sormella ja sen mittoja muuttaa.
- Laatikosta voi ladata STL:n.
- Kuvien laaduntarkistus on käytettävissä.
- Aiemman 0.3/0.4-version IndexedDB-tietokannan nimi ja rakenne säilytetty.
- PWA:n välimuistin versionumero vaihdettu, jotta uusi sivu latautuu.

Asennus GitHubiin:
1. Pura ZIP. Lataa viisi tiedostoa (index.html, icon.svg, manifest.webmanifest, sw.js, README.txt) suoraan repositorion juureen.
2. Vahvista muutokset GitHubissa (Commit changes).
3. Avaa https://tuomassim-dot.github.io/3DScannerPro/ Chromessa ja päivitä sivu. Odota Pages-julkaisua tarvittaessa.
4. Jos näet vanhan version, sulje asennettu PWA ja avaa uudelleen tai tyhjennä VAIN sivun välimuisti. Älä poista sivuston tallennustietoja: vanhat kuvat ovat niissä.

Rajoitus: 3D-esikatselu on mittoihin perustuva laatikko, ei valokuvista rekonstruoitu 3D-malli. Tämä ei ole mittalaite.
