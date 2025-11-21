
# Oulun laskutus – Tekninen käyttöohje

## 1. Johdanto
**Tarkoitus:**  
Tässä käyttöohjeessa kuvataan Oulun laskutuksen integraatiota. Tarkoituksena on auttaa sovelluksen kehittäjiä ymmärtämään integraatiota.

Laskutus on eVakan kuntakohtainen mukautus, joka on rakennettu Oulun kaupungin tarpeisiin. Laskutusjärjestelmä on InTime.

## 2. Kohderyhmät ja lähdekoodi

**Kohderyhmät:**
- Kehittäjät
- Ylläpitäjät
- Tuotantotuki

**Lähdekoodi:**

Määrittelyt laskutukselle löytyvät [excelistä](data/eVaka_kuvauksen_selitykset.xlsx) ja [esimerkkilaskusta](data/eVaka_mallitiedosto.txt).

Määrittelyn perusteella tehty Oulun laskutuksen lähdekoodi löytyy täältä: [Invoice](https://github.com/Oulunkaupunki/evakaoulu/tree/main/service/src/main/kotlin/fi/ouka/evakaoulu/invoice) 


---

## 3. Tietovirta ja asetukset

![img_1.png](data/img_1.png)

Data laskuille tulee eVakan Laskut-välilehden kautta, jota kautta generoidaan laskut.

![img_2.png](data/img_2.png)

Käyttäjä valitsee laskut ja siirtää ne InTime-järjestelmään määritelly muodon mukaisesti. Tiedot siirtyvät SFTP-siirron kautta. SFTP palvelusta tiedot siirtyvät eteenpäin laskutusjärjestelmään.

### Feature-flagit
Laskutus on aina käytössä sovelluksessa, jolloin tätä ominaisuutta varten ei tarvita feature flageja asettaa.

### Ympäristömuuttujat jne.
- Laskutuksen salaisuudet löytyvät parameter storesta. 
- SFTP osoite löytyy infrasta.


