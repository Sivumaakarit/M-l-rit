# 🍌 Mölyapinat & Sivumaakarit: Verkkokauppa- ja Automaatioarkkitehtuuri

Tämä dokumentti sisältää täydellisen ja pysyvän yhteenvedon Mölyapinoiden verkkokauppatoteutuksesta, automaatioista, talous- ja ALV-laskelmista, kirjanpitotyökaluista sekä ohjeet järjestelmän ylläpitoon ja uusien tuotteiden lisäämiseen.

---

## 1. Järjestelmän Arkkitehtuuri & Tilausketju

Verkkokauppa on rakennettu 100 % automatisoiduksi: tilausten vastaanotto, maksu, valmistus tehtaalla, postitus ja asiakkaan seurantaviestit toimivat ilman manuaalista työtä.

```
[1. Asiakas tilaa sivulta (molyapinat.fi)]
             │
             ▼
[2. Stripe Kassa & Maksutavat (Kortti, MobilePay jne.)]
             │
             ├─────────────────────────────────────────────────┐
             ▼ (Raha tilillesi)                                ▼ (Webhook-kutsu Verceliin)
     [Stripe siirtää rahat]                         [api/stripe-webhook.ts]
                                                               │
                                                               ▼ (Luo tilauksen koon & osoitteen mukaan)
                                                    [3. Printfulin Tehdas (Riika, Latvia)]
                                                               │
                                                               ▼ (Paita painetaan ja pakataan)
                                                    [4. Paketti toimitukseen (Posti)]
                                                               │
                                                               ▼ (Printful ilmoittaa valmistumisesta)
                                                    [api/printful-webhook.ts]
                                                               │
                                                               ▼ (Resend lähettää asiakkaalle)
                                                    [5. Sähköposti: "Mölyapinat paita on matkalla!" + Postin seurantalinkki]
```

### Ketjun vaiheet sekunti sekunnilta:
1. **Asiakkaan tilaus:** Asiakas valitsee koon (XS–XL) interaktiivisesta galleriasta, näkee uudet mallikuvat ja siirtyy Stripe-kassalle.
2. **Maksutapahtuma:** Asiakas maksaa 24,90 € (toimituskulut 0 € sisältyy hintaan). Stripe kirjaa maksun ja asiakkaan toimitusosoitteen.
3. **Automaattinen tehdaslähetys (`api/stripe-webhook.ts`):** 
   - Stripe lähettää `checkout.session.completed` -kutsun palvelimellemme.
   - Koodi poimii asiakkaan osoitteen ja valitun koon.
   - Tilaus lähetetään välittömästi Printfulin tehtaalle tuotantoon.
   - Pakettiin injektoidaan personoitu lähetyslista (Mölyapinat-apinalogo + tervehdys).
4. **Valmistus & Postitus:** Printful valmistaa paidan ja antaa sen Postin kuljetettavaksi.
5. **Seurantaviesti asiakkaalle (`api/printful-webhook.ts`):**
   - Kun Printful postittaa paketin, se kutsuu `package_shipped` -webhookiamme.
   - Koodimme lähettää Resend-sähköpostipalvelun kautta asiakkaalle iloisen, brändätyn toimitusvahvistuksen, jossa on suora **"Seuraa lähetystä (Posti)"** -painike.
   - Vastausosoitteena (`Reply-To`) toimii `jullenmusiikki@gmail.com`.
6. **Palautus- ja vaihtokäytäntö (Reilut pelisäännöt & nollariski):**
   - **Viallinen tuote:** Printful korvaa 100 % veloituksetta uudella, kun kuva lähetetään osoitteeseen `jullenmusiikki@gmail.com`.
   - **Koon vaihto tai katumus:** Asiakas vastaa itse palautuksen postikuluista Lohjalle (kuluttajansuojalain mukainen ehto mittatilaustuotteissa).
   - Palautettu ehjä paita otetaan bändin keikkamyyntiin, jolloin rahaa ei häviä.

---

## 2. Talous- ja Katelaskelma (Per Paita)

Myyntihinta: **24,90 €** (kuluttajahinta sis. 25,5 % ALV ja toimituskulut).

