## Geldigheid, historie en tijdreizen
### Inleiding

Binnen Samen Onder Handbereik (SOH) wordt informatie uitgewisseld tussen
organisaties die samenwerken binnen het domein Jeugd, Zorg en
Veiligheid. De informatie wordt onder meer beschikbaar gesteld via API's
en verwerkt in een Knowledge Graph. CloudEvents informeren deelnemers
over gebeurtenissen die voor hen relevant kunnen zijn.

Bij het werken met informatie die in de tijd kan wijzigen, is niet
alleen van belang wat op dit moment de geldende inhoud is, maar ook:

-   welke inhoud op een bepaald moment materieel van toepassing was;
-   welke inhoud op een bepaald moment formeel bekend was;
-   wanneer een wijziging in het bronsysteem beschikbaar kwam;
-   wanneer SOH die wijziging heeft verwerkt.

Deze pagina beschrijft de uitgangspunten voor het omgaan met geldigheid,
historie en tijdreizen binnen SOH. De uitwerking richt zich op Uitkomst
Overleg als concreet voorbeeld. De uitgangspunten zijn waar mogelijk
generiek toepasbaar op andere samenwerkfuncties. De concrete afspraken
over gegevensmodellering, API's en verwerking zijn opgenomen in de
bijbehorende specificaties.

### Begrippen en uitgangspunten

#### Materiële Historie

De **Materiële Historie** beschrijft vanaf welk moment bepaalde
informatie in de werkelijkheid of binnen het betreffende domein geldig
is.

Bij een Uitkomst Overleg gaat het om het moment vanaf wanneer een
bepaalde versie van de vastlegging als de geldende versie moet worden
beschouwd.

Een nieuwe versie krijgt een eigen beginmoment van geldigheid. Vanaf dat
moment vervangt deze versie de voorgaande versie.

#### Formele Historie

De **Formele Historie** beschrijft vanaf welk moment bepaalde informatie
formeel in een systeem bekend en beschikbaar is.

Voor SOH is het van belang om daarbij onderscheid te maken tussen twee
systemen:

1.  **Formele Historie in het bronsysteem:** vanaf welk moment een
    versie beschikbaar is via de Inzage-API van de organisatie die de
    Uitkomst Overleg beschikbaar stelt.
2.  **Formele Historie in de Knowledge Graph van SOH:** vanaf welk
    moment SOH de betreffende versie heeft verwerkt en in de Knowledge
    Graph heeft opgenomen.

Deze momenten hoeven niet samen te vallen. Een versie kan al via de
Inzage-API beschikbaar zijn, terwijl SOH de melding daarover nog niet
heeft verwerkt.

#### Twee tijdsdimensies

Materiële Historie en Formele Historie zijn twee verschillende
tijdsdimensies. Ze beantwoorden verschillende vragen:

| Tijdsdimensie | Centrale vraag |
|---|---|
| Materiële Historie | Wanneer was deze informatie geldig? |
| Formele Historie | Wanneer was deze informatie in het betreffende systeem bekend? |

Door beide tijdsdimensies vast te leggen, kan informatie vanuit
verschillende historische perspectieven worden geraadpleegd.

#### Geldigheid en beschikbaarheid van een resource

Voor iedere resource die via een Inzage-API wordt ontsloten, zijn vier
attribuutsoorten beschikbaar om de geldigheid en beschikbaarheid in de
tijd te beschrijven. De attribuutsoorten vormen twee samenhangende, maar
onafhankelijke paren:

| Attribuutsoort | Betekenis | Gebruik |
|---|---|---|
| `beginGeldigheid` | Het moment vanaf wanneer de informatie inhoudelijk geldig is. | Wanneer de inhoud vanaf een bepaald moment geldt. |
| `eindeGeldigheid` | Het moment waarop de inhoudelijke geldigheid eindigt. | Wanneer bekend is dat de geldigheid op een bepaald moment eindigt. |
| `beschikbaarVanaf` | Het moment vanaf wanneer de resource via de Inzage-API kan worden geraadpleegd. | Wanneer de resource vanaf een bepaald moment via de API beschikbaar is. |
| `beschikbaarTot` | Het moment waarop de beschikbaarheid van de resource via de Inzage-API eindigt. | Wanneer bekend is dat de resource vanaf een bepaald moment niet langer via de API kan worden geraadpleegd. |

