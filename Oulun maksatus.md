
# Oulun palvelusetelimaksatus – Tekninen käyttöohje

## 1. Johdanto
**Tarkoitus:**  
Tässä käyttöohjeessa kuvataan Oulun palvelusetelimaksatuksen integraatiota. Tarkoituksena on auttaa sovelluksen kehittäjiä ymmärtämään integraatiota.

Palvelustelimaksatus on eVakan kuntakohtainen mukautus, joka on rakennettu Oulun kaupungin tarpeisiin. Palvelusetelimaksatusjärjestelmä on InTime.

## 2. Kohderyhmät ja lähdekoodi

**Kohderyhmät:**
- Kehittäjät
- Ylläpitäjät
- Tuotantotuki

**Lähdekoodi:**

Määrittelyt palvelustelimaksatuksesta löytyvät kunnan [Teamsista](https://oulunkaupunki.sharepoint.com/:x:/r/sites/Vaka-eVaka-tyoryhmat-Implementaatiojaintegraatio/Jaetut%20asiakirjat/Implementaatio%20ja%20integraatio/K%C3%A4ytt%C3%B6%C3%B6notto/Palvelusetelimaksatus/IntimePlus_eVaka_palvelusetelimaksatus_kuvaus_20220607.xlsx?d=w3d3d38b4db334d90a4dc526d3597c580&csf=1&web=1&e=C9xlYQ)

Määrittelyn perusteella tehty Oulun palvelusetelimaksatuksen lähdekoodi löytyy täältä: [Payment](https://github.com/Oulunkaupunki/evakaoulu/tree/958a0e5d43b6a758b53ad1549abdc0b139723c05/service/src/main/kotlin/fi/ouka/evakaoulu/payment/service) 


---

## 3. Tietovirta ja asetukset

![img_1.png](data/Maksatus.png)

Data palvelusetelimaksatukselle tulee eVakan Maksatus-välilehden kautta, jota kautta generoidaan palvelusetelimaksatusaineistot.


![img.png](data/SiirraMaksatus.png)

Käyttäjä valitsee palvelusetelimaksatusaineiston ja siirtää ne InTime-järjestelmään määritelly muodon mukaisesti. Tiedot siirtyvät SFTP-siirron kautta. SFTP palvelusta tiedot siirtyvät eteenpäin maksatusjärjestelmään.

### Feature-flagit
Palvelusetelimaksatus aktivoidaan frontendin featureflagilla `voucherUnitPayments`, jotta yllä oleva käyttöliittymä on nähtävillä.

### Ympäristömuuttujat jne.
- Palvelustelimaksatuksen salaisuudet löytyvät parameter storesta. 
- SFTP osoite löytyy infrasta.