| Erä | Summa | Selite |
| :--- | :---: | :--- |
| **Kuluttajahinta** | **24,90 €** | Asiakkaan maksama kokonaishinta |
| – Myynnin ALV (25,5 %) | **-5,06 €** | Verottajan osuus (veroton myynti on 19,84 €) |
| – Stripe-välityskulu | **-0,62 €** | Korttimaksu / MobilePay (n. 1,5–1,8 % + 0,25 €, ALV 0 %) |
| – Printful-paita + DTG-printti | **-8,11 €** | Gildan 5000B + iso rintapainatus (ALV 0 % Y-tunnuksella) |
| – Printful-rahti Suomeen | **-4,49 €** | Posti Flat Rate -toimitus asiakkaan kotiosoitteeseen |
| **= PUHDAS LIIKEVOITTO** | **+6,62 €** | **Käteinen yrityksen tilille per paita (Kate 33,4 %)** |

### Miksi tämä malli on ylivoimainen pienyrittäjälle:
* **0 € varastoriskiä:** Yhtäkään paitaa ei tarvitse ostaa ennakkoon varastoon seisomaan.
* **0 h pakkausrumbaa:** Printful huolehtii tulostuksesta, laatikoinnista ja postituksesta.
* **Terve 33,4 % kate:** Yli 6,60 euroa puhdasta voittoa per paita riskittömästi.
* **Psykologinen hinnoittelu:** 24,90 € ilmaisella toimituksella on alle 25 euron maagisen heräteostokynnyksen vanhemmille ja faneille.

---

## 3. ALV ja Verotus: Y-tunnus & OmaVero

### A. Stripe ja ALV
* Stripe laskuttaa omat välityspalkkionsa (n. 0,62 €) **ALV 0 % käännetyllä verovelvollisuudella (EU Reverse Charge)**, koska olet syöttänyt Stripeen Y-tunnuksesi (`3631144-1`).
* Asiakkaan maksamasta 24,90 eurosta 5,06 € on arvonlisäveroa. Stripe siirtää koko rahan tilillesi, ja sinä tilität 5,06 € Suomen Verohallinnolle.

### B. Printful ja ALV 0 % (EU Reverse Charge) -hyväksyntäprosessi
* Printful sijaitsee Latviassa (EU-maa).
* **Tärkeä käytännön huomio:** Printful **hylkää** julkiset YTJ-tulosteet, koska kuka tahansa voi tulostaa niitä netistä.
* **Oikea hyväksytty dokumentti:**
  1. Kirjaudu OmaVeroon toiminimen/yrityksen puolesta.
  2. Valitse: *Veroasiat ➔ Todistukset ➔ Todistus arvonlisäverovelvollisuudesta*.
  3. Laita rasti ruutuun *"Haluan tilata alv-todistuksen"* ja lähetä tilaus.
  4. OmaVero tuottaa monikielisen PDF-todistuksen (*Certificate of VAT registration*), jossa on Verohallinnon virallinen leima ja QR-koodi.
* **Printfulin Legal Infon täsmäytys (Kriittinen vaihe):**
  - Ennen ALV-hakemuksen lähettämistä varmista osoitteessa `Printful Dashboard > Settings > Billing > Legal info`:
    * **Full name:** `Esko Ilmari Mäki` (etunimi ensin)
    * **Status:** `Registered business` (tai *An individual or sole proprietorship*)
    * **Company name:** `Sivumaakarit`
    * **Registration number:** `3631144-1` (virallinen Y-tunnus väliviivalla)
    * **Address:** `Siuntionkatu 21b B 2, 08150 Lohja`
* **ALV-tunnuksen syöttö:**
  - Siirry: `Billing > VAT / Tax ID`.
  - Syötä VAT ID muodossa: `FI36311441` (ilman väliviivaa).
  - EU:n VIES-tietokanta hakee automaattisesti nimen virallisessa muodossa: `Mäki Esko Ilmari / Sivumaakarit`.
  - Liitä Verohallinnon PDF ja lähetä (*Submit*).
* **Jos hakemus oli aiemmin hylätty (*Declined*):**
  - Tiedot eivät päivity automaattisesti, vaan vanha merkintä pitää ensin poistaa roskakorikuvakkeesta (**Remove**), jonka jälkeen uusi hakemus lähetetään puhtaalta pöydältä.
* **Tulos:** Printful vahvistaa statuksen (**Approved**). Tämän jälkeen Printful laskuttaa tuotannon ja rahdin suoraan **ALV 0 % käännetyllä verovelvollisuudella**, eikä Latvian 21 % alvia tarvitse maksaa.

