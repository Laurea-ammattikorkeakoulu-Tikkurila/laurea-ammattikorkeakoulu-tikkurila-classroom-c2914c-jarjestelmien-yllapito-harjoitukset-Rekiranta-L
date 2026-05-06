# Järjestelmän ylläpito — tehtävät (49 kpl)

> **Huom:** Tekoälyapurit (Copilot, Claude, ChatGPT, Codeium ym.) eivät ole tässä harjoituksessa sallittuja.

> Tehtävissä on sekä toimintatehtäviä 🔧 (validaattori tarkistaa sivuvaikutuksen) että teoriatehtäviä 📝 (vastaus kirjoitetaan tiedostoon).

### 4.1 Käyttäjänhallinta (1–12)

1. Selvitä kuka olet kirjautunut sisään (käyttäjänimi)
2. Tulosta nykyisen käyttäjän käyttäjä- ja ryhmätiedot
3. Luo uusi käyttäjä nimeltä opettaja kotihakemistoineen
4. Luo toinen käyttäjä nimeltä opiskelija kotihakemistoineen
5. Luo ryhmä nimeltä opettajat
6. Luo ryhmä nimeltä opiskelijat
7. Lisää käyttäjä opettaja ryhmään opettajat
8. Lisää käyttäjä opiskelija ryhmään opiskelijat
9. Luo hakemisto /tmp/opettajien_tiedostot ja aseta ryhmäomistajaksi opettajat
10. Luo hakemisto /tmp/opiskelijoiden_tiedostot ja aseta ryhmäomistajaksi opiskelijat
11. Aseta hakemiston /tmp/opettajien_tiedostot oikeudet arvoon 770
12. Lukitse käyttäjän opiskelija tili

### 4.2 Prosessien hallinta (13–18)

13. Listaa kaikki käynnissä olevat prosessit
14. Etsi prosessilistasta python-prosessit
15. Laske käynnissä olevien prosessien määrä
16. Selvitä mikä prosessi käyttää eniten muistia
17. Näytä prosessit puumuodossa (`ps --forest`)
18. Laske kuinka monta bash-prosessia on käynnissä

### 4.3 Palvelut (19–23)

19. Listaa kaikki ladatut palvelut
20. Tarkista cron-palvelun tila
21. Käynnistä cron-palvelu uudelleen
22. Luo tiedosto `/tmp/testi_skripti.sh` joka tulostaa "Testi startattu"
23. Anna suoritusoikeudet tiedostolle `/tmp/testi_skripti.sh`

### 4.4 Resurssien hallinta (24–28)

24. Näytä levytilan käyttö ihmisluettavassa muodossa
25. Näytä muistin käyttö ihmisluettavassa muodossa
26. Selvitä kuinka kauan kone on ollut käynnissä
27. Näytä `/tmp`-hakemiston koko yhteenvetona
28. Selvitä koneesi IP-osoite

### Lokit ja tiedostot (29–31)

29. Näytä järjestelmän lokista viimeiset 20 riviä
30. Listaa `/etc`-hakemiston tiedostot koon mukaan suurimmasta pienimpään
31. Listaa järjestelmän kaikki ryhmät ja laske niiden määrä

### 4.5 Sudo ja pääkäyttäjän rooli (32–35)

32. Listaa omat sudo-oikeutesi (`sudo -l`)
33. Aja `id`-komento rootin oikeuksilla
34. Lue `/etc/shadow`-tiedoston ensimmäinen rivi sudolla
35. 📝 Mikä komento on turvallinen tapa muokata `/etc/sudoers`-tiedostoa? Kirjoita vastaus `output/sudo_vastaus.txt`

### 4.6 Ajastetut tehtävät (at) (36–37)

36. Ajasta komento `date > /tmp/at_test.txt` ajettavaksi 5 minuutin päästä
37. Listaa odottavat at-työt (`atq`)

### 4.7 Prosessien prioriteetti (38–39)

38. Aja `date`-komento matalammalla prioriteetilla (`nice -n 10`)
39. Muuta oman shellin prioriteetti arvoon 5 (`renice`)

### 4.8 Syvempi lokianalyysi (40–42)

40. Näytä ssh-palvelun loki tästä päivästä (`journalctl -u ssh --since`)
41. Näytä vain virhetasoiset (err) lokimerkinnät (`journalctl -p err`)
42. Näytä tämän bootin kernel-viestit (`journalctl -b -k`)

### 4.9 Linuxin käynnistysprosessi (43–46)

43. Näytä `systemd-analyze`-yhteenveto
44. Näytä 5 eniten aikaa vienyttä palvelua (`systemd-analyze blame | head`)
45. Näytä kernel-viestit dmesg-komennolla (viimeiset 20 riviä)
46. 📝 Kirjoita Linuxin käynnistyksen neljä päävaihetta oikeassa järjestyksessä (yksi per rivi) tiedostoon `output/boot_vaiheet.txt` — vaiheet: BIOS, kernel, init, systemd

### 4.10 Verkkoresurssit (47–49)

47. Näytä koneen verkkorajapinnat ja IP-osoitteet (`ip addr`)
48. Lähetä 2 ping-pakettia loopback-osoitteeseen (`ping -c 2 127.0.0.1`)
49. Näytä avoinna olevat TCP- ja UDP-portit (`ss -tuln`)
