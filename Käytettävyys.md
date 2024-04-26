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

## Reititysongelmien selvittäminen
Jos nimenselvityksessä ei ole ongelmia, lähdetään selvitämään, miksi yhteyttä ei voi muodostaa. Yleensä aloitetaan selvitämäll', kuinka pitkälle reititys toimii: onko vika omassa verkossa vai operaattorin verkossa tai kenties syvemällä internetissä. Selvitys tehdään `tracert`-komenolla: 

```
PS C:\Users\makiheikki> tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.140.230]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.231.1
  2     6 ms     1 ms     1 ms  192.168.66.1
  3     1 ms     1 ms     1 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     2 ms     1 ms     1 ms  rai1-sr21.net.dnaip.fi [62.78.100.209]
  5    26 ms    30 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6     5 ms     5 ms     5 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
```

Taulukosta nähdään, että liikenne menee omalta reitittimeltä eli oletusyhdyskäyttävältä (`192.168.231.1`) toiselle internet-osoitteelle varustetulle reitittimelle `192.168.66.1` ja sieltä operaattorin (DNA) reitittimelle. Reittimet, joiden nimessä on `ficix.fi` ovat eri operaattoreiden verkkoja yhdistäviä reitittimiä. FICIX on lyhenne sanoista **Finish Comerial Internet exchange**

Jos reitiselvitys katkeaa heti alkuunsa vika on lähimmässä reitittimessä tai koneen IP-asetuksissa. Omat asetukset tarkistetaan `ipconfig`- komenolla. Jos reitittimen IP-osoite (default gateway) on oikein, selvitetään onko se käynnissä ja verkossa. Sen voi tehdä esim. PING-komennolla. Jos kaapeli on irti tai reititin ei ole päällä sen MAC-osoite ei löydy silloni ARP-välimuistista. Asian voi tarkistaa `arp`-komennolla. Se antaa esim. seuraavan taulukon:

```
Interface: 192.168.231.117 --- 0x5
  Internet Address      Physical Address      Type
  192.168.231.1         c8-cb-b8-de-6b-00     dynamic
  192.168.231.100       9c-7b-ef-43-c9-13     dynamic
  192.168.231.102       84-a9-3e-8c-24-89     dynamic
  192.168.231.103       84-a9-3e-8c-24-c1     dynamic
  192.168.231.104       84-a9-3e-8c-24-92     dynamic
  192.168.231.106       84-a9-3e-8c-21-16     dynamic
  192.168.231.107       84-a9-3e-8c-24-40     dynamic
  192.168.231.108       84-a9-3e-8c-24-26     dynamic
  192.168.231.110       84-a9-3e-8c-24-70     dynamic
  192.168.231.113       84-a9-3e-8c-1f-9e     dynamic
```
Taulukosta nähdään, että `192.168.231.117` on ilmoittanut NAC-osoitteekseen `c8-cb-b8-de-6b-00`, joten kaapeli on kiinni ja laiteen virrat ovat päällä.

Virhe voi olla koneen reititystaulusssa. Sen sisältö selvitetään seuraavaksi `route print`-komenolla, joka antaa seuraavan vastauksen:

```
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.231.1  192.168.231.117     25
```

Reititystaulun ensimmäinen rivi kertoo, että kaikkien listaaamien verkkojen liikenne ohjataan reitittimen `192.168.231.1` kautta ja että verkkokortilla `192.168.231.117`on siihen suhteellisen nopea yhteys (Metric 25).
> :warning: Tämä ns. kustannus (Metric) vaihtelee eri käyttöjärjestelmissä. Nykyisissä Windows reititystaulussa suuremat numerot tarkoittavat parempaa nopeutta. Monissa missä järjestelmissä pieni numero merkitsee nopeampaa yhteyttä ja 255 tarkoittaa saavuttamatonta verkkoa eli katkennetua yhteyttä. Uusimissa Windows-verisossa kustannukset kuvaavat verkon nopeutta. 

Seuraavaks selvitetään, onko palomuuri virheellinen sääntö joka estää yhteyden muodostamisen.  

 