### C. Sivumaakareiden ja Mölyapinoiden Suhde Verotuksessa
* Sivumaakarit (Y-tunnus 3631144-1) toimii virallisena verkkokaupan operaattorina ja tavarakauppiaana. Toiminimellä voi vapaasti harjoittaa verkkokauppatoimintaa mainostoimiston lisäksi.
* Verottajalle tämä on normaalia tavarakauppaa: myynnistä tilitetään ALV 25,5 % ja liikevoitto on yrityksen tuloa.

### D. Omakustanteiset Lahjat, Koon Vaihdot ja Bänditilaukset (12,60 €)

1. **Mistä 12,60 € omakustannehinta muodostuu?**
   * Gildan 5000B -paita + DTG-väripainatus rintaan: **8,11 €**
   * Postin toimitus seurannalla suoraan asiakkaalle/bändiläiselle: **4,49 €**
   * **Yhteensä:** **12,60 € (ALV 0 %)**.
   * Tämä on Printfulin puhdas nettohinta ilman välikäsiä, veroja tai katteita.

2. **Miksi tehtaalta tulee ALV 0 %?**
   * Printful sijaitsee Latviassa (EU-maa). Kun suomalainen yritys (Sivumaakarit, Y-tunnus 3631144-1) tekee B2B-oston toisesta EU-maasta hyväksytyllä ALV-tunnuksella (`FI36311441`), sovelletaan **EU:n käännettyä verovelvollisuutta (Reverse Charge)**. Printful ei lisää laskuun Latvian 21 % veroa.

3. **Miten bändin pikatilaukset (5–6 kpl) hoidetaan virallisesti?**
   * **Tapa A (Suositus – Promotuotteet / Esiintymisasut):**  
     Paidat tilataan hallintapaneelista (`/hallinta`) bändin esiintymisasuiksi, promovaatteiksi tai näytekappaleiksi. Printfulin kuitti (esim. 6 × 12,60 € = 75,60 €) viedään kirjanpitoon **100 % vähennyskelpoisena markkinointikuluna**. Kukaan ei maksa väliin mitään, eikä Verottajalle tarvitse raportoida erillisiä tuloja.
   * **Tapa B (Jos bändiläinen maksaa itse, esim. lapselleen):**  
     Bändiläinen voi maksaa 12,60 € omakustannehinnan suoraan Sivumaakareiden tilille tai MobilePaylla viitteellä *"Omakustannepaita bändijäsen / kulukorvaus"*. Tällöin tilille tullut raha ja Printfulille lähtenyt kulu kumoavat toisensa nollatulokseksi (läpijuoksuerä).

---

### E. Miksi normaalin myynnin katetta (+6,62 €) EI voi jakaa suoraan bändille käteen?

Jos verkkokaupan myynnistä syntyvää liikevoittoa (+6,62 € / paita) alettaisiin jakaa suoraan bändiläisille tilisiirtoina tai käteisenä, **Esko jäisi itse siitä suoraan miinukselle**:

1. **Tuloverotus lankeaa kokonaan Eskolle:**  
   Verkkokaupan 6,62 € kate on Sivumaakareiden virallista liiketulosta. Esko maksaa siitä toiminimellään henkilökohtaisen tuloveron (esim. 30–40 %). Jos 6,62 € annettaisiin bändiläiselle, Esko maksaisi heidän veronsa omasta pussistaan!
2. **Rahan siirtäminen yksityishenkilöille katsotaan palkaksi:**  
   Yritys ei voi maksaa rahaa bändikaverille ilman laskua ilman, että se katsottaisiin palkaksi, mikä vaatisi ennakonpidätyksen, Tulorekisteri-ilmoitukset ja työnantajamaksut.
3. **Esko kantaa kaikki kulut ja riskit:**  
   Sivumaakarit maksaa domainin, Vercel-palvelimen, Stripe-komissiot, kirjanpitäjän kulut sekä vastaa mahdollisista Postin hukkumista ja asiakaspalautuksista.

#### Miten verkkokaupan tuotot käytetään fiksusti ja laillisesti:
* **Malli 1 (Selkein):** Tuotto jää Sivumaakareille korvauksena järjestelmän rakentamisesta, ylläpidosta ja riskinkannosta. Bändi saa vastineeksi ilmaisen valmiin kaupan ja paidat omakustannehintaan.
* **Malli 2 (Bändin yhteiset kulut):** Kertyneellä voitolla maksetaan suoraan bändin yhteisiä kuluja yrityksen nimissä (treenikämppä, studioäänitykset, miksaus, keikkajulisteiden painatus tai piuhat/keikkatarvikkeet). Nämä ovat yritykselle vähennyskelpoisia kuluja, jolloin rahaa ei haihdu veroihin.

