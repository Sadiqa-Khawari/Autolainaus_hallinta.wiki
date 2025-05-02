# Autolainaussovelluksen hallintakäyttöliittymä

Hallintakäyttöliittymästä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä autojen tiedot. Ne tallentuva tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväkirjatiedot. Sovelluksen käyttölittymä koostuu sivuista ja valikkoriviltä päästään muuttamaan sovelluksen asetuksia ja lukemaan käyttöohjetta.

![image](https://github.com/user-attachments/assets/a3d2768e-a7ba-45f0-879b-4e4adf585629)

## Sovelluksen käyttöönotto

Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä. Asetukset löytyvät `Asetukset`-valikosta:

![image](https://github.com/user-attachments/assets/09f75b93-5dc7-4f7c-8d21-737c28a68551)

_Asetukset avataan avaamalla Asetus-valikosta (1) Muokkaa... (2)._

Jos tietokanta on asennettu samaan tietokoneeseen hallintasovelluksen kanssa asetukset ovat seuraavat:

![image](https://github.com/user-attachments/assets/ed5b42e0-b131-41e6-b278-a3c8cb4717a9)

_Tietokantapalvelimen oletusasetukset_

Kysy käytettävä salasana tietokantapalvelimen pääkäyttäjältä. Salasanan tallenetaan tietokoneelle salakirjoitettuna ja se syötetään kun järestelmä otetaan käyttöön tai jos salasana halutaan tietoturvasyistä muuttaa.

## käyttäjien lisääminen

Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kentiin ja paina ´Tallenna`-painiketta. Taulukossa näkyvät aiemmin tallennettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti.

![image](https://github.com/user-attachments/assets/42d7506f-380d-45df-91da-a998631f0778)

Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen:

![image](https://github.com/user-attachments/assets/f0328e2b-abcd-4ede-91e6-d3e8fae298b4)

_Virheilmoitus, joka kertoo, että lainaajan tiedot ovat jo tietokannassa. Virheimoitus kuitataan painamalla `OK`-painiketta (1). Jos haluaa teknisen selityksen virheen syystä, se saadaan painikkeell (2), jonka nimi on `Show Details....` Se näyttää ruudun jossa on tietokantapalvelimen antama englannin kielinen virheilmoitus. Sen saa piiloon painamalla painiketta `Hide Details` (2)._

## Autojen lisäminen

![image](https://github.com/user-attachments/assets/6ed06260-8062-4e36-9df6-9ebf1ee1d12d)

### Auton kuva

Auton lisäämisen yhteydessä lisätään auton kuva. Sovelluksessa voidaan käyttää `jpg`- ja `png`-kuvia. Sovellus etsii kuvia oletuksena käyttäjän `Kuvat`-kansiosta.

![image](https://github.com/user-attachments/assets/54eac16f-bdac-4c2b-8d8a-360f7056af23)

## Raportit
Raporttit ovat suodatettavia näkymiä ajopäiväkirjaan. Tietokantaan talletuvat autojen lainaus- ja palautusajat sekä kenellä auto on ollut käytössä. Raporttisivu näyttää seuraavalta:
 
![image](https://github.com/user-attachments/assets/9d187d17-fc56-445b-a739-5334503204ad)
_Raporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitelluista ajotiedoista (`Ajopaivakirja`) tai autoittain lajitellusta ajopäiväkirjasta (`Autoittain`). Raporttjeja voi tarkastella tietystä päivämäärästä alkaen (2) ja haluttuun päivämäärään asti (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tietyyn henkilöön henkilötunnuksen perusteella (4), tai tiettyyn autoon rekisterinumeron perusteella (4). Sekä henkilö- että autorajoitusta voi käyttää samanaikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä._

## Käyttäjien ja autojen poistaminen
Käyttäjän tai auton voi poistaa ainoasttan silloin, kun tietokannassa ei ole lainaustapahtumia, joissa auto tai käyttäja olisi osallisena. Tästä syystä käyttäjien ja ajoneuvojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinen jälkeen. Arkistointi tehdään tietokannan hallintajärjestemän kautta ja siitä vasta ajopäiväkirjojen arkistoinnin jälkeen. Arkistointi tehdään tietokannan hallintajärjestemän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/user-attachments/assets/72d567f6-d949-4161-921d-5441c3173b11)

_Käyttäjä poistetaan valitsemalla jokin solu käyttäjän riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (2)._

![image](https://github.com/user-attachments/assets/03f5363c-ef5f-49f5-8270-a3a89ce38ddb)

_Ajoneuvo poistetaan valitsemalla jokin solu auton riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (2)._


