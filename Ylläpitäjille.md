# Tietokantapalvelin
Tietokanta asennetaan samaan koneeseen hallintaohjelman kanssa tai tarvittaessa erilliselle tietokantapalvelimelle. Sovellus on toteutettu **PostgreSQL 16** -version avulla. Palvelimen asennuspaketti saadaan osoitteesta: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Jos palvelin asennetaan Linux-alustalle, tarvitaan jakelukohtainen asennus. Esim. Debian 12-ohje löytyy osoitteesta: https://docs.vultr.com/how-to-install-postgresql-on-debian-12

## Käyttäjätunnukset
Sovelluksen käyttämistä varten palvelimelle luodaan käyttäjätunnus `autolainaus`. Sen asetukset ovat seuraavat:

```sql
-- Role: autolainaus
-- DROP ROLE IF EXISTS autolainaus;

CREATE ROLE autolainaus WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION
  NOBYPASSRLS
  ENCRYPTED PASSWORD 'SCRAM-SHA-256$4096:ozGVG4bW+5PgISm7bJOgww==$xIFEicGurJRI8QDyeEeTnYm4XVPGwK0CYN0moZXa2eg=:N0gA4Owl8uL9qgm4JRpMmorQLaenPUqtO+i6oxaengU=';

COMMENT ON ROLE autolainaus IS 'Autolainaus-sovellusten käyttäjätunnus autolainaus-tietokantaan';
```
> 🎗️ Esimerkissä näkyy salakirjoitettu salasana. Tunnuksella määritellään jokin salasana, joka annetaan myöhemmin hallintaohjelman asetukset valikosta itse sovellukselle, joka tallentaa sen `settings.json`-tiedostoon salattuna. Salausavain on kovakoodattuna sovelluksessa.

## Tietokannan luominen

```sql
-- Database: autolainaus

-- DROP DATABASE IF EXISTS autolainaus;

CREATE DATABASE autolainaus
    WITH
    OWNER = postgres
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;

COMMENT ON DATABASE autolainaus
    IS 'Rasekon auto-osaston ajopäiväkirjasovellus';
```
## Taulujen luominen
Taulujen luominen pitää tehdä käsitelmallin mukaissa järjestyksessä. Seuravat skriptit noudattavat tätä järjestystä.

### Ryhma-taulu

```sql
-- Table: public.ryhma

-- DROP TABLE IF EXISTS public.ryhma;

CREATE TABLE IF NOT EXISTS public.ryhma
(
    ryhma character varying(50) COLLATE pg_catalog."default" NOT NULL,
    vastuuhenkilo character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT ryhma_pk PRIMARY KEY (ryhma)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.ryhma
    OWNER to postgres;

REVOKE ALL ON TABLE public.ryhma FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.ryhma TO autolainaus;

GRANT ALL ON TABLE public.ryhma TO postgres;

COMMENT ON TABLE public.ryhma
    IS 'Opiskelijan luokka';

COMMENT ON COLUMN public.ryhma.ryhma
    IS 'Ryhmän nimi, esim. auto22B henkilökunta';

COMMENT ON COLUMN public.ryhma.vastuuhenkilo
    IS 'Vastuopettaja';
```

### Lainaaja-taulu

```sql
-- Table: public.lainaaja

-- DROP TABLE IF EXISTS public.lainaaja;

CREATE TABLE IF NOT EXISTS public.lainaaja
(
    hetu character(11) COLLATE pg_catalog."default" NOT NULL,
    sahkoposti character varying(30) COLLATE pg_catalog."default" NOT NULL,
    etunimi character varying(50) COLLATE pg_catalog."default" NOT NULL,
    sukunimi character varying(50) COLLATE pg_catalog."default" NOT NULL,
    ryhma character varying(50) COLLATE pg_catalog."default" NOT NULL,
    ajokorttiluokka character varying(6) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT lainaaja_pk PRIMARY KEY (hetu),
    CONSTRAINT ryhma_lainaaja_fk FOREIGN KEY (ryhma)
        REFERENCES public.ryhma (ryhma) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.lainaaja
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaaja FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.lainaaja TO autolainaus;

GRANT ALL ON TABLE public.lainaaja TO postgres;

COMMENT ON TABLE public.lainaaja
    IS 'lainaajan (opiskelija tai ope)
perustiedot';

COMMENT ON COLUMN public.lainaaja.hetu
    IS 'Kansallinen henkilötunnus';

COMMENT ON COLUMN public.lainaaja.sahkoposti
    IS 'Raseko sähköposti';

COMMENT ON COLUMN public.lainaaja.ryhma
    IS 'Ryhmän nimi, esim. auto22B henkilökunta';

COMMENT ON COLUMN public.lainaaja.ajokorttiluokka
    IS 'Esim. AB tai ABCE';
```

### Ajoneuvotyyppi-taulu

