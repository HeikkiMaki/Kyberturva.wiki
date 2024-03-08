# VMVare-verkko 

Vmvare NAT-verkossa on valmiina TCP/IP-verkko ydinpalvelut. Koulun koneissa verkko on seuraavanlainen.
![Vmvare verkko drawio](https://github.com/HeikkiMaki/Kyberturva/assets/162703233/bb171b38-c730-40b7-a03d-2f8fd00bfeb4)


## DNS-palvelimet
DNS-palvemien tehtävä on kertoa, mista ip-osoitteesta palvelin löytyy. Esimerkiski jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksiin määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneelle on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMvaremDNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

Kun rakennetaan Windows-toimialue (domain) ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueissa liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkiksi `192.168.196.10` . Jotta AD:n DNA-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forward**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3` . Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `102.68.192.2` , koska siitä on forward-määritys luokan palvelimiin.