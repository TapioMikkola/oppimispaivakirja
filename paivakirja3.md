# Oppimispäiväkirja: Git projektissa

__Mitä hyötyä voisi olla versionhallinnasta, jos kehität projektia yksin?__

Versionhallinta auttaa hallitsemaan projektin eri versioita ja varmistaa, että voin palata aiempaan toimivaan tilaan, jos jokin menee rikki. Se toimii myös varmuuskopiona, kun koodi on GitHubissa. Lisäksi commit-historia auttaa dokumentoimaan, mitä muutoksia on tehty ja miksi.

__Mitä hyötyä voisi olla versionhallinnasta, jos projektissa on useita kehittäjiä?__

Se mahdollistaa useiden kehittäjien työskentelyn samassa projektissa ilman, että tiedostot menevät sekaisin. Haarat (branches) mahdollistavat ominaisuuksien kehittämisen erillään ja yhdistämispyynnöt (pull requestit) varmistavat, että muutokset katselmoidaan ennen kuin ne menevät päähaaraan.

__Miten järjestäisit projektitiimin versionhallinnan 3-4 hengen ohjelmistoprojektikurssilla? Laadi tiimiläisille lyhyt ohje, miten projektissa toimitaan.__

-main tai master sisältää aina tuotantokelpoisen koodin
-develop sisältää testatun kokonaisuuden
-jokainen tiimiläinen tekee oman haaran ja puskee sen Githubiin
-kaikki muutokset yhdistetään develop-haaraan pull requestin kautta
-selkeät ja kuvaavat commit-viestit

__Kommenttini opintojaksosta, esim. sisällöstä, materiaalista, työmäärästä, hyödyllisyydestä, työmäärästä. Mitä toivoisit olevan enemmän, mitä vähemmän?__

Kurssin sisältöä tulen varmasti soveltamaan jatkossa eri projekteissa. Materiaali oli selkeä, mutta alussa haarojen hallinta ja PR-prosessit tuntuivat monimutkaisilta.