```sql
-- Table: public.ajoneuvotyyppi

-- DROP TABLE IF EXISTS public.ajoneuvotyyppi;

CREATE TABLE IF NOT EXISTS public.ajoneuvotyyppi
(
    tyyppi character varying COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT ajoneuvotyyppi_pkey PRIMARY KEY (tyyppi)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.ajoneuvotyyppi
    OWNER to postgres;

REVOKE ALL ON TABLE public.ajoneuvotyyppi FROM autolainaus;

GRANT SELECT ON TABLE public.ajoneuvotyyppi TO autolainaus;

GRANT ALL ON TABLE public.ajoneuvotyyppi TO postgres;
```

### Auto-taulo

```sql
-- Table: public.auto

-- DROP TABLE IF EXISTS public.auto;

CREATE TABLE IF NOT EXISTS public.auto
(
    rekisterinumero character varying(7) COLLATE pg_catalog."default" NOT NULL,
    merkki character varying(30) COLLATE pg_catalog."default" NOT NULL,
    malli character varying(20) COLLATE pg_catalog."default" NOT NULL,
    vuosimalli character varying(4) COLLATE pg_catalog."default" NOT NULL,
    henkilomaara integer,
    tyyppi character varying COLLATE pg_catalog."default",
    vastuuhenkilo character varying(30) COLLATE pg_catalog."default",
    kuva bytea,
    CONSTRAINT auto_pk PRIMARY KEY (rekisterinumero)
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.auto
    OWNER to postgres;

REVOKE ALL ON TABLE public.auto FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.auto TO autolainaus;

GRANT ALL ON TABLE public.auto TO postgres;

COMMENT ON TABLE public.auto
    IS 'Ajaneuvon perostiedot';
```

### Lainaus-taulu

```sql
-- Table: public.lainaus

-- DROP TABLE IF EXISTS public.lainaus;

CREATE TABLE IF NOT EXISTS public.lainaus
(
    palautus timestamp without time zone,
    hetu character(11) COLLATE pg_catalog."default" NOT NULL,
    rekisterinumero character varying(7) COLLATE pg_catalog."default" NOT NULL,
    lainausnumero integer NOT NULL DEFAULT nextval('lainaus_lainausnumero_seq'::regclass),
    lainausaika timestamp with time zone DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT lainaus_pk PRIMARY KEY (lainausnumero),
    CONSTRAINT auto_lainaus_fk FOREIGN KEY (rekisterinumero)
        REFERENCES public.auto (rekisterinumero) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT lainaaja_lainaus_fk FOREIGN KEY (hetu)
        REFERENCES public.lainaaja (hetu) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)

TABLESPACE pg_default;

ALTER TABLE IF EXISTS public.lainaus
    OWNER to postgres;

REVOKE ALL ON TABLE public.lainaus FROM autolainaus;

GRANT INSERT, DELETE, UPDATE, SELECT ON TABLE public.lainaus TO autolainaus;

GRANT ALL ON TABLE public.lainaus TO postgres;

COMMENT ON TABLE public.lainaus
    IS 'Lainaustapahtuman tiedot';

COMMENT ON COLUMN public.lainaus.palautus
    IS 'Palautuksen päivä ja kelloaika';

COMMENT ON COLUMN public.lainaus.hetu
    IS 'Kansallinen henkilötunnus';
```

## Näkymät
Raportit ja osa käyttöliittymän listoista perustuu näkymiin. sovellus  tarvitsee seuraavat näkymät:

### Ajossa-näkymä

```sql
-- View: public.ajossa

-- DROP VIEW public.ajossa;

CREATE OR REPLACE VIEW public.ajossa
 AS
 SELECT lainaus.rekisterinumero,
    lainaaja.ryhma,
    (lainaaja.etunimi::text || ' '::text) || lainaaja.sukunimi::text AS kuljettaja
   FROM lainaaja
     JOIN lainaus ON lainaaja.hetu = lainaus.hetu
  WHERE lainaus.palautus IS NULL;

ALTER TABLE public.ajossa
    OWNER TO postgres;

GRANT SELECT ON TABLE public.ajossa TO autolainaus;
GRANT ALL ON TABLE public.ajossa TO postgres;
```

### Vapaana-näkymä

```sql
-- View: public.vapaana

-- DROP VIEW public.vapaana;

CREATE OR REPLACE VIEW public.vapaana
 AS
 SELECT rekisterinumero,
    merkki,
    malli,
    henkilomaara
   FROM auto
  WHERE NOT (rekisterinumero::text IN ( SELECT ajossa.rekisterinumero
           FROM ajossa))
  ORDER BY rekisterinumero;

ALTER TABLE public.vapaana
    OWNER TO postgres;

GRANT SELECT ON TABLE public.vapaana TO autolainaus;
GRANT ALL ON TABLE public.vapaana TO postgres;
```

### Ajopäiväkirja

