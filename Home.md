# VMWare-verkko 

Vmvare NAT-verkossa on valmiina TCP/IP-verkko ydinpalvelut. Koulun koneissa verkko on seuraavanlainen.

VMWare Nat-network contains TCP/IP core services. Clasroom computer has a following structure: 

![VMWare verkko2 drawio](https://github.com/HeikkiMaki/Kyberturva/assets/162703233/cde66bc6-f8d7-4b18-910e-b3b0aad44aec)


## DNS-palvelimet
DNS-palvemien tehtävä on kertoa, mista ip-osoitteesta palvelin löytyy. Esimerkiski jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksiin määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite www.raseko.fi-koneelle on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMvaremDNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

## DNS Server
The main purpose of the DNS Server is to tell what's computers IP-address when an user knows its name. Eg if user enters **www.raseko.fi** to his browser address bar, his computer contacts a DNS-Server. The address of DNS server be found in computers  network settings. If user own organizational DNS-Server can't give the answer, the question will be forwarded to a next level DNS-Server. In our case the first DNS will be VMWares internal DNS-Server, If it can't resolve the IP, it will forward question to class room DNS-server. If thosre server can't find address it will be forwarded to Raseko's Internet Providers DNS-Server.   
  

Kun rakennetaan Windows-toimialue (domain) ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueissa liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkiksi `192.168.196.10` . Jotta AD:n DNA-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forward**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3` . Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `192.168.196.2` , koska siitä on forward-määritys luokan palvelimiin.

When u crate a Windows Domain, you'll install Directory servers first. Installation consist a Domain Controller and a Domain Name Server where Domain information like computer and user a accounts can be found. After installation you must add class room DNS Server `10.66.0.2` and `10.66.0.3` as forwared to the configuration of AD intergrated DNS Server. You can use VMWare DNS server as a forwarder if you don't know real forwarder addresses.  

## DHCP-palvelin
VMWaren Nat-verkossa on DHCP-palvelin (Dynamic Host Configuration Protocol). Sen tehtävänä on antaa koneille niiden tarvitsemat IP-asetukset.

The Purpose of DHCP Server is to provide IP-server IP settings to computers in the local area network (LAN) 

* IP-osoite (IP Address)
* Verkkopeite (Net mask)
* Reitittimen (default gateway) IP-osoite (Next hop routers IP address)
* DNS-palvelimen IP-osoite (IP address of organisation's DNS Server)

Valitettavasti VMWaren DHCP ei osaa antaa AD-palvelimeen intergroidun DNS-palvelimen IP-osoitetta. Siksi toimialueeseen liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia, Esimerkin **CyberWs1**-koneen asetuksiksi määritellään:

:warning: VMWare doesn't give AD intgrated DNS address ,but its own DNS address. When using VMWare disable VMWare's DHCP and build your own DHCP. In our case we will install it to 2nd AD computer. In testing enciroments you can use manual IP settings in all vcomputers as follows    

* IP-osoite: 192.168.196.30 (jokin käyttämätön osoite jonka viimeinen numero on alle 128) 
* Verkkobittien määrä: 24 (Number of network bits)
* Reitittimen osoite: `192.168.196.2` (VMWaren Gateway)
* Ensisijainen DNS-palvelin: `192.168.196.10` (AD-koneen IP-osoite) 

## Reititin
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää virtuaalinen verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reittimet lopulta internetiin.

Router operates between networks. VMWare Gateway `192.168.196.2` connect the virtual network to class rooms physical network. Router in class rooms network. Router in class rooms network connects to operation network and other routers ultimately to the internet.      

## NAT-prosessi
Reittimeen on intergroitu NAT-palvelu (Network Address Translation), joka muuttaa VMWare-verkon käyttämät IP-osoittee oikeian koneen käyttämäksi IP-osoitteeksi.

Nat (Network Address Translation) process converts private IP address used in VMWare internal network to address user in the physical network. To be precise VMWares NAT in VMWare is NAPT process which translates virtual machines IP  address to real computer (ie. VMWare Host) IP address and varying the port number so that many VMWare quests can use the same IP when connecting to the internet.