# T2Pilt GitHub 0.6.0 – kaardimoodul

Kaamera 0.4.4, GPS/OSM/Teeregister, Kiirpilt/Kõrge kvaliteet. Uus Leaflet-kaart: GPS asukoht, teemad, fotopunktid (või kaardita), märkmed, KML/GeoJSON import ja area_code-põhine KML eksport.

## Paigaldus
Laadi kõik kolm faili GitHub Pagesi juurkausta: index.html, map-module.js, teeregister-042.js. Vajab HTTPS-i. Leaflet laetakse CDN-ist. Isiklikud kaardikirjed salvestuvad ainult sama seadme localStorage'isse: ei ole pilves ega varundatud. Ühised kirjed on GitHubi versioonis välja lülitatud, sest autentitud salvestusserver puudub.

## VAAL
Sisesta otse allalaaditava KML/GeoJSON faili HTTPS URL või vali kohalik fail. VAALi ametlik avalike teenuste leht: https://vaal.viimsi.ee/openData. WFS-i GetFeature URL tuleb teenuse ja kihi järgi eraldi tuvastada; CORS võib takistada brauserist päringut. Imporditud objektid rühmitatakse omaduse area_code järgi (kui puudub, MAARATLEMATA). Väljund: iga piirkonna KML; CoMapsi impordi toimimist tuleb seadmel kontrollida. Automaatselt VAALi serverist sobiva kihi leidmist pole veel realiseeritud.

## Piirangud
Foto kaardipunkti lisamine ei tähenda foto pilve varundamist. Fotod salvestatakse endiselt JPG-failidena seadmesse. Kaardipunkt sisaldab foto nime ja metaandmeid, mitte pildi faile. Brauseri mälu tühjendamine kustutab isiklikud kaardikirjed. Leafleti CDN, OSM, Teeregister ja VAAL vajavad internetti. Testida iPhone Safaris.
