# Autolainaussovelluksen hallintakäyttöliittymä

Hallintakäyttöliittymästä syötetään autoa lainaavien opiskelijoiden ja henkilökunnan tiedot sekä autojen tiedot. Ne tallentuva tietokantaan, josta saadaan lainauskäyttöliittymän kautta syötetyt ajopäiväkirjatiedot. Sovelluksen käyttölittymä koostuu sivuista ja valikkoriviltä päästään muuttamaan sovelluksen asetuksia ja lukemaan käyttöohjetta.

![image](https://github.com/user-attachments/assets/a3d2768e-a7ba-45f0-879b-4e4adf585629)
_Sovelluksen ikkunassa näkyy valikko-rivi (1), sivut eri toimenpiteille (2) ja yksityiskohtaiset tiedot (3)._

## Sovelluksen käyttöönotto

Ennen sovelluksen käyttöönottoa tarvitaan tiedot tietokantapalvelimen asetuksista. Ne saa sovelluksen ylläpitäjältä. Asetukset löytyvät `Asetukset`-valikosta:

![image](https://github.com/user-attachments/assets/ea88c6c1-26f4-4c61-a58f-dffc845d7177)

_Asetukset avataan avaamalla Asetus-valikosta (1) Muokkaa... (2)._

Jos tietokanta on asennettu samaan tietokoneeseen hallintasovelluksen kanssa asetukset ovat seuraavat:

![image](https://github.com/user-attachments/assets/ed5b42e0-b131-41e6-b278-a3c8cb4717a9)

_Tietokantapalvelimen oletusasetukset_

Kysy käytettävä salasana tietokantapalvelimen pääkäyttäjältä. Salasanan tallenetaan tietokoneelle salakirjoitettuna ja se syötetään kun järestelmä otetaan käyttöön tai jos salasana halutaan tietoturvasyistä muuttaa.

## käyttäjien lisääminen

Kirjoita käyttäjän henkilötunnus, nimitiedot ja ajokorttitiedot niille varattuihin kentiin ja paina ´Tallenna`-painiketta. Taulukossa näkyvät aiemmin tallennettujen henkilöiden tiedot. Samaa henkilöä ei voi rekisteröidä kahdesti.

![image](https://github.com/user-attachments/assets/83250337-8a95-4959-b80d-29ea86324c6f)

Jos henkilön tiedot ovat jo olemassa, ohjelma antaa virheilmoituksen:

![image](https://github.com/user-attachments/assets/f0328e2b-abcd-4ede-91e6-d3e8fae298b4)

_Virheilmoitus, joka kertoo, että lainaajan tiedot ovat jo tietokannassa. Virheimoitus kuitataan painamalla `OK`-painiketta (1). Jos haluaa teknisen selityksen virheen syystä, se saadaan painikkeell (2), jonka nimi on `Show Details....` Se näyttää ruudun jossa on tietokantapalvelimen antama englannin kielinen virheilmoitus. Sen saa piiloon painamalla painiketta `Hide Details` (2)._

## Autojen lisäminen
Autosta syötetään merkki- ja mallitiedot sekä henkilömäärä, mukaanlukien kuljettaja. Automaattivaihteistolla varustetuissa autoissa rastitetaan ko. vaihtoehto. Lisätietona merkitään auton vastuuhenkilön nimi. Sen ei tarvitse olla tietokannassa, vaan kyseessä on vapaamuotoinen tieto. Ruudun alareunassa olevassa taulukossa näkyvät aiemmin syötettyjen ajoneuvojen tiedot 

![image](https://github.com/user-attachments/assets/7df0f930-d03c-464f-9938-ffd824580bc6)
_Ajoneuvon perustiedot (1), kuvan lisäyspainike (2), ajoneuvon kuva (3) ja tallennuspainike (4)_

### Auton kuva

Auton lisäämisen yhteydessä lisätään auton kuva. Sovelluksessa voidaan käyttää `jpg`- ja `png`-kuvia. Sovellus etsii kuvia oletuksena käyttäjän `Kuvat`-kansiosta.

![image](https://github.com/user-attachments/assets/df1063bc-8aff-429c-8d9a-51f50c8a774f)
_Valitse auton kuva (1) ja paina avaa-painiketta (2). Ohjelma etsii kuvia oletuksena käyttänä Kuvat-kansiosta._

## Raportit
Raporttit ovat suodatettavia näkymiä ajopäiväkirjaan. Tietokantaan talletuvat autojen lainaus- ja palautusajat sekä kenellä auto on ollut käytössä. Raporttisivu näyttää seuraavalta:
 
![image](https://github.com/user-attachments/assets/9d187d17-fc56-445b-a739-5334503204ad)

_Raporttityypin valinta (1) mahdollistaa valinnan aikajärjestykseen lajitelluista ajotiedoista (`Ajopaivakirja`) tai autoittain lajitellusta ajopäiväkirjasta (`Autoittain`). Raporttjeja voi tarkastella tietystä päivämäärästä alkaen (2) ja haluttuun päivämäärään asti (3). Oletuksena rajaus on vuoden alusta kuluvaan päivään. Tarvittaessa tulokset voidaan rajata tietyyn henkilöön henkilötunnuksen perusteella (4), tiettyyn autoon rekisterinumeron (5) tai ajon tarkoituksen perusteella (6). Sekä henkilö- että autorajoitusta voi käyttää samanaikaisesti. Yhdessä aikarajausten kanssa voidaan selvittää esim. tietyn auton käyttöä haluttuna päivänä. Tiedot tulevat näkyviin Hae-painikeen painamisen jälkeen (7)._

## Käyttäjien ja autojen poistaminen
Käyttäjän tai auton voi poistaa ainoasttan silloin, kun tietokannassa ei ole lainaustapahtumia, joissa auto tai käyttäja olisi osallisena. Tästä syystä käyttäjien ja ajoneuvojen poistaminen tehdään vasta ajopäiväkirjojen arkistoinen jälkeen. Arkistointi tehdään tietokannan hallintajärjestemän kautta ja siitä vasta ajopäiväkirjojen arkistoinnin jälkeen. Arkistointi tehdään tietokannan hallintajärjestemän kautta ja siitä vastaa tietokannan pääkäyttäjä.

![image](https://github.com/user-attachments/assets/f5280755-89cb-492c-a671-15c914eafd65)

_Käyttäjä poistetaan valitsemalla jokin solu käyttäjän riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (2)._

![image](https://github.com/user-attachments/assets/beaccb86-5982-43b3-a480-770b97ebb050)
_Ajoneuvo poistetaan valitsemalla jokin solu auton riviltä (1) ja painamalla sen jälkeen `Poista`-painiketta (2)._