---

### F. Valmis WhatsApp-viesti bändin ryhmään

Voit kopioida tämän viestin suoraan bändiläisille, kun he ihmettelevät halpaa 12,60 € hintaa:

> *”Moro bändi! 🐒 Tässä nopea selitys, miksi saadaan nää paidat meille vain **12,60 €** kappalehintaan:*  
> *Normaalisti kaupassa hinta on 24,90 €, koska siinä on mukana kuluttaja-ALV (25,5 %), verkkokaupan kulut ja kate.*  
> *Me saadaan tää kuitenkin tähän hintaan, koska:*  
> *1. Tilaan nää suoraan mun toiminimen kautta tehtaalta: Kyseessä on B2B-osto, jolloin tehtaalta laskutetaan suoraan **ALV 0 %**.*  
> *2. Kyseessä on bändin oma erä: Kun tilataan muutama paita meille bändiasuiksi / näytekappaleiksi, se menee suoraan tehtaalta ilman välikäsiä, veroja tai katteita.*  
> *Kulut tasan omakustanteena: Paita + väripainatus 8,11 € + Postin kotiinkuljetus 4,49 € = **12,60 €**.*  
> *Laita mulle viestillä koko + osoite, niin näpyttelen tehtaalle tilaukseen. Maksun voi hoitaa mulle suoraan MobilePaylla! 👊”*

---

### G. Verottajan aikataulut (Toiminimi / Sivumaakarit)
1. **ALV-ilmoitus (OmaVero):**
   * Jos valittu verokausi on kalenterivuosi: ilmoitus ja maksu kerralla **28.2.2027**.
   * *(Tarkistettavissa OmaVerosta: Omat veroasiat ➔ Arvonlisävero).*
2. **Elinkeinotoiminnan veroilmoitus (Lomake 5):**
   * Annetaan vasta **keväällä 2027 (huhtikuun alussa)**.
   * Siinä ilmoitetaan vain koko vuoden yhteenlaskettu liikevaihto miinus kulut = verotettava liiketulos.

---

## 4. Salainen Kirjanpito- ja Hallintanäkymä (`/hallinta`)

Sivustolle on rakennettu kevyt ja suojattu kirjanpitoapuri osoitteeseen:
👉 **`https://molyapinat.fi/hallinta`** (paikallisesti: `http://localhost:8080/hallinta`)

### Ominaisuudet ja välilehdet:
* **Salasanasuojaus:** Salasana on **`Huhtikuu26`**.
* **Neutraali ulkoasu:** Kirjautumisruudussa lukee vain *”Mölyapinat Hallinta”*.
* **Välilehti 1: 📊 Verkkokaupan Myynnit & Kirjanpito:**
  - Verollinen myynti (€), ALV 25,5 %, Tuotantokulut ja Puhdas liikevoitto.
  - **Veroilmoitusapuri:** Näyttää suoraan yhteenlasketut summat niihin ruutuihin, joita OmaVero ja Lomake 5 kysyvät.
  - **Lataa Excel / CSV:** Yhdellä klikkauksella saat ladattua `Molyapinat_Kirjanpitoraportti_2026.csv` -tiedoston.
* **Välilehti 2: ⚡ Uusi Pikatilaus (Koon vaihdot, lahjat & bändipaidat):**
  - Voit tilata paidan suoraan Printfuliin syöttämällä vastaanottajan osoitteen ja valitsemalla koon.
  - Lomakkeessa on kytkin: **"Vahvista tilaus heti tuotantoon (Auto-confirm)"** vs **"Suositus testeihin: Luonnos (Draft)"**.
  - Luonnostilassa voit tarkistaa tilauksen ja perua sen Printfulissa ilman mitään kuluja!
  - Pikatilaukset pidetään täysin erillään myynneistä, joten ne **eivät sotke myynnin ALV:ia**, vaan toimivat valinnaisina yrityksen kuluvähennyksinä.
* **📧 Automaattiset sähköposti-ilmoitukset Eskolle (`eskomk@gmail.com`):**
  - Jokaisesta saapuneesta tilauksesta (Stripe-ostot ja pikatilaukset) lähtee heti sähköposti suoraan osoitteeseen `eskomk@gmail.com`.
  - Viestissä on asiakkaan tiedot, osoite, valittu koko sekä suora linkki Printfuliin kuittausta tai perumista varten.

