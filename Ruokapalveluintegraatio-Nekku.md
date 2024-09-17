# Yleiskuvaus
Ruokatilausintegraatio tekee läsnäolovarauksiin perustuvat ruokatilaukset käyttäen Nekku-rajapintaa. Tilaus tehdään xxxx - sovittava erikseen. Tilattavia ruokia ovat: aamupala, lounas, välipala, päivällinen ja iltapala.

# Ruokailijaraportti
Raportit osiosta löytyvä ruokailijaraportti näyttää päivä- ja yksikkökohtaisen ruokatilauksen. Jos lapsella on erityisruokavalio tai ruoan rakenne valittu, tämä näytetään raportissa omalla rivillään ja lisätietokentässä on lapsen nimi.
![image](https://github.com/espoon-voltti/evaka/assets/886091/91e98200-1ec2-4869-ae68-a54e268cc5b7)


# Tilauksen tekeminen Nekkuun
Kutakin asiakasnumeroa kohden haetaan tehdään yksi tilaus per päivä. Ennen tilausten lähetystä eVaka hakee Nekku rajapinnasta asiakaslistauksen jotta se voi muuttaa ryhmään tallennetun asiakasnumero customerID-tunnisteeksi.

# Läsnäolojen päättely
## Varhaiskasvatus sijoitus
Lapselle tehdään ruokatilaus jos tämä on läsnäolovarausten perusteella paikalla ruokailuaikaan. Jos lapsella ei ole eVakassa läsnäolovarausta tai poissaolomerkintää, tälle tilataan vakioruoat: aamupala, lounas ja välipala.

## Esiopetus tai valmistava opetus
Lapselle tilataan päiväkodin esiopetusaikana tarjottavat ruoat.

# Asetukset
* Ryhmäkohtainen Nekku asiakasnumero
![image](https://github.com/user-attachments/assets/82034af3-dcda-48a4-99e4-063482d8fc8b)
* Päiväkodin ruokailuajat
![image](https://github.com/user-attachments/assets/e6feaf91-0293-4cec-87dd-55b30ecc0dc5)
* Päiväkodin aukiolopäivät
* Päiväkodin esiopetusaika
* Esiopetuksen toimintakaudet
* Lapsen erityisruokavalio ja ruoan rakenne
![image](https://github.com/user-attachments/assets/e7e5b93e-247b-4edf-93cb-9f55700235f2)


# Nekku-järjestelmästä eVakaan synkronoitavat tiedot
eVaka hakee nämä tiedot 10 minuutin välein Nekku rajapinnasta. -- Tarkenna tämä!
* Erityisruokavalio lista

_* Ruoan rakenne lista -- Tarvitaanko rakennetta?_

_* Mahdolliset Nekku-lista ruoista, joita voidaan tilata - Onko rajapintaa olemassa (MealTypeMapperin kovakoodauksen sijasta)_

# Nekku-järjestelmään eVakasta synkronoitavat tiedot


_# Feature-flagit_
_Asettamalla front-end feature flag `jamixIntegration` `false`ksi voidaan piilottaa henkilökuntanäkymästä kaikki ruokatilauksiin liittyvät osiot; esim. päiväkodin ruokailuajat, ruokalijaraportti ja lapsen ruokavalio._
_# Ympäristömuuttujat / Spring propertyt_
_- `evaka.job.send_jamix_orders.enabled = true`_
_- `evaka.job.sync_jamix_diets.enabled = true`_
_- `evaka.integration.jamix.enabled = true`_
_- `evaka.integration.jamix.url`: Jamix-rajapinnan URL operaation nimeen asti, esim. `https://fi.jamix.cloud/japi/pirnet/`_
_- `evaka.integration.jamix.user`: HTTP Basic Auth -käyttäjätunnus_
_- `evaka.integration.jamix.password`: HTTP Basic Auth -salasana_

# Kuntakohtainen kustomointi - Tarkennettava
_Kullakin kunnalla käytetään eri versiota `MealTypeMapper`istä joka muuttaa ruokatyypin, esim. `MealType.LUNCH_PRESCHOOL`, Jamix-tilauksessa käytettäväksi mealID-tunnisteeksi. Käytettävän `MealTypeMapper`in voi asettaa kunnan Spring konfiguraatiossa._
* Voisiko MealTypet, tulla jotenkin Nekku-järjestelmästä eVakaan, jotta osattaisiin tehdä oikein tilauksia, eikä toisen järjestelmän ID:t ole eVakan koodissa?
* Ryhmäkohtainen customerID miten se liittyy tilaukseen Nekkussa? 
* Miten toimitaan, jos on retkilounas / joululounas, jottei tule kahta eri tilausta?
* Voidaanko tehdä tilaukset eVakasta Nekkuun esim. luonnokseksi, jolloin käydään hyväksymässä tilaus / Voisi olla ainakin hyvä välitila testauksissa.
* Pitääkö WooCommerceeen rakentaa uusia rajapintoja?
* Testiympäristö / tuotannossa oleva testipäiväkoti?
* Mitä jos lähettää uudeelleen tilauksen? -> Jamixissa ylikirjoittaa, entä Nekku