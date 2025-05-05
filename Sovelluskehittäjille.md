# Sovelluksen rakenne

Sovellus on **Python 3.12** -versiolla kirjoitettu **PySide6**-sovellus. Sovellus on muutettu ajettavaksi tiedostoksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennus. Sovelluksen lähdekoodi on tallennettu tähän repositorioon. Mukana ovat myös PyInstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
| --- | --- |
`administrative.py` | Varsinainen ohjelma
`administrative_ui.py` | Sovelluksen käyttöliittymä Python-muodossa
`administrative.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`aboutDialog_ui.py` | Tietoja ohjelmasta -dialogin käyttöliittymä Python muodossa
`aboutDialog.ui` | Tietoja ohjelmasta -dialogin käyttöliitymä QtDesigner-muodossa 
`settingsDialog_ui.py` | Asetusdialogin käyttöliittymä Python-muodossa
`settingsDialog.ui` | Asetusdialogin käyttöliittymä QtDesigner-muodossa
`settings.json` | Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`adminPictures.qrc` | Tuo harmaan kameran kuvan auton kuvan tilalle QtDesigner-muodossa
`adminPictures_rc.py` | Tuo harmaan kameran kuvan auton kuvan tilalle Python-muodossa


## Moduulit

Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksessa. Mooduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
| --- | --- |
`dbOperation.py` | Tietokantaoperaatiot: haku ,lisäys, päivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen 

## Tarvittavat kirjastot

Sovellus käyttää PySide6:n kirjastoja käyttöliittymän toimimiseen. Tietokantaoperaatioissa käytetään Psycopg2-kirjastoa ja salauksessa cryptography-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt` tiedostosta.

## Toimenpiteet repositorion kloonaamisen jälkeen

Kun repositorio on kloonattu tai siitä on luotu fork, tehdään ohjelmointiympäristön vaatimat asetukset. Sovellus on kirjoitettu `Python 3.12.7`-sersiolla. Sitä varten luodaan virtuaaliympäristö komenolla `python -m venv venv`. Jos koneessa on asennettuna oikea python versio, riittää, että virtuaaliympäristö aktivoidaan komenolla `./Activate.ps1` hakemistossa `venv\scripts`. Jos koneessa on usempia Python-versioita virtuaaliympäristö luodaan komenolla `py -3.12 -m venv venv`. Virtuaali ympäristön aktivoinnin jälkeen on syytä varmistaa tilariviltä, että visual Studio Code on ottanut tämän tulkin käyttöön. Jos aktivointi ei onnistu puuttuvien oikeuksien takia, suorita pääkäyttäjänä **Powershell**-komento `Set -ExecutionPolicy -ExecutionPolicy RemoteSigned`, joka mahdollistaa paikallisesti tallennettujen PowerShell-skriptien suorittamisen. 

Kun virtuaali ympäristö on luotu ja otettu käyttöön, asennetaan tarvittavat kirjastot komenolla `pip install -r requirements.txt`. Sovelluksen toiminta testataan suorittamalla `administrative.py`.

# Sovelluksen muuttaminen ajettavaksi tiedostoksi

Sovellusta voidaan käyttää lähdekoodista Python-tulkin avulla. Jakelua varten se kannattaa kuitenkin muuttaa ajettavaksi tiedostoksi. Muunnos tehdään **PyInstaller**-ohjelmalla. Ohjelma asennetaan komenolla `pip install -U pyinstaller`. Qt-sovelluksen pääohjelma esikäänetään, jolloin tehdään tarvittavat hakemistot ja konfiguraatiotiedosto tulevia käänöksiä varten. `administrative.py` käänetään komenolla `pyinstaller administrative.py`.

Esikäänös luo kansiot `dist` ja `build`, johon sovellus käänetään. Myöhempiä käänöksiä varten luodaan `.spec`-tiedosto. Seuraavassa esimerkissä on `administrative.spec`-tiedoston sisältö:

```spec
# -*- mode: python ; coding: utf-8 -*-


a = Analysis(
    ['administrative.py'],
    pathex=[],
    binaries=[],
    datas=[],
    hiddenimports=[],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
    optimize=0,
)
pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name='administrative',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    console=True,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)
coll = COLLECT(
    exe,
    a.binaries,
    a.datas,
    strip=False,
    upx=True,
    upx_exclude=[],
    name='administrative',
)
```

