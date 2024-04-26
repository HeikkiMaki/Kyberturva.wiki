# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testata käyttäjärjestelmän peruskomentojen avulla. Suuria osia toiminnoista pitää suorittaa järjestelmävalvojan oikeuksin.

## Verkkoasetukset
* Käytössä olveat verkkoasetukset saadaan koneelle `ipconfig /all`.
* DHCP-palvelimelta saadut verkkoasetukset nollataan komenolla `ipconfig /release`-
* Uudet asetukset pyydetään komenolla `ipconfig /renew`.

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin (switch). Windows- ja DOS-komennot käyttävät valitsimia. Osa verkkokomennosita perityy UNIX-käyttöjärjelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrin edessä. Eim `arå -a`. Komennot voivat myös olla useammassa osasta koostuvia esim. `route print`.

## Yhteyden muodostaminen
Yhteyden muodosaminen edellyttää nimenselvityksen ja reitityksen oikeaan toimiaan. Testaamiseen käytetään **PING**-komentoa (Packet internet groper)

Esim. komento `ping www.raseko.fi` selvittää vastaako rasekon web-palvelin. 

```
PS C:\Users\makiheikki> ping ict-opinnot.starasoft.intra

Pinging stara-sps19.starasoft.intra [10.66.0.21] with 32 bytes of data:
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127

Ping statistics for 10.66.0.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
DNS-palvelu toimii, koska ping kertoo palvelimen IP-osoitteen `10.66.0.21`. Myös yhteys on kunnossa, kosa kaikki neljä meiltä lähetettyä testattua tulivat takaisin lähettäjälle.

> :warning: PING-komento käyttää **ICMP**-protokollaa (Internet Control Message Protocol), jossa ei ole porttinumeroita. Tästä syystä NAT-palvelua käyttäessä vastauksia ei välttämättä saada,koska NAT-palvelin ohjaa vastauksen väärälle koneelle.  

# DNS-vikojen selvittäminen

Komennolla `nslookup` saa yhteyden omissa asetukssia määritelty nimipalvelimeen. Seuraavassa esimerkissä kysytään Rasekon web-palvelimen tietoja.
 
```
PS C:\Users\makiheikki> nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> www.raseko.fi
Server:  DC1.starasoft.intra
Address:  10.66.0.2

Non-authoritative answer:
Name:    fi-rantala.seravo.com
Addresses:  2a01:4f9:4b:2349::2
          2a01:4f9:3a:14d9::2
          135.181.132.118
          135.181.140.230
Aliases:  www.raseko.fi
```
Vastaus saatiin oman nimipalvelun välimuistista (non-authoritative answer). Vastauksesta selviää, että palvelimen todellnen nimi on `fi-rantala.saravo.com` ja että sillä on 2 IPv6 osoitetta.

