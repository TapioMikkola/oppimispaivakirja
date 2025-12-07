# Oppimispäiväkirja: Hajautettu git

__Mikä osion tehtävissä oli vaikeaa ja mikä helppoa? Mikä auttoi minua oppimaan? Miten selvitin esteet, jotka vaikuttivat tehtävän suorittamiseen?__

Helppoa oli luoda tyhjä repositorio GitHubiin ja konfiguroida se paikalliseen projektiin git remote add origin -komennolla. Myös git push ja git pull tuntuivat selkeiltä, kun ymmärsin mitä ne tekevät.
Vaikeinta oli hahmottaa ero git fetch ja git pull välillä sekä se, mitä tapahtuu kun tarkastelee etähaaraa origin/master ja palaa takaisin omaan master-haaraan. Aluksi oli hämmentävää, miksi git checkout origin/master ei tee pysyvää muutosta, vaan näyttää vain etähaaran tilan.
Opin parhaiten kokeilemalla komentoja käytännössä ja seuraamalla ohjeita vaihe vaiheelta. Virheilmoitukset auttoivat ymmärtämään, mitä olin tekemässä väärin. Esteet selvitin käyttämällä git status ja git remote -v tarkistuksiin sekä hakemalla lisätietoa ohjeista ja dokumentaatiosta.

## Osiossa käyttämäni Git-komennot

| Komento | Kuvaus |
| --------| ------ |
| git remote add origin <URL> | Lisää etärepositorion nimellä origin |
| git remote -v | Näyttää etärepositorion asetukset  |
| git push -u origin master | Vie master-haara etärepositorioon ja asettaa upstream |
| git fetch | Hakee etärepositoriosta muutokset ilman yhdistämistä |
| git checkout origin/master | Siirtyy tarkastelemaan etärepositoriosta haettua haaran tilaa |
| git pull | Hakee ja yhdistää etärepositoriosta muutokset |
|git status  | Näyttää repositorion tilan |