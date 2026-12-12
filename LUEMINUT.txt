ALKOHOLILASKURI – puhelinsovellus (PWA)
Versio 2026-12-12g
Kielet: suomi, ruotsi ja englanti. Kieli valitaan oikeasta yläkulmasta (FI / SV / EN);
oletuksena on puhelimen kieli.
Oletuksena elektroninen mittaus (esim. Anton Paar DMA 35) ja määrät kiloina.

Kansiossa on valmis sovellus: index.html, manifest.webmanifest, sw.js ja icons/.
Sovellus toimii kokonaan puhelimessa. Laskenta tehdään laitteessa, eikä tietoja lähetetä minnekään.
Ensimmäisen avauksen jälkeen se toimii ilman verkkoyhteyttä.

1) JULKAISE KANSIO HTTPS-OSOITTEESEEN (kerran)
   Puhelin asentaa sovelluksen vain https-osoitteesta. Mikä tahansa staattinen palvelu käy, esim.:
   - GitHub Pages: uusi repo -> lataa kansion sisältö -> Settings > Pages > Deploy from branch.
   - Netlify Drop (app.netlify.com/drop): vedä kansio selaimeen.
   - Yrityksen oma verkkosivu tai intranet, jos se on https.
   Kansion sisältö kopioidaan sellaisenaan, mitään ei tarvitse asentaa tai kääntää.

2) ASENNA PUHELIMEEN
   Android (Chrome): avaa osoite -> valikko ⋮ -> "Asenna sovellus" / "Lisää aloitusnäyttöön".
   iPhone (Safari): avaa osoite -> Jaa-painike -> "Lisää Koti-valikkoon".
   Avaa sovellus kerran verkossa. Ohje-välilehden alareunassa lukee silloin "toimii ilman verkkoa".

3) PÄIVITYS
   Korvaa julkaistut tiedostot uusilla. Puhelin hakee päivityksen, kun sovellus avataan verkossa,
   ja ottaa sen käyttöön seuraavalla avauskerralla.

ILMAN JULKAISUA
   Alkoholilaskuri.html on sama laskuri yhtenä tiedostona. Androidissa sen voi tallentaa puhelimeen
   ja avata Chromella. iPhonessa tiedostoja-sovellus ei yleensä aja laskuria, joten käytä julkaistua versiota.

Syötteet tallentuvat vain kyseisen puhelimen selaimeen.
