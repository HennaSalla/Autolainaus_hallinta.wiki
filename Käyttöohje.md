# Autolainaussovelluksen hallintakäyttöliittymä

Hallintakäyttöliitymästä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä myös autojen tiedot. Ne tallentuvat tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväkirjatiedot.

## Sovelluksen käyttöönotto

Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä.
Asetukset löytyvät `Asetukset`-valikosta:

![image](https://github.com/user-attachments/assets/8886332e-c4b2-484a-ac7b-296f8e6f92ed)

_Asetukset avataan avaamalla Asetus-valikosta (1) Muokkaa... (2)._

Jos tietokanta on asennettu samaan tietokoneeseen hallintasovelluksen kanssa asetukset ovat seuraavat:

![image](https://github.com/user-attachments/assets/9d8804b7-6a9d-4228-a38f-524233176852)

_Tietokantapalvelimen oletusasetukset_

Kysy käytettävä salasana tietokantapalvelimen pääkäyttäjältä. Salasana tallenetaan tietokoneelle salakirjoitettuna ja se syötetään kun järjestelmä otetaan käyttöön tai jos salasana halutaan tietoturvasyistä muuttaa.

## Käyttäjien lisääminen

Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kenttiin ja paina `Tallenna`-painiketta. Jos käyttäjä omistaa ajokoritn jolla saa ajaa vain auttomaattivaihteisella autolla napsauta rasti `Vain automaattiviahteet` ruutuun. Taulukossa näkyvät aiemmin tallenettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti. Sivun alareunassa olevasta tulukosta näkee jo rekisteröidyt lainaajat.

![image](https://github.com/user-attachments/assets/5ab6f513-26c9-4eec-8202-2b24d8c0d75d)

Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen.

![image](https://github.com/user-attachments/assets/1e9a5089-2987-4c9d-9c6b-95f68806c8dc)

_Virheilmoitus, joka kertoo, että lainaajan tiedot ovat jo tietokanassa. Virheilmoitus kuitataan painamalla `OK`- painiketta (1). Jos haluaa teknisen selityksen virheen syystä, se saadaan painikkeella (2), jonka nimi on `Show Details...` sen saa piiloon painamalla painiketta `Hide Deatails` (2)_

## Autojen lisääminen

Autosta syötetään rekisterinumero, merkki- ja mallitiedot sekä kuinka monta autoon mahtuu kuski mukaan luettuna. Automaatti vaihteistolla varatuissa autoissa rastitetaan `Automaattiviahteinen` vaihtoehto. Lisä tietona laitetaan myös autonvastuuhenkilön nimi jonka ei tarvitse olla tietokannassa, vaan kyseessä on vapaamuotoinen tieto. Ruudun alareunassa olevasta taulukosta näkyy jo tallenettujen autojen tiedot.

![image](https://github.com/user-attachments/assets/b8c6bef6-107a-4b4f-896a-c0fe61aa9d5e)

_Ajoneuvon perustiedot (1), kuvan lisäyspainike (2) ja tallennapainike(3)_

### Auton kuva

Auton kuva liitetään auton lisäämisen yhteydessä ennen ajoneuvon tallentamista. Soveluksessa voidaan käyttää `jpg` ja `png`-kuvia. Oletuksena sovellus etsii kuvat käyttäjän `Kuvat`-kansiosta.

![image](https://github.com/user-attachments/assets/fb9d97a4-56e5-4a36-b077-e36d3b04617a)

![image](https://i.imgur.com/1Ro6kmM.png)

_Vihreää nappia kamerakuvalla varustettuna painamalla saa auki käyttäjän `Kuvat`-kansion._

## Raportit

Raportti välilehdeltä pystytään tarkistamaan kaikkien rekisteröityjen autojen ajo tiedot sivun alanurkassa olevasta tulukosta jossa nähdään auton rekisterinumero, auton merkki, lainaajan henkilötunnus sekä etu- ja sukunimi ja päivämäärä koska auto on otettu ja palautettu. Raporttisivu näyttää seuraavalta:

![image](https://github.com/user-attachments/assets/5474f2dc-6169-4405-8637-cab8a0691351)

_Reporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitelluista ajotiedoista (`ajopaivakirja`) tai autoittain lajitellusta ajopäiväkirjasta (`autoittain`). Raportteja voi tarkistella tietystä päivämäärästä alkaen (2) haluttuun päivämäärään saakka (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tietyn henkilön henkilötunnuksen perusteella (4). Tai tietyn auton rekisterinumeron perusteella (5). Sekä henkilö- että autorajoitusta voidaan käyttää saman aikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä. Kuin halutut tiedot on syötetty paina `Hae`-painiketta (6)._

## Käyttäjien ja autojen poistaminen

Käyttäjän voi poistaa vain silloin jos hänellä ei ole lainauksia listoilla. Eikä myöskään ajossa olevaa autoa voi poistaa.Tästä syystä käyttäjien ja ajoneuvojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinnin jälkeen. Arkistointi tehdään tietokannan hallintajärjestelmän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/user-attachments/assets/00e409c3-88c9-41fc-b387-cd895df44e34)

_Käyttäjän poistaminen on yksinkertaista. Ensimmäisenä pitää valita listalta haluamasi henkilö ja napsauttamalla jotian solua riviltä jossa on käyttäjän tiedot (1) jonka lisäksi sivun alalaitaan tulee myös teksti joka kertoo kyseisen henkilön henkilötunnuksen. Kuin tämä on tehty aktivoituu `Poista`-painike (2) jota napsauttamalla käyttäjä poistuu tietokannasta._

![image](https://github.com/user-attachments/assets/b60f405f-a2f9-4a48-9185-8eee7c7e1c26)

_Ajoneuvon positaminen on yksinkertaista. Ensimäisenä pitää valita listasta haluamasi kulkuneuvo ja napsauttamalla jotian solua kyseiseltä riviltä jossa on ajenuvontiedot (1) ja tämän jälkeen sivun alareunaan tulee viellä kyseisen auton rekisterinumero. Kuin tämä on tehty aktivoituu `Poista`-painike (2) jota napasuttamalla auto poistuu tietokannasta._