### Tilaustavan ohjaus (Luonnos / Draft vs Suora automaatio):
- **Asetus:** `PRINTFUL_AUTO_CONFIRM=false` (Asetettu `.env.local`-tiedostoon ja asetettavissa Verceliin).
- **Kun `PRINTFUL_AUTO_CONFIRM=false`:** Tilaukset luodaan Printfuliin luonnoksina (Draft). Esko saa sähköpostiin tiedon ja linkin, käy tarkistamassa tilauksen ja voi joko hyväksyä sen painoon tai perua sen.
- **Kun `PRINTFUL_AUTO_CONFIRM=true`:** Tilaukset siirtyvät 100 % suoraan tuotantoon Riian tehtaalle ilman kuittaustarvetta.
### Nelinkertainen SEO- ja Näkymättömyyssuojaus:
1. `public/robots.txt` sisältää kiellon `Disallow: /hallinta` kaikille hakukoneille.
2. Sivun koodiin injektoidaan dynaamisesti `<meta name="robots" content="noindex, nofollow, noarchive" />`.
3. Sivuston navigaatiossa, footerissa tai teksteissä **ei ole yhtäkään linkkiä** tälle sivulle.
4. Sivua ei löydy sivukartasta (`sitemap.xml`).
👉 Kukaan ei voi eksyä sivulle vahingossa Google-haun kautta.

---

## 5. Tulevien Tuotteiden Lisääminen (Pipot, Lippikset, Hupparit)

Taustakoodi (`api/stripe-webhook.ts`) on rakennettu universaaliksi. Kun haluat lisätä uusia tuotteita myyntiin:

1. **Luo tuote Printfulissa:**
   - Tee uusi tuotepohja (esim. pipo tai lippis) Printfulin tuotevalikoimasta.
   - Ota talteen tuotteen Printful `sync_variant_id`.
2. **Luo Stripe Payment Link:**
   - Luo Stripessä uusi maksulinkki kyseiselle tuotteelle (esim. 19,90 €).
   - Aseta metadataan:
     - `sync_variant_id`: Printfulin varianttikoodi
     - `product_name`: esim. "Mölyapinat-talvipipo"
