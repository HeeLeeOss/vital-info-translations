<!--
  Deliverable: Swahili translation of vetted dengue prevention guidance
  Project: vital-info-translations  ·  Task: vit-dengue-prevention-swahili
  Status: DRAFT — NOT FOR FIELD DISTRIBUTION until the two gates below are closed.
-->

# Homa ya Dengue: Kinga na Udhibiti — Mwongozo kwa Wahudumu wa Afya wa Jamii
# Dengue Prevention & Control — Guidance for Community Health Workers (Swahili)

> **⚠️ Hali ya hati / Document status: RASIMU — IMEWASILISHWA, BADO HAIJAIDHINISHWA.**
> Hii ni rasimu kamili ya tafsiri iliyowasilishwa kwa ajili ya ukaguzi. **Haijawa tayari kwa
> matumizi ya uwandani** na **haipaswi kusambazwa** mpaka milango miwili ifuatayo ifungwe (igatishwe)
> na kuandikwa katika PR:
>
> 1. **Idhini ya mkaguzi aliyehitimu (INASUBIRI).** Mkaguzi aliyehitimu anayezungumza Kiswahili
>    mwenye umahiri wa tafsiri ya afya, **asiye na uhusiano na mwandaaji wa rasimu**, lazima
>    athibitishe usahihi, istilahi za kitabibu, na ujumbe wa usalama (ona *Mkabidhi wa mkaguzi* hapa
>    chini). Kwa sababu rasimu hii ina **maudhui nyeti ya usalama ya "lini kutafuta huduma"**,
>    **mkaguzi wa pili huru** ni **lazima** kwa mujibu wa kanuni ya maudhui nyeti ya usalama ya mradi
>    (PLAN.md).
> 2. **Uthibitisho wa leseni na chanzo (INASUBIRI / INAZUIA).** Masharti halisi ya sasa ya matumizi
>    tena ya chanzo mahususi cha WHO lazima yathibitishwe kwa maandishi na kurekodiwa katika kiingilio
>    cha orodha-ya-vyanzo-vinavyoruhusiwa (allow-list), na maandishi ya Kiingereza yanayolingana na
>    tafsiri lazima **yalinganishwe mstari kwa mstari na chanzo halisi hai cha WHO** (ona *Asili/
>    Provenance* na *Bendera za kujikagua*). Rasimu hii iliandaliwa **bila kupakua moja kwa moja
>    (live fetch) ukurasa wa chanzo** (ufikiaji wa mtandao haukuwepo katika mazingira ya uandaaji).
>
> Wakala wa uandaaji **hauwezi** kujithibitishia milango hii miwili. Yote miwili imeandikwa kama
> wazi (haijafungwa) hapa chini.

---

## 1. Asili / Provenance (chanzo na uhusishaji)

| Sehemu | Thamani |
|---|---|
| **Chanzo (rasmi)** | Shirika la Afya Duniani (WHO) — karatasi ya ukweli *Dengue and severe dengue* |
| **Anwani ya chanzo (URL)** | https://www.who.int/news-room/fact-sheets/detail/dengue-and-severe-dengue |
| **Toleo / tarehe ya chanzo** | ⚠️ KUTHIBITISHA dhidi ya ukurasa hai (tarehe ya kuchapishwa/kusasishwa haikunaswa — upakuaji haukuwepo) |
| **Tarehe ya kupata** | Haikupakuliwa moja kwa moja; iliandaliwa 2026-06-28 kutokana na mwongozo ulioimarika wa WHO kuhusu dengue |
| **Leseni (imedaiwa, KUTHIBITISHA)** | Maudhui ya WHO kwa kawaida ni **CC BY-NC-SA 3.0 IGO** (Attribution–NonCommercial–ShareAlike 3.0 IGO) — **siyo** CC-BY. Karatasi za ukweli za wavuti zaweza kubeba masharti ya matumizi ya tovuti ya WHO; **thibitisha masharti halisi ya ukurasa huu mahususi kabla ya kuwasilisha.** |
| **Anwani ya leseni (URL)** | https://creativecommons.org/licenses/by-nc-sa/3.0/igo/ · Masharti ya WHO: https://www.who.int/about/policies/publishing/copyright |
| **Je, kazi-derivative / tafsiri inaruhusiwa?** | CC BY-NC-SA 3.0 IGO inaruhusu tafsiri **pamoja na** uhusishaji, sharti la ShareAlike, kizuizi cha matumizi yasiyo ya kibiashara, na **kanusho la lazima la tafsiri la WHO**. ⚠️ Thibitisha kuwa inahusu chanzo mahususi. |
| **Leseni ya towe (tafsiri hii)** | Inarithi **CC BY-NC-SA 3.0 IGO** (inalingana na chanzo). **HAIJAPEWA leseni mpya kama CC-BY.** |
| **Kiingilio cha orodha-ya-vyanzo (allow-list)** | `sources/allow-list.yaml` → `who-publications` — **`reviewStatus: provisional`** |
| **Lango gumu la mradi (hard gate)** | Chanzo chaweza kutafsiriwa **tu** pale `status == "included"` **NA** `reviewStatus == "confirmed"`. Kiingilio cha `who-publications` **bado ni `provisional`** (hakuna `sha256` wala `archiveUrl` ya nakala ya leseni). Kwa hiyo hati hii ni **rasimu iliyozuiwa**, siyo tafsiri iliyoidhinishwa. |
| **Mtafsiri** | Wakala wa Claude (rasimu) + mkaguzi binadamu aliyehitimu (INASUBIRI) |
| **Mkaguzi / idhini** | INASUBIRI (ona §7) |