De geldigheid beschrijft dus wanneer de informatie inhoudelijk van
toepassing is. De beschikbaarheid beschrijft wanneer de resource via de
Inzage-API kan worden geraadpleegd. Die perioden hoeven niet samen te
vallen. Informatie kan bijvoorbeeld met terugwerkende kracht geldig
worden, terwijl de resource pas later via de API beschikbaar komt. Ook
kan de beschikbaarheid eindigen terwijl de informatie inhoudelijk nog
geldig is.

De vier attribuutsoorten zijn in het informatiemodel beschikbaar, maar
hoeven niet in iedere situatie alle vier een waarde te hebben. Een
begin- of eindmoment wordt vastgelegd wanneer dat moment bekend en van
toepassing is. Het ontbreken van een eindmoment betekent dat er geen
eindmoment is vastgelegd; daaruit kan niet zonder meer worden afgeleid
dat de geldigheid of beschikbaarheid onbeperkt voortduurt.

De waarden van `beschikbaarVanaf` en `beschikbaarTot` hebben betrekking
op de beschikbaarheid via de Inzage-API. Ze beschrijven daarmee de
Formele Historie in het bronsysteem. Ze zeggen niet wanneer SOH de
resource heeft verwerkt of in de Knowledge Graph heeft opgenomen; dat
moment behoort tot de Formele Historie in de Knowledge Graph van SOH.

Deze attribuutsoorten beschrijven temporele kenmerken van de resource
zelf. Ze moeten worden onderscheiden van de historische perioden die
SOH bij het vastleggen en raadplegen van versies hanteert. Een eindmoment
van geldigheid of beschikbaarheid als attribuut van de resource is niet
automatisch hetzelfde als een eindmoment dat SOH uit de opeenvolging van
versies afleidt.

#### Versies en identiteit

Er wordt onderscheid gemaakt tussen:

-   de **Uitkomst Overleg** als stabiel herkenbaar informatieobject;
-   de verschillende **versies** waarin de inhoud van dat
    informatieobject is vastgelegd.

Iedere versie wordt als een afzonderlijke node in de Knowledge Graph
opgenomen. Elke node krijgt een eigen, unieke `@id`. Die `@id`
identificeert de specifieke versie, niet de Uitkomst Overleg als geheel.

De organisatie die een node als bronhouder aanlevert, kent aan die node
een UUIDv7 toe als `@id`, in de vorm `urn:uuid:<uuidv7>`. Bij een
herhaalde aanlevering van dezelfde node blijft deze `@id` ongewijzigd.
Een nieuwe versie krijgt juist een nieuwe `@id`. Als een node al door
een andere organisatie is aangeleverd en in SOH bekend is, gebruikt de
aanleverende organisatie de bestaande `@id` voor verwijzingen naar die
node. SOH neemt de aangeleverde `@id`-waarden over en genereert ze niet
opnieuw.

Daarnaast krijgt iedere versie een eigenschap
`soh:UitkomstOverleg.identifier`. Deze eigenschap identificeert de
overkoepelende Uitkomst Overleg en heeft daarom voor alle versies van
dezelfde Uitkomst Overleg dezelfde waarde.

De identiteit van de Uitkomst Overleg blijft zo gedurende de hele
levensloop gelijk, terwijl iedere versie afzonderlijk herkenbaar is.
Iedere versie heeft bovendien een eigen geldigheidsperiode en formele
beschikbaarheidsperiode.

De verschillende versienodes zijn dus afzonderlijke
`prov:Entity`-objecten, die door de gedeelde
`soh:UitkomstOverleg.identifier` bij dezelfde Uitkomst Overleg horen.
Er is voor deze oplossing geen afzonderlijke bovenliggende node nodig
die alleen de identiteit van de Uitkomst Overleg representeert.