3. **Lisää tuote sivulle:**
   - Lisää tuotekortti ja ostosnappi [ShopSection.tsx](file:///Users/eskomaki/Antigravity/VerkkoSivut/Mölärit/src/components/ShopSection.tsx) -tiedostoon.
   - **Koko tausta-automaatio toimii suoraan ilman koodimuutoksia!**

---

## 6. Julkaisun ja Ympäristömuuttujien Checklist

1. **Printful ALV 0 % -status:** Tilassa **`Approved`** (EU Reverse Charge aktiivinen, veroton tuotantohinta 8,11 € + toimitus 4,49 € = 12,60 €).
2. **Kooditason varalinkki:** `ShopSection.tsx` sisältää aina `DEFAULT_STRIPE_PAYMENT_LINK` -varalinkin, jotta ostaminen toimii aina virheettömästi.
3. **Vercelin ympäristömuuttujat:**  
   Muista että `.env.local` ei siirry Gitiin. Ympäristömuuttujat lisätään Verceliin komennolla:
   ```bash
   echo -n "https://buy.stripe.com/..." | npx vercel env add VITE_STRIPE_PAYMENT_LINK production
   echo -n "oma_printful_api_avain" | npx vercel env add PRINTFUL_API_KEY production
   echo -n "oma_printful_api_avain" | npx vercel env add VITE_PRINTFUL_API_KEY production
   echo -n "18892987" | npx vercel env add VITE_PRINTFUL_STORE_ID production
   echo -n "re_..." | npx vercel env add RESEND_API_KEY production
   echo -n "true" | npx vercel env add PRINTFUL_AUTO_CONFIRM production
   ```
4. **Vercel SPA-reititys (`vercel.json`):**  
   Sisältää rewriten `{"source": "/((?!api/.*).*)", "destination": "/index.html"}`, jotta `/hallinta` toimii suorilla osoitteilla ilman 404-virheitä.
5. **Julkaisukomento Verceliin:**
   ```bash
   git add .
   git commit -m "feat: complete automated print-on-demand store with accounting dashboard"
   git push origin main
   npx vercel --prod --yes
   ```

---

## 7. Joulukuun 2026 Tuotantopäivitys & Opitut Virheet (Päivitetty 27.12.2026)

### Tehtyjen korjausten loki
1. **Printful API-token (`8omno...`):** Vanha token (`Oct 12, 2026`) vanheni `Dec 10, 2026` → luotiin uusi token, päivitettiin `.env.local` + Verceliin (`PRINTFUL_API_KEY` ja `VITE_PRINTFUL_API_KEY`).
2. **Printful-webhook (`package_shipped`):** Oli tyhjänä (`url: null`) → rekisteröitiin `https://molyapinat.fi/api/printful-webhook` (`types: ["package_shipped"]`).
3. **Live-Stripen webhook:** Live-Stripe Workbenchistä puuttui webhook kokonaan (siksi 3.12. tilaus ei koskaan käynnistänyt `api/stripe-webhook.ts`:ää) → ohjattiin luomaan live-destination `https://molyapinat.fi/api/stripe-webhook` (`checkout.session.completed`).
4. **Resend-lähettäjädomain (`molyapinat.fi`):** Verifioitiin Vercel DNS Auto configure -toiminnolla (`Verified` / `Ready`) ja lisättiin Verceliin `RESEND_FROM_EMAIL="Mölyapinat <tilaukset@molyapinat.fi>"`.
5. **Koodiparannukset & turvarajat (`api/stripe-webhook.ts` ja `api/printful-webhook.ts`):**
   - Tuki Stripe 2026:n `collected_information.shipping_details` -polulle.
   - `payment_status === "paid"` -tarkistus.
   - Välitön virhehälytyssähköposti `eskomk@gmail.com`, jos Printful-avain puuttuu tai Printful palauttaa virheen.
   - Turvarajat massatilauksia vastaan: `MAX_ITEMS_PER_ORDER=5`, `MAX_ORDERS_PER_DAY=10`, `MAX_ITEMS_PER_DAY=20` (fail-safe: jättää tilauksen `draft`-tilaan ja lähettää hälytyksen).
   - Admin-lähetyskuittaus `eskomk@gmail.com` **jokaisesta** lähetetystä paketista (kertoo myös onnistuiko asiakkaan sähköposti).
   - Ensisijainen seurantalinkki on heti toimiva Printful/Unisend (`shipment.tracking_url`), toissijaisena `Posti.fi` (aktivoituu kun paketti saapuu Suomeen 1–3 arkipäivässä), ja otsikkona aina **`Postin seurantakoodi:`**.
   - `/api/get-orders` suodattaa pois myös `archived`-tilaukset (vanha testitilaus `PF-182846626` piilotettu `/hallinta`-kirjanpidosta).
   - `AdminReport.tsx` korjaa tilauksen `#199561158` myyntihinnaksi toteutuneen `24,90 €` (Printful ylikirjoittaa lahjatilauksen `retail_costs.total`-kentän `54,08 €`:ksi).
6. **Serena Karlssonin tilaus `#PF199561158` (hyvitys):**
   - Alkuperäinen tilaus 3.12. (24,90 €, `Molyapinat-1xXS`).
   - Lähetetty 26.12. suoraan tuotantoon: `1× T-paita XS` + ilmainen lahja `1× White glossy mug / 11 oz` (Printful `22,89 €`, ALV `0,00 €`).
   - Paketti 1 (paita) lähetetty 27.12., seurantakoodi **`LI414823665LT`**. Paketti 2 (muki) tuotannossa Latviassa.

### Pakolliset asiat seuraaviin verkkokauppoihin (sama myös globaalissa skillissä `sivumaakarit_pod_ecommerce`)
- Varmista **live-Stripe** webhook erikseen (älä luota sandboxiin).
- Varmista Printful-tokenin voimassaoloaika (mieluiten `Never` / mahdollisimman pitkä).
- Varmista `GET /webhooks` Printfulista (`package_shipped`).
- Verifioi domain **Resendissä** + aseta `RESEND_FROM_EMAIL` **ennen** myynnin avaamista (`onboarding@resend.dev` ei lähetä asiakkaille!).
- Lisää turvarajat + virhehälytykset + admin-lähetyskuittaukset heti alussa.
- Tarkista todelliset postikulut aina `POST /orders/estimate-costs` -rajapinnasta (tarrat yhdistyvät paidan kanssa `+0,05 €`, magneetit ja mukit tulevat erillisinä paketteina).