Konfiguraatiotiedostossa oleva `datas`-listaan lisätään tarvittavat lisätiedostot, kuten asetustiedostot jne. Tiedostosta saadaan myös poistettua Python-konsoli lopullisesta versiosta.

### Tiedostojen lisääminen asennuspakettiin

Seuraavassa kuvassa näkyy pyinstallerin luoma `dist`-hakemisto resurssien hallinasta katsottuna. Sovelluksen vaatimat kirjastot ja moduulit on pakattu `_internal`-kansioon `.pyd`-muodossa. Sovelluksen koodi on käänetty `.exe`-tiedostoksi `administrative.exe`. Asetustiedosto `settings.jason` on luotu sovelluksesta käsin. Se olisi voitu myös kopioida käännöksen yhteydessä lisäämällä `datas=[]`-listaan tiedoston nimi ja suhteellinen polku suhteessa `.exe`-tiedostoon. Nimi ja polku määritellään monikkona (tuple), esim. `datas=[('settings.json', '.')],`.

Ressursit, kuten kuva- ja äänitiedostot kannattaa tallentaa saman nimiseen kansioon, kuin mitä lähdekoodissa on käytetty. Esim. `noPicture.png`, joka sijaitsee repositotion `uiPictures`-kansiossa voidaan kopioida sovellukseen seuraavalla monikolla (tuple) `('uiPictrues/noPicture.png', 'uiPictrues')`. Jokerimerkkien avulla voidaan kopioida kaikki tietyn tyyppiset tiedostot, esim. png-kuvatiedostot, `(uiPictures/*.png' ,'uiPictures')`. PyInstallerissa voidaan käyttää hakemistoerottimena sekä Windowsin `\`-merkkiä, että muisssa käyttöjärjestelmissä käytettyä `/`-merkkiä. Huomaa että nykyisin `\` on myös erikoismerkki tunniste (escape character), jolloin kenoviiva on `\\`. Tämä saattaa aiheuttaa ongelmia käänöksesn seuorittamisessa, joten kanattaa käyttää kauttaviivaa `/`.

Sovellus ei kuitenkaan aina osaa hakea tiedostoja `_interinal`-kansiosta. Autolainaussovelluksen kuva- ja äänikansiot kopioidaan ennen lopullisen jakelupeketin tekoa sovelluksen kansioon, joka on hallintasovelluksessa `dist\administrative`. Myös `settings.json`-tiedoston voi kopioida, jolloin sovelluksella on olletusarvot sisältävä asetustiedosto valmiina.

# Asennusohjelman rakentaminen

Sovelluksen asentaminen tapahtuu **NSIS**-ohjelman avulla. Repositoriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennus skriptien rakentamiseen. Varsinaisen asennus skriptin nimi on `administrative.nsi`.

Asennuus skripti käänetään asennusohjelmaksi joko **NSIS**-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinketaisen asennuspaketin kopioimalla repositorion `dist\administrative`-hakemiston sisällön ja tekemällä siitä **zip**-pakatun tiedoston ja käytämällä NSIS-ohjelman toimintoa `installer based on .ZIP file`.

## Asennuksen jälkeen suoritettavat käyttöoikeudet
Jos sovellus asennetaan `Program Files`-hakemistoon käyttäjällä ei ole oikeutta muokata tiedostoja. Hän tarvitsee kuitenkin oikeuden asetusten muuttamiseen `settings.json`-tiedostoon ja ajoneuvon kuvan päivittämiseen `currentCar.png`-tiedostoon. Oikeudet voidaan antaa joko käsin tai seuraavan komentojonon avulla:

```bat
icacls "C:\Program Files\AutolainausHallinta\settings.json" /grant "STARASOFT\Domain User":(m,wdac) 
icacls "C:\Program Files\AutolainausHallinta\currentCar.png" /grant "STARASOFT\Domain User":(m,wdac) 
```

Komentojonoa voi kutsua myös asennusohjelman pääteeksi lisäämällä nsi.skriptiin

```NSIS
!include PostExec.nsh
...
${PostExec1} giveUserRights.bat
```