Wanneer een nieuwe versie een revisie is van een eerdere versie, wordt
de PROV-relatie `prov:wasRevisionOf` gebruikt. De nieuwe versie verwijst
daarmee naar de eerdere versie die zij reviseert. `prov:wasRevisionOf`
is een specialisatie van `prov:wasDerivedFrom` en drukt de relatie tussen
opeenvolgende versies specifieker uit. De relatie vervangt niet de
gedeelde identifier en legt op zichzelf ook niet vast vanaf wanneer een
versie geldig of formeel beschikbaar is.

### Levensloop van een Uitkomst Overleg

Bij het beschikbaar komen van een nieuwe versie worden drie momenten
onderscheiden.

-   **t0 -- Beschikbaar in het bronsysteem:** de nieuwe versie is
    formeel geregistreerd en daadwerkelijk opvraagbaar via de
    Inzage-API.
-   **t1 -- Aanmaken van het CloudEvent:** het bronsysteem maakt het
    CloudEvent aan en publiceert dit om te melden dat een nieuwe versie
    beschikbaar is.
-   **t2 -- Verwerking door SOH:** SOH ontvangt en verwerkt het
    CloudEvent en neemt de nieuwe versie op in de Knowledge Graph.

Deze momenten hebben verschillende betekenissen.

#### t0 -- Beschikbaar in het bronsysteem

Op t0 wordt de nieuwe versie formeel beschikbaar in het bronsysteem.
Vanaf dat moment kan een deelnemer de versie via de Inzage-API opvragen.

Dit moment is het `beschikbaarVanaf`-moment van deze resource en vormt
het begin van de Formele Historie van deze versie in het bronsysteem.

De versie krijgt daarnaast een beginmoment van Materiële Historie. Dat
moment hoeft niet gelijk te zijn aan t0: het beschrijft wanneer de
inhoud materieel geldig is.

#### t1 -- Aanmaken en publiceren van het CloudEvent

Na het beschikbaar komen van de nieuwe versie maakt het bronsysteem een
CloudEvent aan. Dit event informeert de buitenwereld over het feit dat
een nieuwe versie beschikbaar is.

Het CloudEvent bevat niet de volledige inhoud van de Uitkomst Overleg.
Het bevat de informatie die nodig is om de gebeurtenis te herkennen en
de bijbehorende informatie via de Inzage-API op te vragen.

Het CloudEvents-attribuut `time` bevat het tijdstip waarop de
gebeurtenis in het bronsysteem is geregistreerd: t0.

Dit sluit aan bij de richtlijn uit het NL GOV CloudEvents-profiel dat
het tijdstip waarop de gebeurtenis is geregistreerd wordt gebruikt,
omdat dit in veel gevallen het enige eenduidig vast te stellen tijdstip
is.

Het tijdstip waarop het CloudEvent daadwerkelijk wordt samengesteld of
verzonden (t1) heeft een andere betekenis. Dat kan voor technische
monitoring en diagnose relevant zijn, maar is niet het tijdstip waarop
de versie formeel beschikbaar kwam.

#### t2 -- Verwerking door SOH

SOH ontvangt het CloudEvent en verwerkt de daarin opgenomen gegevens.
Op basis daarvan wordt de Knowledge Graph bijgewerkt. De gegevens over
de beschikbaar gestelde versie en de bijbehorende provenance worden in
de Knowledge Graph vastgelegd. De volledige inhoud van het Uitkomst
Overleg wordt niet in de Knowledge Graph opgenomen; deze blijft
beschikbaar via de Inzage-API van de organisatie die het Uitkomst
Overleg heeft vastgelegd.

Op t2 begint de Formele Historie van de betreffende gegevens in de
Knowledge Graph van SOH.

Het is daarom van belang dat SOH ook het eigen verwerkingstijdstip
registreert. Het CloudEvent-attribuut `time` kan daarvoor niet worden
gebruikt: dat bevat immers het registratiemoment in het bronsysteem.

#### Overzicht van de momenten