```sql
-- View: public.ajopaivakirja

-- DROP VIEW public.ajopaivakirja;

CREATE OR REPLACE VIEW public.ajopaivakirja
 AS
 SELECT lainaus.rekisterinumero,
    auto.merkki,
    lainaus.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    lainaaja.ryhma AS "ryhmä",
    lainaus.lainausaika AS otto,
    lainaus.palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY lainaus.lainausaika DESC;

ALTER TABLE public.ajopaivakirja
    OWNER TO postgres;
COMMENT ON VIEW public.ajopaivakirja
    IS 'ajopäiväkirja kaikista autosta';

GRANT SELECT ON TABLE public.ajopaivakirja TO autolainaus;
GRANT ALL ON TABLE public.ajopaivakirja TO postgres;
```
### Ajopäiväkirja autoittain

```sql
-- View: public.autoittain

-- DROP VIEW public.autoittain;

CREATE OR REPLACE VIEW public.autoittain
 AS
 SELECT auto.rekisterinumero,
    auto.merkki,
    auto.malli,
    lainaaja.hetu,
    lainaaja.sukunimi,
    lainaaja.etunimi,
    lainaus.lainausaika AS otto,
    lainaus.palautus
   FROM auto
     JOIN lainaus ON auto.rekisterinumero::text = lainaus.rekisterinumero::text
     JOIN lainaaja ON lainaus.hetu = lainaaja.hetu
  ORDER BY auto.rekisterinumero, lainaus.lainausaika DESC;

ALTER TABLE public.autoittain
    OWNER TO postgres;
COMMENT ON VIEW public.autoittain
    IS 'Ajopäiväkirja autokohtaisesti käänteisessä aikajärjestyksessä eli uusimmat lainaukset ensin.';

GRANT SELECT ON TABLE public.autoittain TO autolainaus;
GRANT ALL ON TABLE public.autoittain TO postgres;
```
# Testiaineistot

Tietokantapalvelimen toiminta voidaan testata syöttämällä Rasekon autot:

* XUX-682 Volkswagen Caravelle pakettiauto 8 hlö
* FNK-129 Ford Transit Courier pakettiauto 2 hlö
* FPB-343 Mini Cooper henkilöauto 4 hlö, automaatti
* OXZ-915 Volkswagen Golf henkilöauto 5 hlö, automaatti

# Toimenpiteet käyttöliittymän asennuksen jälkeen.
Kun sovellus on asennettu joko asennusohjelman avulla tai pakatusta tiedostosta, käyttäjälle on annettava muokkausoikeudet asetustiedostoon `settings.json` ja auton kuvaan `currentCar.png`. Jos asennus tehdään `Program Files`-hakemistoon käyttöoikeusmuutos tarvitaan. Jos asennus tehdään käyttäjän profiiliin kuuluvaan hakemistoon oikeuspäivitystä ei tarvita. Windows-käyttöjärjestelmässä tiedosto-oikeuksiin päästää hiiren 2-painikkeella: `Properties - Security - Edit` tai suomenkielisessä käyttöjärjestelmässä `Ominaisuudet - Suojaus - Muokkaa`. Jos kone on liitetty toimialueeseen (domain) annetaan toimialueen käyttäjille `Domain Users`-ryhmän avulla. Jos kone ei ole toimialueessa, oikeudet annetaan koneen käyttäjät ryhmälle `KONENIMI\Users`, jossa `KONENIMI` korvataan koneelle annetulla nimellä.
![]( https://github.com/TiViOpetus/Autolainaus_hallinta/blob/main/docs/pictures/userRights.png)

_Esimerkissä toimialueen käyttäjille on annettu `modify`-oikeudet `settings.json`-tiedostoon._

# Tietojen siiro ja talteenotto
Ajopäiväkirjat ovat näkymiä, joita ei voi suoraan viedä tiedostoihin. PostgreQsl:n `copy`-komento edellyttää, että tiedot ovat taulussa, ei näkymässä. Jotta ajopäiväkirjat saadaan tallennettua erilliseen tidostoon, näkymän tiedot tallennetaan siirto-tauluun, jonka rakenne on seuraava:

```sql
-- Table: public.siirto

-- DROP TABLE IF EXISTS public.siirto;

CREATE TABLE IF NOT EXISTS public.siirto
(
    rekisterinumero character varying(7),
    merkki character varying(30),
    malli character varying(30),
    tarkoitus character varying(30),
    hetu character varying(11),
    etunimi character varying(50),
    sukunimi character varying(50),
    otto timestamp without time zone,
    palautus timestamp without time zone
);

ALTER TABLE IF EXISTS public.siirto
    OWNER to postgres;
```
Näkymän tiedot saadaan kopioitua tähän tauluun seuraavan SQL-skriptin avulla:

```sql
INSERT INTO public.siirto (SELECT * FROM public.ajopaivakirja)
```
Taulun tiedot saadaan vietyä csv-tiedostoon PGAdmin ohjelman Tools - Export-toiminnon avulla.