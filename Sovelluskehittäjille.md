## Sovelluksen rakenne
Sovellus on Pyhton 3.12 -versiolla kirjoitettu PySide6-sovellus. Se on muutettu ajettavaksi tiedostoksi PyInstaller-ohjelmalla ja siitä on tehty NSIS-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana ovat myös PyInstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

`Tiedosto tai hakemisto` | Käyttötarkoitus
|--- | ---| 
`administrative.py` | Varsinainen ohjelma
`administrative_ui.py` | Sovelluksen käyttöliittymä Python-muodossa
`administrative.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`aboutDialog_ui.py` | Tietoja ohjelmasta -dialogin käyttöliittymä Python-muodossa
`aboutDialog.ui` | Tietoja ohjelmasta -dialogin käyttöliittymä QtDesigner-muodossa
`settingsDialog_ui.py` | Asetusdialogin käyttöliittymä Python-muodossa
`settingsDialog.ui` | Asetusdialogin käyttöliittymä QtDesigner-muodossa
`settings.json` | Tietokantayhteyden asetukset
`lendingModules` | Hakemistossa on sovelluksen käyttämät Python-moduulit

## Moduulit