| Moment | Gebeurtenis | Betekenis |
|---|---|---|
| t0 | Nieuwe versie beschikbaar via de Inzage-API | `beschikbaarVanaf`; begin Formele Historie in het bronsysteem |
| t1 | CloudEvent aangemaakt en gepubliceerd | Melding van de beschikbaarheid |
| t2 | CloudEvent door SOH verwerkt; versie opgenomen in de Knowledge Graph | Begin Formele Historie in de Knowledge Graph |

De momenten t0, t1 en t2 kunnen dicht bij elkaar liggen, maar dat hoeft
niet. Met name tussen t1 en t2 kan enige tijd verstrijken.

### Nieuwe versie zonder terugwerkende kracht

Een organisatie stelt op 10 maart een Uitkomst Overleg beschikbaar. De
inhoud is vanaf dat moment materieel geldig.

Op 15 maart wordt een correctie aangebracht. De organisatie stelt een
nieuwe versie beschikbaar. Deze nieuwe versie vervangt de eerdere versie
vanaf 15 maart.

De tijdlijn ziet er als volgt uit:

| Datum | Gebeurtenis |
|---|---|
| 10 maart | Versie 1 wordt beschikbaar gesteld en is materieel geldig vanaf 10 maart |
| 15 maart | Versie 2 wordt beschikbaar gesteld en is materieel geldig vanaf 15 maart |

De Materiële Historie is daarmee:

| Periode | Geldige versie |
|---|---|
| Vanaf 10 maart tot 15 maart | Versie 1 |
| Vanaf 15 maart | Versie 2 |

De Formele Historie in het bronsysteem begint voor iedere versie op het
moment waarop die versie via de Inzage-API beschikbaar komt.

Wanneer de nieuwe versie ook in SOH is verwerkt, kan de Knowledge Graph
beide versies historisch beschikbaar houden.

### Versie al beschikbaar, maar nog niet verwerkt door SOH

Een organisatie stelt op 15 maart om 10:00 uur een nieuwe versie van een
Uitkomst Overleg beschikbaar via de Inzage-API.

Het CloudEvent wordt om 10:02 uur aangemaakt en gepubliceerd. SOH
ontvangt en verwerkt het event pas om 10:05 uur.

De tijdlijn is dan:

| Tijdstip | Gebeurtenis |
|---|---|
| 10:00 (t0) | Nieuwe versie beschikbaar via de Inzage-API |
| 10:02 (t1) | CloudEvent aangemaakt en gepubliceerd |
| 10:05 (t2) | SOH heeft het event verwerkt en de gegevens over de nieuwe versie in de Knowledge Graph opgenomen |

Dit heeft een belangrijk gevolg.

Een deelnemer die om 10:03 uur rechtstreeks de Inzage-API van het
bronsysteem raadpleegt, kan de nieuwe versie al ontvangen.

Een informatievraag aan de Queryfunctionaliteit van SOH kan op datzelfde
moment echter nog de oude versie opleveren. De nieuwe versie is immers
nog niet in de Knowledge Graph opgenomen.

Vanaf 10:05 uur kan de nieuwe versie ook via de Knowledge Graph worden
gevonden.

Dit is een vorm van tijdelijke inconsistentie tussen het bronsysteem en
de Knowledge Graph. Het is een gevolg van de asynchrone verwerking van
gebeurtenissen.

De formele beschikbaarheid in het bronsysteem en de formele
beschikbaarheid in de Knowledge Graph zijn dus verschillende zaken.
Deze moeten bij de beschrijving en raadpleging van historische
informatie afzonderlijk worden beschouwd.

### Tijdreizen en raadpleging

Wanneer zowel Materiële Historie als Formele Historie worden vastgelegd,
kan informatie vanuit verschillende historische perspectieven worden
geraadpleegd.

Daarvoor moet bij raadpleging onderscheid kunnen worden gemaakt tussen
twee peildata:

-   **Materiële peildatum:** het tijdstip waarvoor wordt gevraagd welke
    versie materieel geldig was.
-   **Formele peildatum:** het tijdstip waarvoor wordt gevraagd welke
    informatie formeel bekend was.

#### Combinatie van peildata

Door beide peildata te combineren, kan niet alleen worden vastgesteld
welke informatie op een bepaald moment materieel geldig was, maar ook
welke informatie op dat moment in een bepaald systeem formeel bekend
was.

