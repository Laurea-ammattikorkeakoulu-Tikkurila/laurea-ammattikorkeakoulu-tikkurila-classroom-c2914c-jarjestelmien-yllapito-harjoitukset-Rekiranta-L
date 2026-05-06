# Ohjeet harjoitukseen

Tervetuloa! Tämä harjoitus opettaa Linux-järjestelmän ylläpitoa komentorivillä.

## Sovelluksen ajaminen

Kun avaat tämän harjoituksen GitHub Codespacessa, ohjelma **käynnistyy automaattisesti** terminaalissa.

> **Ensimmäisellä kerralla** VSCode kysyy luvan automaattisen tehtävän ajoon viestillä:
> *"This workspace has tasks (Käynnistä harjoitus) defined... Do you want to allow automatic tasks to run in all trusted workspaces?"*
> Valitse **Allow** — tämän jälkeen ohjelma käynnistyy ilman erillistä kysymystä kaikissa harjoituksissa.

Jos käynnistys ei jostain syystä onnistu, voit ajaa sen käsin:

```bash
python3 harjoitus.pyc
```

## Tehtävätyypit

### 📋 Tuloste-tehtävät
Kirjoita komento joka tuottaa halutun tuloksen. Ohjelma vertaa komentosi tulostetta oikeaan vastaukseen.

### 🔧 Toimintatehtävät
Suorita komento joka muuttaa järjestelmää (esim. luo käyttäjä, vaihda oikeudet). Ohjelma tarkistaa automaattisesti onko muutos tehty oikein.

## Navigointi
- `skip`  — siirry seuraavaan tehtävään
- `lista` — näytä tehtävien tila
- `apua`  — näytä aloitusohjeistus uudelleen
- `exit`  — tallenna tila ja poistu

## Sallitut komennot

Käyttäjähallinta:
- `whoami`, `who`, `id`, `last`, `w` — käyttäjätiedot
- `useradd`, `usermod`, `userdel`, `passwd` — käyttäjien hallinta
- `groupadd`, `groupmod`, `groups`, `getent` — ryhmien hallinta
- `chmod`, `chown` — oikeudet

Prosessit ja resurssit:
- `ps`, `top`, `free`, `kill` — prosessit ja muisti
- `nice`, `renice` — prosessien prioriteetti
- `df`, `du`, `uptime`, `hostname`, `date` — resurssitietoja
- `ls`, `find`, `mkdir`, `touch` — tiedostot

Palvelut ja lokit:
- `systemctl`, `service` — palvelujen hallinta
- `journalctl`, `dmesg` — lokit
- `systemd-analyze` — käynnistysanalyysi
- `crontab`, `at`, `atq`, `atrm` — ajastetut tehtävät

Verkko:
- `ip`, `ping`, `ss` — verkkorajapinnat, yhteydet ja portit

Pääkäyttäjä:
- `sudo`, `visudo` — root-oikeudet ja sudoers-muokkaus

Yleiset:
- `cat`, `grep`, `head`, `tail`, `wc`, `sort`, `uniq`, `echo`, `tee`

Putkitus (`|`) on sallittu. Käytä `sudo`-etuliitettä tarvittaessa (esim. `sudo useradd`).

## Teoriatehtävät 📝

Osa tehtävistä pyytää kirjoittamaan vastauksen tiedostoon `output/`-kansioon.
Esimerkki: `echo visudo > output/sudo_vastaus.txt`. Ohjelma tarkistaa sisällön
automaattisesti. Voit käyttää `echo`, `printf` tai `tee` -komentoja.

## Tärkeää — tekoälyapurit
Tekoälyapurit (GitHub Copilot, Claude, ChatGPT, Codeium ym.) **eivät ole sallittuja** tässä harjoituksessa.

## Tulosten lähettäminen
Kun olet saanut kaikki tehtävät tehtyä, ohjelma näyttää sinulle palautusohjeet automaattisesti.

## Tukea saatavilla
Jos tarvitset apua tehtävissä kysy opettajalta.

*** Onnea harjoituksiin! ***
