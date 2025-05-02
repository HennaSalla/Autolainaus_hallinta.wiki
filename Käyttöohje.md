# Autolainaussovelluksen hallintakäyttöliittymän ohjeet

Hallintakäyttöliittymästä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä autojen tiedot. Ne tallentuvat tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväkirja tiedot. Sovelluksen käyttöliittymä koostuu sivuista ja valikkoriviltä päästään muuttamaan sovelluksen asetuksia ja lukemaan käyttöohjeita.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/uiOwnerAll.png)

_Sovelluksen ikunassa näkyy valikko-rivi (1), sivut eri toiminpiteille (2) ja yksityiskohtaiset tiedot (3)_

## Sovelluksen käyttöön otto

Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä. Asetukset löytyvät `Asetukset`-valikosta

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/openSettingsMenu.png) 

_Asetukset avataan avaamalla Asetus-valikosta Muokkaa..._

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/settingDialoge.png)

_Tietokantapalvelimen oletusasetukset_ 

Kysy käytettävää salasanaa tietokantapalvelimen pääkäyttäjältä. Salasana tallenetaan tietokoneelle salakirjoitettuna ja se syötetään, kun järjestelmä otetaan käytöön tai jos salasana halutaan tietoturvasysistä muuttaa.


## Hallintakäyttäliitymän lainaajat sivu

### Lisää lainaaja

Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kwnttiin ja paina `Tallenna`-painiketta. Taulukossa näkyvät aiemmin tallennettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/addNewLender.png)

_Tietokenttä (1), kentän tyhjennyspainike (2) ja tallennuspainike(3)_

Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen:

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/lenderError.png)

_Virheilmoitus, joka kertoo, että lainaajan tiedot ovat jo tietokannassa. Virheilmoitus kuitataan painamalla `OK`-painiketta (1). Jos haluaa teknisen selityksen virheen syystä, se saadaan painikkeella (2), jonka nimi on `Show Details...`. Se näyttää ruudun jossa on tietokantapalvelimen antama englannin kielinen virheilmoitus. Sen saa piiloon painamalla painiketta `Hide Details` (2)._


### Lainaajan poisto

Lainaajan voi poistaa ainoastaan silloin kun tietokanassa ei ole lainaustapahtumia joissa lainaaja olisi osallisena. Tästä syystä käyttäjien poistaminen tehdään vasta ajopäiväkirjojen arkistoinin jälkeen. Arkistointi tehdään tietokannan hallinta järjestelmän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/removeLender.png)

_Käyttäjä poistetaan valitsemalla jokin solu käyttäjän riviltä (1), jonka jälkeen sivun ala parkkiin tulee näkyviin valitun lainaajan henkilötunnus (2). Kun olet varmistanut sicun ala laidasta että valittuna on oikea käyttäjä voit painaa `Poista`-painiketta (3) poistaaksesi lainaajan._

## Hallintakäyttöliitymän autot sivu

### Lisää auto

Autosta syötetään merkki- ja mallitiedot sekä henkilömäärä, mukaanlukien kuljettaja. Automaattivaihteistolla varustetuissa autoissa rastittetava ko. vaihtoehto. Lisätietona merkitään auton vastuuhenkilön nimi. Sen ei tarvitse olla tietokanassa, vaan kyseessä on vapaamuotoinen tieto. Ruudun alareunassa olevassa taulukossa näkyvät aiemmin syötettyjen ajoneuvojen tiedot.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/addNewVehicle.png)

_Ajoneuvon perustiedot (1), kuvan lisäyspainike (2), ajoneuvon kuva (3) ja tallenuspainike (4)_

### Auton kuva

Auton lisääminen yhteydessä lisätään auton kuva. Sovelluksessa voidaan käyttää `jpg`- ja `png`-kuvia. Sovellus etsii kuvia oletuksena käyttäjän `Kuvat`-kansiosta.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/openPicture.png)

_Valitse auton kuva (1) ja painaa avaa-painiketta(2). Ohjelma etsii kuvia oletuksena käyttäjän Kuvat-kansiosta._

### Auton tietojen muokkaus ja poisto

Auton tietoja voi muokatta missä kohtaa tahansa, mutta auton voi poistaa ainoastaan silloin kun tietokanassa ei ole lainaustapahtumia joissa auto olisi osallisena. Tästä syystä autojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinin jälkeen. Arkistointi tehdään tietokannan hallinta järjestelmän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/updateVehcile.png)

_Ajoneuvo poistetaan valitsemalla jokin solu auton riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (5). Auton lainaaminen voidaan lopettaa valisemalla auto (1) ja painamalla `Ei lainattavissa`-painiketta (4). Auton kuva voidaan päivittää valitsemalla se taulukosta (1), lataamalla uusi kuva (2) ja painamalla `Päivitä kuva`-painiketta (3)._

## Hallintakäyttöliitymän ajopäiväkirja sivu

Raporttit ovat suodatettavia näkymiä ajopäiväkirjaan. Tietokantaan tallettuvat autojen lainaus- ja palautusajat sekä kenellä auto on ollut käytössä ja mistä syystä. Raporttisivu näyttää seuraavalta:

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/raportsPage.png)

_Raporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitteluista ajotiedoista (`ajopaivakirja`) tai autoittain lajitellusta jaopäiväkirjasta (`autoittain`). Raportteja voi tarkistella tietystä päivämäärästä alkaen (2) ja haluttuun päivämäärään asti (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tiettyyn henkilöön henkilötunnuksen perusteella (4), tiettyyn autoon rekisterinumeron perusteella (5) tai ajon tarkoituksen perusteella (6). Kaikkia rajoituksia voi myös käyttää samanaikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä. Tiedot tulevat näkyviin `Hae`-painikkeen painamisen jälkeen (7)._

## Hallintakäyttöliittymän ylläpito sivu

Sivun toimintojen avulla voidaan lisätä ja poistaa ajoneuvotyyppejä tai ajon tarkoituksia. Ajoneuvotyyppiä ei voi poistaa, jos järjestelmässä on sen tyyppinen ajoneuvo, jolla on ajopäiväkirjamerkintöjä. Sama pätee ajon tarkoituksiin.

![image](https://github.com/HennaSalla/Autolainaus_hallinta/blob/main/docs/pictures/maintenancePage.png)

_Ajoneuvo tyypin tai ajontarkoituksen voi lisätä kirjoittamalla tieedon sille varattuun kentään (1) ja painamalla `Lisää`-painiketta (2). Painike tulee näkyviin, kun kentää muokataan. Poistaminen tapahtuu valitsemalla tieto listalta (3) jolloin valittu ruutu tulee näkyviin sivun ala laitaan (4). Valinta aktivoi `Poista`-painikkeen (5)._