Neem het volgende voorbeeld:

-   Op **12 november om 09:00 uur (t0)** wordt een nieuwe versie van een
    Uitkomst Overleg in het bronsysteem geregistreerd. De versie is
    vanaf dat moment beschikbaar via de Inzage-API en materieel geldig.
-   Op **12 november om 09:05 uur (t1)** publiceert het bronsysteem het
    CloudEvent.
-   SOH verwerkt het CloudEvent pas om **12 november om 10:00 uur
    (t2)**. Vanaf dat moment zijn de gegevens over de nieuwe versie
    opgenomen in de Knowledge Graph.

Een gebruiker raadpleegt de Queryfunctionaliteit van SOH op
**12 november om 09:30 uur**. De nieuwe versie is dan al beschikbaar
via de Inzage-API van het bronsysteem, maar is nog niet opgenomen in de
Knowledge Graph. De gebruiker kan de nieuwe versie op dat moment dus
nog niet via de Queryfunctionaliteit van SOH vinden.

Stel dat de gebruiker later wil reconstrueren wat hij op 12 november om
09:30 uur via SOH had kunnen vinden. Dan horen daar de volgende
peildata bij:

-   **Materiële peildatum:** 12 november, 09:30 uur.
-   **Formele peildatum:** 12 november, 09:30 uur.

De query geeft dan de stand van de Knowledge Graph weer zoals die op
dat moment bestond. De nieuwe versie is daarin nog niet opgenomen.

De gebruiker kan ook willen weten welke versie op datzelfde materiële
moment geldig was, uitgaande van de informatie die SOH op **20 november**
had verwerkt:

-   **Materiële peildatum:** 12 november, 09:30 uur.
-   **Formele peildatum:** 20 november.

In dat geval wordt de nieuwe versie wel gevonden. De materiële peildatum
is gelijk gebleven; alleen de formele peildatum is verschoven. Er is
geen sprake van terugwerkende kracht: de versie was immers al op
12 november om 09:00 uur beschikbaar en materieel geldig. Het verschil
ontstaat doordat SOH de gegevens over die versie pas later in de
Knowledge Graph heeft opgenomen.

Dit voorbeeld laat zien waarom de Formele Historie van het bronsysteem
en die van de Knowledge Graph afzonderlijk moeten worden beschouwd.

#### Toepassing op de Inzage-API

De Inzage-API biedt toegang tot de volledige inhoud van een Uitkomst
Overleg.

Een mogelijke uitwerking is om de Inzage-API te voorzien van twee
optionele peildatumparameters:

-   `materielePeildatum`
-   `formelePeildatum`

De eerste parameter bepaalt welke versie wordt geselecteerd op basis van
de Materiële Historie. De tweede parameter bepaalt welke informatie op
het opgegeven tijdstip formeel bekend was in het bronsysteem.

Als geen peildata worden opgegeven, kan de actuele toestand worden
geretourneerd.

De precieze API-afspraken, waaronder de omgang met ontbrekende
parameters en de betekenis van een peildatum in de toekomst, worden
uitgewerkt in de Inzage-API-specificatie.

#### Toepassing op de Queryfunctionaliteit

De Queryfunctionaliteit bevraagt de Knowledge Graph van SOH.

Daarom moet bij tijdreizen via de Queryfunctionaliteit rekening worden
gehouden met de Formele Historie zoals die in de Knowledge Graph is
vastgelegd. Een versie die wel in het bronsysteem beschikbaar is, maar
nog niet door SOH is verwerkt, kan immers nog niet in een queryresultaat
voorkomen.

Ook bij de Queryfunctionaliteit kan onderscheid worden gemaakt tussen
een Materiële peildatum en een Formele peildatum.

De formele peildatum heeft daar betrekking op de informatie die op dat
moment in de Knowledge Graph van SOH bekend was.

Dit betekent dat de betekenis van de formele peildatum afhankelijk is
van het systeem waarop de raadpleging betrekking heeft:

-   bij de Inzage-API: Formele Historie in het bronsysteem;
-   bij de Queryfunctionaliteit: Formele Historie in de Knowledge Graph
    van SOH.