> **Kwa nini hakuna upakuaji wa moja kwa moja:** mazingira ya uandaaji hayakuwa na ufikiaji wa
> kupakua wavuti (WebFetch haikuruhusiwa katika kikao hiki). Kwa mujibu wa sera ya mradi ("kama
> haijabainika, usitafsiri"; uthibitisho wa uadilifu wa chanzo unahitajika), **mkaguzi wa leseni/
> uzingatiaji lazima apakue ukurasa hai wa WHO, anase/achukue hash ya maandishi ya leseni, arekodi
> toleo + tarehe ya kupata, na alinganishe maandishi ya chanzo cha Kiingereza yaliyo hapa chini**
> kabla deliverable hii haijaidhinishwa.

---

## 2. Uhusishaji na kanusho la lazima la tafsiri

**Kanusho la lazima la tafsiri la WHO (Kiingereza — nakili neno kwa neno / reproduce verbatim):**

> *This translation was not created by the World Health Organization (WHO). WHO is not responsible
> for the content or accuracy of this translation. The original English edition shall be the
> binding and authentic edition.*

**Kanusho la tafsiri (kwa Kiswahili):**

> *Tafsiri hii haikuandaliwa na Shirika la Afya Duniani (WHO). WHO haina jukumu kuhusu maudhui wala
> usahihi wa tafsiri hii. Toleo asilia la Kiingereza ndilo toleo lenye mamlaka na linalofunga
> kisheria.*

**Uhusishaji / Attribution:** Imetoholewa na kutafsiriwa kutoka karatasi ya ukweli ya Shirika la Afya
Duniani *"Dengue and severe dengue"* (© WHO), yenye leseni (itathibitishwa) chini ya CC BY-NC-SA
3.0 IGO. Hakuna dokezo kwamba WHO inaidhinisha tafsiri hii, shirika lolote, bidhaa, au huduma.

---

## 3. Tafsiri ya Kiswahili (maandishi makuu / primary deliverable)

### Ukweli muhimu

- Homa ya dengue ni maambukizi ya virusi yanayoenezwa kwa binadamu kupitia kuumwa na mbu
  walioambukizwa, hasa mbu wa aina ya **_Aedes aegypti_**, na kwa kiasi kidogo zaidi
  **_Aedes albopictus_**.
- Takriban **nusu ya watu duniani** sasa wako hatarini kupata homa ya dengue, ikikadiriwa kuwa kuna
  **maambukizi milioni 100 hadi 400** kila mwaka. *(⚠️ takwimu — lazima zilinganishwe na chanzo hai
  kabla ya idhini; ona §6.)*
- Homa ya dengue hupatikana katika maeneo ya hali ya hewa ya tropiki na nusu-tropiki duniani kote,
  hasa **mijini na nusu-mijini**.
- Maambukizi mengi hayaonyeshi dalili au huwa hafifu, na watu wengi hupona ndani ya wiki 1–2.
- Baadhi ya wagonjwa hupatwa na hali **kali (homa ya dengue kali / *severe dengue*)** inayohitaji
  huduma ya hospitalini, na inaweza kuua.
- **Hakuna matibabu mahususi** ya homa ya dengue; lakini ugunduzi wa mapema na upatikanaji wa huduma
  ifaayo ya kitabibu hupunguza sana kiwango cha vifo.
- Kinga na udhibiti hutegemea kwa kiasi kikubwa **udhibiti wa vekta (mbu)**.

### Muhtasari

Homa ya dengue (wakati mwingine huitwa *"homa ya kuvunja mifupa"* / *break-bone fever*) ni maambukizi
ya virusi yanayoenea kutoka kwa mbu kwenda kwa binadamu. Huenea zaidi katika maeneo ya hali ya hewa
ya tropiki na nusu-tropiki.

Watu wengi wenye homa ya dengue **hawaonyeshi dalili zozote**. Wale wanaoonyesha dalili, mara nyingi
hupata **homa kali, maumivu ya kichwa, maumivu ya mwili, kichefuchefu, na vipele**. Watu wengi hupona
ndani ya **wiki 1–2**. Baadhi ya watu hupatwa na **dengue kali** na huhitaji huduma ya hospitalini;
katika hali mbaya, homa ya dengue yaweza kuua.

Waweza kupunguza hatari yako ya kupata homa ya dengue kwa **kuepuka kuumwa na mbu**, hasa **wakati wa
mchana**. Hadi sasa hakuna matibabu mahususi ya homa ya dengue; huduma hulenga zaidi **kutuliza
maumivu**.

### Jinsi maambukizi yanavyoenea (usambazaji)

- Husababishwa na virusi vya dengue (DENV), vyenye aina nne za serotype (DENV-1 hadi DENV-4).
  Kupona kutoka aina moja hutoa kinga ya maisha dhidi ya aina hiyo mahususi, lakini kinga dhidi ya
  aina nyingine ni ya sehemu na ya muda mfupi; kwa hivyo kuambukizwa baadaye na aina tofauti
  **huongeza hatari ya kupatwa na dengue kali**.
- Virusi huenea hasa kupitia mbu **_Aedes aegypti_**. Mbu huyu huwa hai **mchana**, na kuuma kwake
  huongezeka asubuhi na mapema na kabla ya machweo.
- Mbu hawa huzaliana katika **makusanyiko madogo ya maji yaliyotuama** (vyombo vya nyumbani,
  matairi yaliyotumika, n.k.).

**Kutoka kwa mbu kwenda kwa binadamu.** Virusi huenezwa kwa binadamu kupitia kuumwa na **mbu jike**
walioambukizwa, hasa *Aedes aegypti*. Baada ya mbu kunyonya damu ya mtu mwenye virusi vya dengue
(DENV), virusi hujizalisha katika **utumbo wa kati wa mbu** kabla ya kusambaa kwenye tishu nyingine,
ikiwa ni pamoja na **tezi za mate**. Muda kati ya mbu kumeza virusi na kuweza kuvisambaza kwa mtu
mwingine huitwa **kipindi cha kuatamia nje ya mwili (extrinsic incubation period, EIP)**. Kipindi
hiki huchukua takriban **siku 8–12** wakati halijoto ya mazingira iko kati ya **25 na 28 °C**.

**Kutoka kwa binadamu kwenda kwa mbu.** Mbu waweza kuambukizwa wanapomuuma mtu mwenye **virusi katika
damu (viraemic)**. Huyu aweza kuwa mtu mwenye dalili, mtu ambaye bado hajaanza kuonyesha dalili
(presymptomatic), au mtu asiye na dalili kabisa (asymptomatic). Usambazaji huu kutoka kwa binadamu
kwenda kwa mbu waweza kutokea hadi **siku 2 kabla** dalili hazijaanza na hadi **siku 2 baada** ya
homa kuisha.

**Kutoka kwa mama kwenda kwa mtoto.** Njia kuu ya usambazaji ni kupitia mbu, lakini kuna ushahidi wa
uwezekano wa maambukizi kutoka kwa mama mjamzito kwenda kwa mtoto wake. Katika hali hizo, watoto
wachanga waweza kupatwa na **kuzaliwa kabla ya wakati (njiti)**, **uzito mdogo wakati wa kuzaliwa**,
na **dhiki ya mtoto tumboni (fetal distress)**.

**Njia nyingine.** Kumeripotiwa visa vichache vya usambazaji kupitia **bidhaa za damu**, **utoaji wa
viungo**, na **kuongezewa damu**.

### Ishara na dalili

- Watu wengi walioambukizwa hawaonyeshi dalili. Dalili zinapotokea, kwa kawaida huanza baada ya
  **kipindi cha kuatamia (incubation) cha siku 4–10** tangu kuumwa.
- Dalili kwa kawaida hudumu **siku 2–7**.
- Homa ya dengue hushukiwa wakati kuna **homa kali (40 °C / 104 °F)** ikiambatana na dalili mbili au
  zaidi kati ya zifuatazo:
  - maumivu makali ya kichwa;
  - maumivu nyuma ya macho;
  - maumivu ya misuli na viungo;
  - kichefuchefu au kutapika;
  - kuvimba kwa tezi;
  - vipele (upele) wa ngozi.
- Baada ya siku 2–7 wagonjwa wengi hupona.
- Watu wanaoambukizwa kwa **mara ya pili** wako katika **hatari kubwa zaidi ya kupatwa na dengue
  kali**.

### Dalili za onyo za dengue kali — dharura

Mara nyingi dalili za onyo hujitokeza **baada ya homa kupungua** (kwa kawaida kati ya siku ya 3 na
ya 7 tangu kuanza kwa ugonjwa). **Tafuta huduma ya kitabibu mara moja** ikiwa lolote kati ya
yafuatayo litatokea:

- maumivu makali ya tumbo;
- kutapika kusikokoma;
- kupumua kwa haraka;
- kutokwa damu kwenye fizi au pua;
- uchovu mkali au kukosa utulivu;
- damu katika matapishi au kinyesi;
- kiu kikali;
- ngozi iliyopauka na yenye baridi;
- hisia ya udhaifu mkubwa.

> **Dengue kali ni dharura ya kitabibu inayohatarisha maisha na yaweza kuua. Usisubiri — nenda
> kituo cha afya kilicho karibu zaidi mara moja.**

### Utambuzi, huduma na matibabu

- **Hakuna matibabu mahususi ya kuua virusi (antiviral).** Huduma hulenga kupunguza dalili na
  kumsaidia mgonjwa.
- **Visa vingi vya homa ya dengue vyaweza kutunzwa nyumbani** kwa kutumia dawa za kutuliza maumivu.
- Watu wenye **dengue kali** kwa kawaida huhitaji **kulazwa hospitalini**.
- Inafaa **kupumzika** na **kunywa maji ya kutosha**.
- **Parasetamoli (asetaminofeni)** yaweza kutumika kushusha homa na kutuliza maumivu.
- **Epuka** dawa za kuzuia uvimbe zisizo za steroidi (NSAIDs) kama vile **ibuprofeni** na
  **aspirini**, kwa sababu zaweza kuongeza hatari ya kuvuja damu.
- Fuatilia kuonekana kwa dalili za onyo, na tafuta huduma ya kitabibu mara moja ikiwa lolote
  litatokea.

> ⚠️ Dokezo kwa mkaguzi: Sehemu inayohusu dawa na kuepuka NSAIDs ni sehemu **nyeti kwa usalama**;
> uandishi wake lazima uthibitishwe kwa makini (ona §6 na §7).

### Chanjo

- Chanjo dhidi ya homa ya dengue zipo, lakini mapendekezo kuhusu matumizi yake na makundi
  yanayostahili **hubadilika na hutofautiana kati ya nchi na nchi**.
- Fuata daima **mwongozo wa sasa wa mamlaka ya afya ya taifa lako na wa WHO** kuhusu chanjo. Chanjo
  haichukui nafasi ya udhibiti wa mbu na kinga binafsi.

### Kinga na udhibiti (sehemu kuu)

Njia bora ya kujikinga na homa ya dengue ni **kuepuka kuumwa na mbu** na **kuondoa mazalia yao**.
Kwa kuwa mbu msambazaji huuma mchana, ulinzi unahitajika hata wakati wa mchana.

**Kwanza: Kinga binafsi dhidi ya kuumwa**
- Vaa mavazi yanayofunika sehemu kubwa ya mwili iwezekanavyo.
- Tumia **vyandarua** wakati wa kulala mchana, ikiwezekana vile **vilivyotiwa dawa ya kuua wadudu**,
  hasa kuwalinda watoto wachanga, watoto wadogo, wajawazito, na wagonjwa.
- Weka **nyavu za waya** kwenye madirisha na milango.
- Tumia **dawa za kufukuza mbu (repellents)** kwenye ngozi iliyo wazi au nguo (mfano, zile zenye
  **DEET**, **picaridin**, au **IR3535**), ukifuata maelekezo ya kibandiko kwa makini.
- **Mizunguko ya kufukuza mbu (coils)** na **vinukizo** yaweza kutumika ndani ya nyumba.

**Pili (muhimu zaidi): Kuondoa mazalia ya mbu**
- **Funika** vyombo vya kuhifadhi maji vya nyumbani, na **vimwage na kuvisafisha kila wiki**.
- Ondoa au pindua vitu vyovyote vinavyokusanya maji yaliyotuama (matairi yaliyotumika, ndoo,
  vyungu, sahani za vyungu vya mimea).
- Tupa taka ngumu ipasavyo ili maji yasikusanyike ndani yake.
- **Dawa za kuua viluwiluwi (larvicides)** zinazofaa zaweza kuongezwa kwenye matangi ya maji ya
  nje yasiyoweza kufunikwa.

**Tatu: Hatua za kijamii**
- Shiriki katika **kampeni za usafi** na uhamasishaji wa jamii ili kuondoa mazalia ya mbu.
- Wakati wa milipuko, hatua za dharura zaweza kujumuisha **kunyunyiza dawa za kuua wadudu angani
  (space spraying)** ili kupunguza idadi ya mbu waliokomaa.
- Saidia **ufuatiliaji na ukaguzi wa mbu** kwa ajili ya ugunduzi wa mapema wa hatari.

> **Lini kutafuta huduma:** Kila mtu mwenye dalili za onyo za dengue kali lazima atafute huduma ya
> kitabibu **mara moja**. Na pale homa ya dengue inapoenea katika eneo lako, nenda kituo cha afya
> mapema ukipatwa na homa.

### Hatua za WHO

Shirika la Afya Duniani (WHO) hukabiliana na homa ya dengue kwa njia zifuatazo, miongoni mwa
nyingine:

- kusaidia nchi kuthibitisha milipuko kupitia **mtandao wake wa maabara**;
- kutoa msaada wa kiufundi na mwongozo kwa ajili ya udhibiti wa milipuko;
- kusaidia nchi kuboresha mifumo yao ya kuripoti magonjwa;
- kutoa mafunzo na kujenga uwezo (capacity building);
- kuandaa mikakati inayotegemea ushahidi, hasa kupitia **Mpango wa Kimataifa wa Arbovirusi (Global
  Arbovirus Initiative)**.

---

## 4. English source-equivalent text (for reviewer verification)

> Provided so the reviewer can verify the Swahili against the source. ⚠️ **This English text must be
> reconciled against the live WHO fact sheet before sign-off** — it reflects established WHO dengue
> guidance but was not captured by live fetch.

**Key facts.** Dengue is a viral infection spread to humans through the bite of infected mosquitoes,
chiefly *Aedes aegypti* (and, to a lesser extent, *Aedes albopictus*). About **half of the world's
population** is now at risk, with an estimated **100–400 million infections each year**. Dengue is
found in tropical and subtropical climates worldwide, mostly in **urban and semi-urban areas**. Many
infections are asymptomatic or mild and most people recover in 1–2 weeks. Some develop **severe
dengue**, which needs hospital care and can be fatal. **There is no specific treatment**; early
detection and access to proper medical care greatly lower fatality. Prevention and control depend
mainly on **mosquito (vector) control**.

**Overview.** Dengue (sometimes called *break-bone fever*) is a viral infection that spreads from
mosquitoes to people, most common in tropical and subtropical climates. Most people with dengue have
**no symptoms**; those who do most often have high fever, headache, body aches, nausea and rash.
Most recover in **1–2 weeks**. Some develop **severe dengue** and need hospital care; severe dengue
can be fatal. You can lower your risk by **avoiding mosquito bites**, especially **during the day**.
There is no specific treatment to date; care focuses on **treating pain**.

**Transmission.** Caused by dengue virus (DENV), with four serotypes (DENV-1 to DENV-4). Recovery
from one serotype gives lifelong immunity to that serotype but only partial, temporary protection
against the others; a later infection with a different serotype **increases the risk of severe
dengue**. Spread mainly by *Aedes aegypti*, which **bites during the daytime** (peaking in early
morning and before dusk). These mosquitoes breed in **small collections of standing water**
(household containers, used tires, etc.).

*Mosquito-to-human:* the virus is transmitted by the bite of infected **female** mosquitoes, mainly
*Aedes aegypti*. After feeding on a DENV-infected person, the virus replicates in the mosquito
**midgut** before spreading to other tissues including the **salivary glands**. The time from
ingesting the virus to being able to transmit it is the **extrinsic incubation period (EIP)**, about
**8–12 days** at ambient temperatures of **25–28 °C**. *Human-to-mosquito:* mosquitoes can be
infected by biting a **viraemic** person — someone with symptoms, someone presymptomatic, or someone
asymptomatic — from up to **2 days before** symptoms start until up to **2 days after** the fever
resolves. *Maternal:* there is evidence of possible transmission from a pregnant person to their
baby; infants may then experience **preterm birth**, **low birth weight** and **fetal distress**.
*Other modes:* rare cases via **blood products**, **organ donation** and **transfusion**.

**Signs and symptoms.** Most people are asymptomatic. When symptoms occur, they appear after a
**4–10 day incubation**, last **2–7 days**, and include **high fever (40 °C / 104 °F)** plus two or
more of: severe headache, pain behind the eyes, muscle and joint pains, nausea, vomiting, swollen
glands, rash. People infected a **second time** are at **greater risk of severe dengue**.

**Severe dengue — warning signs (emergency).** Often appear **after the fever subsides** (typically
days 3–7 of illness). **Seek care immediately** for: severe abdominal pain; persistent vomiting;
rapid breathing; bleeding gums or nose; severe fatigue or restlessness; blood in vomit or stool;
extreme thirst; pale, cold skin; weakness. **Severe dengue is a life-threatening medical
emergency — go to the nearest health facility at once.**

**Diagnosis, care and treatment.** No specific antiviral treatment; care is supportive — **rest** and
adequate **fluids**. **Most dengue cases can be managed at home** with pain medicine; people with
**severe dengue** usually need **hospitalization**. **Paracetamol (acetaminophen)** may be used for
fever and pain. **Avoid NSAIDs such as ibuprofen and aspirin**, which can increase bleeding risk.
Watch for warning signs and seek care immediately if any appear.

**Vaccines.** Dengue vaccines exist, but recommendations on their use and eligible groups **vary by
country and change over time**. Always follow current **national health authority and WHO**
guidance. Vaccination does not replace mosquito control and personal protection.

**Prevention and control.** The best prevention is to **avoid mosquito bites** and **eliminate
breeding sites**; because the vector bites in daytime, protection is needed during the day.
*Personal protection:* wear covering clothing; use mosquito nets (ideally insecticide-treated),
especially for infants, young children, pregnant people, and the sick, when sleeping by day; fit
window/door screens; apply repellents (e.g., DEET, picaridin, IR3535) to exposed skin/clothing per
label; use coils and vaporizers indoors. *Eliminate breeding sites (most important):* cover, empty,
and clean water-storage containers **weekly**; remove or overturn items that collect standing water
(used tires, buckets, pots, plant-pot saucers); dispose of solid waste properly; apply appropriate
**larvicides** to outdoor water containers that cannot be covered. *Community measures:* join
clean-up and awareness campaigns; during outbreaks, emergency control may include **space spraying**
of insecticides; support mosquito surveillance. *When to seek care:* anyone with severe-dengue
warning signs must seek care **immediately**.

**WHO response.** WHO responds to dengue by supporting countries to confirm outbreaks through its
**laboratory network**; providing technical support and guidance for outbreak management; helping
countries improve reporting systems; providing training and capacity building; and developing
evidence-based strategies, notably through the **Global Arbovirus Initiative**.

---

## 5. Preserved-terminology glossary (EN ↔ SW)

| English | Kiswahili | Notes |
|---|---|---|
| Dengue / severe dengue | homa ya dengue / homa ya dengue kali | |
| *Aedes aegypti* | mbu *Aedes aegypti* | Latin name kept (italic) |
| *Aedes albopictus* | mbu *Aedes albopictus* | Latin name kept (italic) |
| Vector / vector control | vekta (mbu msambazaji) / udhibiti wa vekta | ⚠️ confirm MoH-preferred Swahili term |
| Mosquito breeding sites | mazalia ya mbu | |
| Standing water | maji yaliyotuama | |
| Larvae / larvicide | viluwiluwi (lava) / dawa ya kuua viluwiluwi (larvicide) | |
| Insecticide | dawa ya kuua wadudu | |
| Insecticide-treated net | chandarua chenye dawa (kilichotiwa dawa) | |
| Repellent | dawa ya kufukuza mbu (repellent) | |
| Incubation period | kipindi cha kuatamia (incubation) | |
| Extrinsic incubation period (EIP) | kipindi cha kuatamia nje ya mwili (extrinsic incubation period, EIP) | acronym kept |
| Viraemic | mwenye virusi katika damu (viraemic) | |
| Asymptomatic / presymptomatic | bila dalili (asymptomatic) / bado hajaanza dalili (presymptomatic) | |
| Midgut / salivary glands | utumbo wa kati wa mbu / tezi za mate | |
| Break-bone fever | homa ya kuvunja mifupa (*break-bone fever*) | source's colloquial name |
| Preterm birth / low birth weight | kuzaliwa kabla ya wakati (njiti) / uzito mdogo wakati wa kuzaliwa | |
| Fetal distress | dhiki ya mtoto tumboni (fetal distress) | |
| Blood products / organ donation | bidhaa za damu / utoaji wa viungo | |
| Hospitalization | kulazwa hospitalini | |
| Global Arbovirus Initiative | Mpango wa Kimataifa wa Arbovirusi (Global Arbovirus Initiative) | programme name kept |
| Laboratory network / surveillance | mtandao wa maabara / ufuatiliaji | |
| Warning signs | dalili za onyo / dalili za hatari | |
| Serotype (DENV-1…4) | aina ya serotype (DENV-1…4) | Keep DENV labels in Latin |
| DENV (dengue virus) | DENV (virusi vya dengue) | Acronym kept |
| Paracetamol (acetaminophen) | parasetamoli (asetaminofeni) | medication — safety-critical |
| NSAIDs (ibuprofen, aspirin) | dawa za kuzuia uvimbe zisizo za steroidi / NSAIDs (ibuprofeni, aspirini) | **safety-critical — avoid** |
| DEET / Picaridin / IR3535 | DEET / picaridin / IR3535 | repellent names kept |
| Space spraying | kunyunyiza dawa angani | |
| Outbreak | mlipuko | |
| Blood transfusion / organ transplant | kuongezewa damu / upandikizaji wa viungo | |
| High fever 40 °C / 104 °F | homa kali 40 °C / 104 °F | **units preserved (both scales)** — §3 "Ishara na dalili" |
| 25–28 °C (ambient, EIP) | 25–28 °C | **units preserved** — §3 "Jinsi maambukizi yanavyoenea" |
| 100–400 million infections/year | maambukizi milioni 100 hadi 400 kwa mwaka | figure — ⚠️ reconcile with live source |
| 4–10 days / 2–7 days / 8–12 days / 1–2 weeks | siku 4–10 / siku 2–7 / siku 8–12 / wiki 1–2 | **numerals preserved** |

---

## 6. Agent self-check flags (UNCERTAIN — must be resolved before sign-off)

Per project policy (PLAN.md), unresolved flags **block** sign-off. Each must be marked `resolved`
(with the reviewer's adjudication) or `accepted-as-is` (with justification).

- `UNCERTAIN: Provenance/source | ambiguous-source | Drafted WITHOUT a live fetch of the WHO page (WebFetch not permitted this session). The English source-equivalent (§4) and all factual claims must be reconciled line-by-line against the live WHO fact sheet; record the page's publication/last-update date and retrieval date.`
- `UNCERTAIN: Provenance/license | ambiguous-source | WHO reuse terms for this SPECIFIC page are asserted, not verified (CC BY-NC-SA 3.0 IGO assumed). Confirm in writing, snapshot/hash the license text, and record on the allow-list BEFORE delivery. Do not ship if terms forbid translation/derivatives.`
- `UNCERTAIN: §2 disclaimer | term | The English WHO disclaimer is the standard CC BY-NC-SA 3.0 IGO wording; confirm it is the EXACT wording required for this source. The Swahili rendering of the disclaimer needs qualified-reviewer confirmation.`
- `UNCERTAIN: §3 Utambuzi, huduma na matibabu | negation | The medication guidance (paracetamol; AVOID NSAIDs/ibuprofen/aspirin) is a safety-critical NEGATION. Verify wording is unambiguous in Swahili. Second independent reviewer required.`
- `UNCERTAIN: §3 Warning signs | cultural | Confirm "tafuta huduma ya kitabibu mara moja" / "nenda kituo cha afya kilicho karibu zaidi" clearly directs to appropriate care-seeking in the distribution context.`
- `UNCERTAIN: §3/§5 terminology | term | Confirm MoH/partner-preferred Swahili terms, especially for "vector/vector control" (vekta vs. kisambazaji), "incubation period" (kuatamia vs. incubation), and the dengue disease name (homa ya dengue vs. dengi). Aedes aegypti/albopictus kept in Latin per glossary.`
- `UNCERTAIN: §3 Transmission | term | "siku 4–10" incubation, the 8–12 day EIP at 25–28 °C, daytime-biting behaviour, and the four serotypes reflect established WHO guidance but must be checked against the live source.`
- `UNCERTAIN: §3 Key facts | figure | The burden figures ("nusu ya watu duniani", "maambukizi milioni 100–400 kwa mwaka") are WHO's long-standing published estimates but are EXACTLY the kind of value that goes stale between fact-sheet revisions. Reconcile against the live source, or delete both figures — the guidance stands without them.`
- `UNCERTAIN: §3 Hatua za WHO | term | The "Global Arbovirus Initiative" name and the list of WHO response activities must be checked against the live source; render of the initiative name in Swahili needs reviewer confirmation (English name retained alongside).`
- `UNCERTAIN: §3 Utambuzi | term | "Visa vingi vyaweza kutunzwa nyumbani" must not be read as discouraging care-seeking. Confirm it reads alongside — never instead of — the warning-signs section. Safety-critical framing.`
- `UNCERTAIN: §3 Vaccination | term | Vaccine recommendations change and vary by country; kept deliberately general. Verify against current WHO/national guidance at delivery time.`

---

## 7. Reviewer handoff & sign-off (PENDING)

**Reviewer qualification required:** qualified Swahili-speaking reviewer with health-translation
competence; **independent of the drafter** (the person who ran the drafting agent may not be the
sole sign-off reviewer). Because this document contains **safety-critical dosage/negation and
"when to seek care" content**, a **second independent reviewer is mandatory** (PLAN.md), and
**back-translation QA is required** for the safety-critical passages.

**Checklist (reviewer to complete in PR):**
- [ ] Accuracy: Swahili faithfully conveys the (reconciled) WHO source; no added/dropped meaning.
- [ ] Medical terminology preserved and consistent with §5 glossary and MoH/partner usage.
- [ ] Safety-critical content correct: warning signs, "seek care immediately," paracetamol vs.
      avoid-NSAIDs — no negation/instruction errors.
- [ ] Numbers/units match the live source exactly (siku 4–10, 2–7, 8–12; wiki 1–2; 40 °C/104 °F;
      25–28 °C; maambukizi milioni 100–400; "nusu ya watu duniani").
- [ ] Section coverage complete against the live fact sheet (Key facts, Overview, Symptoms,
      Diagnosis & treatment, Transmission, Vaccination, Prevention & control, WHO response) — no
      source section silently dropped.
- [ ] Cultural appropriateness and readability for community health workers.
- [ ] All §6 `UNCERTAIN:` flags resolved or explicitly accepted-as-is.
- [ ] **License verified** (terms permit translation/derivatives) and snapshot/hash recorded.
- [ ] Attribution + **verbatim WHO translation disclaimer** present (EN + SW) and correct.
- [ ] Output license recorded as source-compatible (**CC BY-NC-SA 3.0 IGO**, not CC-BY).
- [ ] Provenance complete (source URL, version/date, retrieval date, license snapshot).

| Role | Name | COI declaration | Decision | Date |
|---|---|---|---|---|
| Drafter (agent) | Claude agent | n/a (not a sign-off) | Draft only | 2026-06-28 |
| Drafter (agent, revision) | Claude agent | n/a (not a sign-off) | Scope completed to all 8 source sections; live fetch attempted, unavailable | 2026-07-24 |
| Reviewer 1 (qualified, independent) | _________ | _________ | ☐ approve ☐ changes | ______ |
| Reviewer 2 (safety-critical, mandatory) | _________ | _________ | ☐ approve ☐ changes | ______ |
| License/compliance reviewer | _________ | _________ | ☐ verified | ______ |

> **Definition of cleared:** all acceptance criteria met **and** qualified-reviewer sign-off
> recorded **and** license/attribution/disclaimer verified **and** provenance complete. Until then,
> this document is a **delivered draft**, not field-ready material.

---

## 8. Provenance & license (machine-readable)

```yaml
deliverable: vit-dengue-prevention-swahili
type: translation
target_language: sw (Kiswahili / Swahili)
source:
  publisher: World Health Organization (WHO)
  title: "Dengue and severe dengue (fact sheet)"
  url: https://www.who.int/news-room/fact-sheets/detail/dengue-and-severe-dengue
  source_version_date: "TO CONFIRM at reconciliation (the page's 'fact sheet updated' date)"
  retrieval: "NOT fetched live this session — WebFetch not permitted; drafted from established WHO dengue guidance; reconciliation required"
license:
  name: "CC BY-NC-SA 3.0 IGO"
  url: https://creativecommons.org/licenses/by-nc-sa/3.0/igo/
  derivatives_translation_permitted: true
  commercial_use_permitted: false
  attribution_required: true
  share_alike: true
  mandatory_translation_disclaimer: true   # see WHO disclaimer (EN + SW) in §2
  verified: false   # desk-reviewed only; NOT confirmed against the live source
  allow_list_entry: "sources/allow-list.yaml#who-publications"
  allow_list_review_status: "provisional"   # hard gate requires "confirmed" before translation is cleared
  license_snapshot_sha256: null
  license_archive_url: null
output_license: "CC BY-NC-SA 3.0 IGO (source-compatible — NOT relicensed as CC-BY)"
attribution_string: "© World Health Organization. Adapted/translated from the fact sheet 'Dengue and severe dengue' under CC BY-NC-SA 3.0 IGO."
review:
  qualified_reviewer_signoff: false   # acceptance criterion NOT met
  second_independent_reviewer: required   # safety-critical content
  back_translation_qa: required           # safety-critical passages
  agent_flags_resolved: false
translator:
  agent: "Claude (Anthropic) — draft"
  human_reviewer: "TO BE SECURED"
notes: "Draft. Do not distribute until qualified sign-off and reconciliation against the live source."
```

---

### Acceptance-criteria summary

| Criterion | State |
|---|---|
| Full source guidance translated accurately | **Draft covers all eight source sections** (Key facts, Overview, Symptoms, Diagnosis & treatment, Transmission, Vaccination, Prevention & control, WHO response) — accuracy **must still be reconciled** against the live source |
| Medical terminology preserved | **Done** (see §5 glossary; Latin names, medications, acronyms, figures, and units kept in both scales) |
| Reviewed by a qualified Swahili-speaking reviewer (risk-tier: medium) | **NOT met** — awaiting sign-off (blocking prerequisite; second reviewer mandatory) |
| Source licence verified + attribution/disclaimer recorded (no CC-BY relicense) | **Partially met.** Recorded in full: CC BY-NC-SA 3.0 IGO, attribution string, and the WHO translation disclaimer (EN + SW); output **not** relicensed as CC-BY. **Not yet *verified*** — the allow-list entry `who-publications` is still `reviewStatus: provisional` (no live capture, `sha256`/`archiveUrl` null), so the project's hard gate is open. A live fetch was attempted during this revision and was again unavailable. |

*End of document — delivered draft pending qualified review.*
