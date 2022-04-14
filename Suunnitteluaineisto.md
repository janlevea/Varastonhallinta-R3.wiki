<img src="https://github.com/janlevea-git/Varastonhallinta-R3/blob/main/Documents/raseko_vaaka.png" 
alt="Raseko-logo" width="430px">

<img src="https://github.com/janlevea-git/Varastonhallinta-R3/blob/main/Documents/warehouses.jpg" 
alt="Varasto" width="450px" height="150px">

Ryhmä 3 - Jäsenet:<br/>
Jani, Janne, Juha, Petri P, Verneri, Wisam

# Suunnitelma

Mitä käyttäjät tarvitsevat?
* Lainausjärjestelmän työvälineille
<br/>

Millaisia toiminnallisuuksia ratkaisussa pitäisi olla?
* Työkalun ja lainaajan tunnistaminen lainauspisteellä 
  * esim. viivakoodi työkalussa & RFID-kortti opiskelijalla 
* Työkalun ja lainaajan yhdistäminen 
* Tietokanta lainauksista 
* Rajoitettu laina-aika 
  * Ilmoitukset laina-ajan päättymisestä ensin opiskelijalle, myöhemmin opettajalle
<br/>

Mikä on asiakkaan todellinen tuska? (Mikä ongelma pitää ratkaista)
* Työkaluja häviää koska niitä ei ole pystytty seuraamaan
<br/>

### Millainen on yleinen palvelupolku? (Journey Map)  