### Gevolgen voor het informatiemodel en de provenance

De uitgangspunten voor historie en versies hebben gevolgen voor het
informatiemodel van SOH.

#### Uitkomst Overleg en versies

Iedere versie van een Uitkomst Overleg wordt als afzonderlijke
`prov:Entity`-node in de Knowledge Graph vastgelegd. De node heeft:

-   een eigen, unieke `@id`, die de specifieke versie identificeert;
-   de eigenschap `soh:UitkomstOverleg.identifier`, met de identifier
    van de overkoepelende Uitkomst Overleg; deze waarde is gelijk voor
    alle versies van hetzelfde Uitkomst Overleg;
-   een beginmoment van Materiële Historie;
-   een `beschikbaarVanaf`-moment, dat het begin van de Formele Historie
    in het bronsysteem markeert;
-   een beginmoment van Formele Historie in de Knowledge Graph van SOH;
-   overige metadata over de versie en de bijbehorende provenance.

De volledige inhoud van het Uitkomst Overleg wordt niet in de
Knowledge Graph opgenomen. Deze blijft beschikbaar via de Inzage-API
van de organisatie die het Uitkomst Overleg heeft vastgelegd.

Wanneer versie 2 een revisie is van versie 1, bevat de node van versie 2
een relatie `prov:wasRevisionOf` naar de node van versie 1. De richting
van de relatie is dus van de nieuwe versie naar de eerdere versie die zij
reviseert.

Een vereenvoudigd voorbeeld:

```json
{
  "@graph": [
    {
      "@id": "urn:uuid:0195f2a0-7b3c-7abc-8def-0123456789ab",
      "@type": ["prov:Entity", "soh:UitkomstOverleg"],
      "soh:UitkomstOverleg.identifier": "UO-2026-123",
      "soh:UitkomstOverleg.beginGeldigheid": "2026-03-10T00:00:00Z",
      "soh:UitkomstOverleg.beschikbaarVanaf": "2026-03-10T09:00:00Z",
      "soh:UitkomstOverleg.beginFormeleHistorieSOH": "2026-03-10T09:02:00Z"
    },
    {
      "@id": "urn:uuid:0195f2a0-7b3c-7abc-8def-0123456789ac",
      "@type": ["prov:Entity", "soh:UitkomstOverleg"],
      "soh:UitkomstOverleg.identifier": "UO-2026-123",
      "soh:UitkomstOverleg.beginGeldigheid": "2026-03-15T00:00:00Z",
      "soh:UitkomstOverleg.beschikbaarVanaf": "2026-03-15T10:00:00Z",
      "soh:UitkomstOverleg.beginFormeleHistorieSOH": "2026-03-15T10:05:00Z",
      "prov:wasRevisionOf": {
        "@id": "urn:uuid:0195f2a0-7b3c-7abc-8def-0123456789ab"
      }
    }
  ]
}
```

De identifiers en propertynamen in dit voorbeeld zijn illustratief.
De precieze naamgeving en de wijze waarop de tijdsperioden worden
vastgelegd, moeten aansluiten op het Knowledge graph-model.

De relatie `prov:wasRevisionOf` legt vast dat de nieuwe versie een
revisie is van de eerdere versie. De relatie zelf drukt niet uit dat de
nieuwe versie de eerdere versie volledig vervangt. Dat is een
afzonderlijk uitgangspunt voor de versiehantering binnen SOH: vanaf het
beginmoment van de Materiële Historie van de nieuwe versie vervangt deze
de eerdere versie volledig. Ook legt `prov:wasRevisionOf` niet vast
wanneer de nieuwe versie formeel beschikbaar kwam.

Bij de representatie van historische versies in de Knowledge Graph
worden in beginsel alleen beginmomenten vastgelegd. Het eindmoment van
een periode kan worden afgeleid uit het beginmoment van een opvolgende
versie wanneer de versies elkaar binnen de betreffende historische
dimensie eenduidig en zonder onderbreking opvolgen. Dit is alleen
mogelijk wanneer het begin van de opvolgende versie tevens het einde
van de periode van de voorgaande versie markeert. Als daarvan geen
sprake is, moet het eindmoment afzonderlijk worden vastgelegd.

