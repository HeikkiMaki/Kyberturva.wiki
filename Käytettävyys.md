# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testata käyttäjärjestelmän peruskomentojen avulla. Suuria osia toiminnoista pitää suorittaa järjestelmävalvojan oikeuksin.

## Verkkoasetukset
* Käytössä olveat verkkoasetukset saadaan koneelle `ipconfig /all`.
* DHCP-palvelimelta saadut verkkoasetukset nollataan komenolla `ipconfig /release`-
* Uudet asetukset pyydetään komenolla `ipconfig /renew`.

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin (switch). Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennosita perityy UNIX-käyttöjärjelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrin edessä. Eim `arå -a`. Komennot voivat myös olla useammassa osasta koostuvia esim. `route print`