![JourneyMap](https://github.com/janlevea-git/Varastonhallinta-R3/blob/main/Documents/journey_map.png)
<br/>

Kuka/mikä käyttää palvelua/tuotetta? (Customer, End User)
* Pääosin opiskelijat (lainaajat, varastonhoitajat) 
<br/>

Mitä ovat tärkeimmät sidosryhmät ja käyttäjäroolit?  
![Sidosryhmät](https://github.com/janlevea-git/Varastonhallinta-R3/blob/main/Documents/sidosryhm%C3%A4_v1.png)
* Kehittäjät, asiakas, lainaaja, varastonhoitaja, vastuu-opettaja, Rasekon hallinto
<br/>

Mitä ominaisuuksia tai toiminnallisuuksia olisi hyvä olla? (Features)
* Helppo lainattavan työkalun ja opiskelijan tunnistaminen sekä yhdistäminen 
* Ilmoitukset laina-ajan päättymisestä 
* Lainaajalle kuitti lainauksesta 
* Vastuu-opettajalle ilmoitus jos ei palautettu määräajassa 
* Työkalun löytäminen usealla eri nimellä (synonyymit) 
<br/>

Muut vaatimukset? (Toiminnallisuudet tottakai, mutta miten esim. skaalautuvuus, tehokkuus, tietoturva, (Functional requirements, Non-Functional Requirements)
* Noin 150 työvälinettä 
* Helppo uusien työkalujen/opiskelijoiden lisääminen järjestelmään
<br/>

Kenelle palvelu/tuote tehdään? Ketä ovat sen käyttäjät?  
* Varastonhoitaja-opiskelijat vastaavat ohjelman käytöstä
<br/>

Mitä ongelmia palvelu ratkaisee? Mihin käyttäjien tarpeisiin se vastaa? Mitä sen pitää tehdä käyttäjiensä puolesta?  
* Ohjelmalla ratkaistaan työkalujen hävikki. Ohjelma merkitsee lainaajan tiedot, lainattavan tuotteen sekä lainausajankohdan. 
<br/>

Miten ohjelmisto toteutetaan?  
* Ohjelmisto kehitetään ryhmätyönä 
<br/>

Mitä osaamista tarvitaan?  
* Järjestelmän luomiseen: Ohjelmointi, tietokannat, active directory, powershell.
* Riittävä perehdytys lainattavaan työkaluun. 
<br/>

Millaisia rajoitteita on?  
* Kaikkiin työkaluihin ei saada viivakoodia. 
<br/>

Mitä riskejä on?  
* Varastonhoitaja merkitsee väärän tuotteen lainattavaksi 
* Aikataulutus, proto kevään aikana käyttökelpoiseksi
<br/>

Miten projektissa viestitään, mitä dokumentaatiota tuotetaan, miten projektia seurataan? 
* Ryhmän kesken Discord teksti- ja audio-kanava, dokumentaatiota kerätään SharePoint:tiin ja projektin seuranta toimii GitHub:ista (opettajille jaettu linkki tarkastelua varten)
<br/>

### SWOT (Strengths, Weaknesses, Opportunities, Threats)

![SWOT](https://github.com/janlevea-git/Varastonhallinta-R3/blob/main/Documents/swot-lomake.png?raw=true)
<br/>

### Roadmap

![roadmap](https://user-images.githubusercontent.com/97241078/158337844-f2438abe-0f69-4dd0-9a09-0413fdaa6c8e.png)
<br/>

# Riskianalyysi 

Riskien tunnistaminen ja arviointi
* Lainattu työkalu hajoaa. 
* Lainattu työkalu häviää. 
* Väärä työkalu merkitty lainatuksi lainauspisteellä. 
* Tietokantapalvelin/tietokanta hajoaa/korruptoituu. 


Riskienhallintakeinot 
* Jos työkalu hajoaa/häviää täytyy olla tieto lainaajasta tallella. 
* Työkalut pitää pystyä merkitsemään lainauspisteellä niin ettei virheitä tapahdu. Esimerkiksi väärä työkalu merkitään tietokantaan. 
* Inventaarioiden inhimillisten virheiden ennalta-ehkäiseminen (useampi inventoija/tuplatarkistus). 

Varautuminen vahinkoihin 
* Mitä tehdään tilanteessa jossa työkalu on mennyt lainaajalla rikki? Tai se on hukattu? Miten ja missä tapauksessa työkalu korvataan? Miten työkalun arvo määritellään? 
* Pitää olla kunnolliset varmuuskopiot tietokannoista jotta tallennettuja tietoja ei menetetä. 

Seuranta ja vahingoista oppiminen 
* Lainaaja pystyy näkemään kuitista onko lainattu työkalu kuitissa oikea.  

***

### Muuta
<br/>

1. TAUSTA 
Projekti toteutetaan koska työkaluja on hävinnyt lainauksien jälkeen, eikä työkalulainauksia ole onnistuttu seuraamaan. Projekti toteutetaan jotta työkalujen hävikki saadaan poistettua ja lainaustilanne järkeistettyä. Lainauspalvelu tulee käyttöön Rasekossa niille puolille joissa työkaluja on lainattu opiskelijoille. 

2. TARKOITUS JA TAVOITTEET 
Projekti on tärkeä koska sillä saadaan seurattua lainattuja työkaluja, jotta niitä ei enää häviä. Tarvitaan tietokantakaavio, työpöytä-, sekä webbipohjainen -käyttöliittymä. 

3. TOIMENPIDE- JA RESURSSISUUNNITELMA 

Tarvittavat resurssit: 
* Tietokantapalvelin 
* Lainauspisteen tietokone 
* Viivakoodinlukija 
* RFID-lukija 
* Opiskelijoiden tiedot ADsta (tallennetaan vain minimimäärä tietoa opiskelijoista) 
* Työkalukuvat lainattavista työkaluista (webkameralla) 

Henkilöresurssit: 
* Lainausjärjestelmää koodaavat opiskelijat 
* Lainauspistettä hoitavat opiskelijat 
* Palvelin-/lainauspiste-tietokoneen kasaavat opiskelijat 

4. AIKATAULU 
Suunnittelu on käynnissä. Ensimmäinen prototyyppi valmiiksi kevään aikana. Lisää aikataulusta kts. ylempänä oleva alustava roadmap-kuva. 

5. BUDJETTI 
Pieniin hankintoihin on mahdollista saada rahoitus. Esim. viivakoodinlukijat, RFID-kortit, -lukijat, lainaustietokone, tietokantapalvelin.  

6. PROJEKTIORGANISAATIO 
Raseko 
* Tieto- ja viestintätekniikan ohjelmointipuoli (sovelluksen toteutus) 

7. TIEDOTTAMINEN JA VIESTINTÄ 
Ryhmän keskeinen viestintä on tämän ryhmän kohdalla tapahtunut pääasiallisesti Discordissa. Ryhmän projektille on tehty GitHub-repositorio, OneDrive-dokumenttikansio. 

8. RISKIT JA RISKIEN HALLINTA 
kts. Riskianalyysi ylempänä 

9. LAADUNVARMISTAMINEN 
Lainausjärjestelmän pitää olla helppokäyttöinen. Työkalujen sekä oppilaiden tiedot tulee tulla tietokantaan aina oikein. Työkaluja kuvatessa kuvien täytyy olla samankokoisia. 

10. PÄÄTTÄMINEN JA SEURANTA 
Projekti päättyy kun sovellus on julkaisuvalmis. Projektia täytyy ylläpitää ja päivittää/korjata myös jälkeenpäin. Sovellus täytyy dokumentoida hyvin ja varmistaa sovelluksen helppokäyttöisyys, sekä päivitettävyys. 