**Voorbeeld 1 -- Opeenvolging laat afleiding toe**

Een Uitkomst Overleg heeft achtereenvolgens drie versies. Iedere nieuwe
versie vervangt de voorgaande versie volledig. We kijken uitsluitend
naar de Materiële Historie.

| Versie | Beginmoment Materiële Historie |
|---|---|
| Versie 1 | 10 maart |
| Versie 2 | 15 maart |
| Versie 3 | 20 maart |

De versies volgen elkaar eenduidig op en er is steeds één versie
materieel van toepassing. Het beginmoment van een opvolgende versie
markeert daardoor het einde van de voorgaande versie.

| Versie | Afgeleide periode Materiële Historie |
|---|---|
| Versie 1 | 10 maart tot 15 maart |
| Versie 2 | 15 maart tot 20 maart |
| Versie 3 | Vanaf 20 maart |

In deze situatie kan het eindmoment worden afgeleid uit het beginmoment
van de opvolgende versie.

**Voorbeeld 2 -- Opeenvolging laat afleiding niet toe**

Een herkenbaar voorbeeld is een maatregel die tijdelijk niet van kracht
is en later opnieuw ingaat. Stel dat een maatregel vanaf 10 maart van
kracht is, op 12 maart eindigt en op 20 maart opnieuw ingaat. De
onderbreking tussen beide perioden maakt duidelijk dat de tweede periode
geen directe voortzetting is van de eerste.

| Periode | Beginmoment Materiële Historie | Eindmoment Materiële Historie |
|---|---|---|
| Eerste periode | 10 maart | 12 maart |
| Tweede periode | 20 maart | Niet bekend |

Het beginmoment van de tweede periode kan hier niet worden gebruikt als
eindmoment van de eerste periode. Dat zou ten onrechte suggereren dat
de maatregel tot 20 maart van kracht was. Tussen 12 en 20 maart was de
maatregel immers niet van kracht. Het eindmoment van de eerste periode
moet daarom afzonderlijk worden vastgelegd.

De voorbeelden illustreren dat de afleiding wordt beoordeeld binnen de
betreffende historische dimensie. Hetzelfde uitgangspunt geldt
afzonderlijk voor de Materiële Historie, de Formele Historie in het
bronsysteem en de Formele Historie in de Knowledge Graph van SOH. De
opeenvolging in de ene historische dimensie bepaalt niet automatisch
de eindmomenten in een andere dimensie.

Wanneer een eindmoment op deze manier kan worden afgeleid, hoeft een
eerder opgenomen versienode niet te worden aangepast wanneer een
nieuwe versie wordt toegevoegd.


#### Provenance van beschikbaarstelling

De provenance-activiteit `BeschikbaarStellenUitkomstOverleg`
beschrijft de beschikbaarstelling van een Uitkomst Overleg.

Bij het werken met versies moet worden bepaald of deze activiteit
betrekking krijgt op:

-   de eerste beschikbaarstelling van het overkoepelende Uitkomst
    Overleg;
-   iedere afzonderlijke beschikbaar gestelde versie;
-   of beide, met een onderscheid in de modellering.

Daarbij moet ook duidelijk zijn dat het beschikbaar stellen van de
inhoud via de Inzage-API iets anders is dan het publiceren van een
CloudEvent dat die beschikbaarheid meldt.

Bij het beschikbaar stellen wordt de versie daadwerkelijk via de
Inzage-API opvraagbaar. Het CloudEvent bevat niet de inhoud van die
versie, maar meldt aan afnemers dat de versie beschikbaar is en bevat
de gegevens waarmee zij de versie via de Inzage-API kunnen opvragen.
Het CloudEvent is dus een kennisgeving van de beschikbaarstelling en
maakt de informatie niet zelf beschikbaar. De beschikbaarstelling kan
al hebben plaatsgevonden voordat het CloudEvent wordt gepubliceerd of
door SOH wordt verwerkt.

#### Provenance van verwerking door SOH

