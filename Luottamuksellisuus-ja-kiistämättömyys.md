# Windows järjestelmän luottamuksellisuus

Suuremissa yritysjärjestelmissä luottamuksellisuutta ylläpidetään määritelemällä resursseihin käyttöoikeuksissa. Käyttöoikeudet annetaan käyttäjätunnuksille, joita ylläpidetään hakemistopalvelimen (directory server) avulla. Tiedostoille ja hakemistolle määritellään käyttöoikeus, joka mahdollistaa tietojen lukemisen, muokkamiseen tai poistamiseen. Windows-pohjaisissa laitteisa käyttöoikeuksia määritellään kahdella eri tasolla

1. Jakotason oikeudet (share level security) mahdollistavat tiedon (kansion) jakamisen verkon käyttäjille. Oikeus tasot ovat suurpiirteissä lukuoikeudet tai kaikki oikeudet. Annetaan yleensä kaikille käyttäjille (every one) tai kirjatuneille käyttäjille (authenticated users).
2. Tiedosto-oikeudet (file level security) ovat käytetävissä NFTS-alustetuille levylle. Niiden avulla jakotason oikeudet kavenettaan tarkoituksen mukaisiksi.

Suurissa organisaatioissa ei ole tarkoituksen mukaisesti määritellä käyttöoikeuksia yksitäisille käyttäjille. Käyttöoikeudet määritellään saman tapaista käyttäjistä koostuville ryhmille **AGLP**-malli (Account to Global groups to Local groups then Permission) mukaisesti. Kun hakemistopalvelu luodaan uusi käyttäjä hänet liitetään jäseneksi AD-palvelimessa määritetyihin valmiisiin käyttäjäryhmien työtehtävien perusteilla. AD:n tyhmät listataan konekohtaisiin paikallisiin ryhmiin, joille annetaan sitten tarvittavat käyttäjäoikeudet, kuten 

* execute (X) ohjelman suoritusoikeus
* read (R) tiedoston lukuoikeus
* write (W) tallenusoikeudet 
* modify (M) muokkausoikeus
* delete (D) tiedostojen poisto-oikeus

Lisäksi voidaan määritellä vielä tarkempia oikeuksia, kuten tiedostolistaus-oikeus, attributtien ja laajennetujen attributtien katseluoikeus. 

Oikeus voidaan myöntää tai kieltää. Oikeuksien kieltäminen menee aina myöntämisen edelle. Esim, jos Domain Admins - ryhmälle on kaikki oikeudet johonkin kansioon ja samalla Domain Users - ryhmällä on kieletty lukuoikeus se poistaa myös Domain Admins - ryhmän jäseneltä, koska he kuuluvat aina myös Domain Users - ryhmään. Kieltämisen sijaan ei anneta Domain Users - ryhmälle mitään oikeuksia suojattavaan kansioon. Silloin tavalliset käyttäjät eivät pääse kansioon, mutta pääkäyttäjät pääsevät.