Naast de beschikbaarstellingsactiviteit in het bronsysteem legt SOH
vast wanneer een CloudEvent is verwerkt en wanneer de betreffende
informatie in de Knowledge Graph is opgenomen.

Daarvoor is een afzonderlijke registratie of provenance-activiteit
nodig.

De precieze modellering daarvan wordt uitgewerkt. Het uitgangspunt is
dat het verwerkingstijdstip in SOH niet wordt verward met het
registratietijdstip in het bronsysteem.

### Samenvatting van de uitgangspunten

De belangrijkste uitgangspunten voor het omgaan met geldigheid,
historie en tijdreizen binnen SOH zijn:

1.  SOH ondersteunt zowel Materiële Historie als Formele Historie.
2.  Deze twee tijdsdimensies worden als generieke uitgangspunten
    gehanteerd bij de samenwerkfuncties.
3.  Een informatieobject heeft een stabiele identiteit; wijzigingen in
    de inhoud leiden tot afzonderlijke versies.
4.  Iedere versie wordt als afzonderlijke node met een eigen UUIDv7
    als `@id` in de Knowledge Graph opgenomen. De organisatie die de
    node als bronhouder aanlevert, kent deze `@id` toe; SOH neemt de
    waarde over. Bij herhaalde aanlevering van dezelfde node blijft de
    `@id` gelijk. Voor een bestaande node van een andere organisatie
    wordt de al bekende `@id` hergebruikt. De samenwerkfunctie-
    specifieke identificatie-eigenschap heeft voor alle versies van
    hetzelfde informatieobject dezelfde waarde.
5.  Een nieuwe versie die een revisie is van een eerdere versie verwijst
    met `prov:wasRevisionOf` naar die eerdere versie. Deze PROV-relatie
    is specifieker dan `prov:wasDerivedFrom` en maakt duidelijk dat het
    om een revisierelatie gaat.
6.  Een nieuwe versie vervangt de eerdere versie volledig vanaf het
    beginmoment van de Materiële Historie van de nieuwe versie.
7.  Iedere versie heeft een eigen beginmoment van Materiële Historie,
    Formele Historie in het bronsysteem en Formele Historie in de
    Knowledge Graph van SOH.
8.  `beginGeldigheid` en `eindeGeldigheid` beschrijven de inhoudelijke
    geldigheid van de resource. `beschikbaarVanaf` en `beschikbaarTot`
    beschrijven de periode waarin de resource via de Inzage-API kan
    worden geraadpleegd. De perioden kunnen van elkaar verschillen.
9.  Het `beschikbaarVanaf`-moment is het moment waarop de versie
    daadwerkelijk via de Inzage-API beschikbaar komt.
10. Het CloudEvent-attribuut `time` bevat het registratietijdstip in het
    bronsysteem (t0), niet het tijdstip waarop het CloudEvent wordt
    aangemaakt of verzonden.
11. SOH registreert afzonderlijk het moment waarop het CloudEvent is
    verwerkt en de informatie in de Knowledge Graph is opgenomen (t2).
12. De Inzage-API kan raadpleging ondersteunen op basis van zowel een
    Materiële als een Formele peildatum.
13. De Queryfunctionaliteit houdt rekening met de Formele Historie zoals
    die in de Knowledge Graph van SOH is vastgelegd.
14. Het beschikbaar stellen van informatie via de Inzage-API en het
    bekendmaken van die beschikbaarheid via een CloudEvent zijn twee
    verschillende gebeurtenissen. De informatie is via de API
    opvraagbaar; het CloudEvent meldt die beschikbaarheid en bevat de
    gegevens om de informatie op te vragen.
15. Bij de representatie van historische versies in de Knowledge
    Graph worden in beginsel alleen beginmomenten vastgelegd.
    Eindmomenten kunnen uit het beginmoment van een opvolgende versie
    worden afgeleid wanneer de versies elkaar binnen de betreffende
    historische dimensie eenduidig en zonder onderbreking opvolgen.
    Expliciete eindmomenten die zelfstandige gegevens in het
    informatiemodel zijn, behouden hun eigen betekenis.
