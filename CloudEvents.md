# Toepassing van de CloudEvents-standaard

## Inleiding

Binnen *Samen Onder Handbereik* worden gebeurtenissen uitgewisseld
conform de internationale standaard CloudEvents van de Cloud Native
Computing Foundation (CNCF). Voor de Nederlandse overheidscontext
sluit SOH daarbij aan op het **NL GOV profile for CloudEvents 1.1**,
dat door Logius wordt beheerd. Het NL GOV-profiel bevat aanvullende
Nederlandse afspraken en eisen voor het gebruik van CloudEvents en
bouwt voort op de internationale CloudEvents-specificatie.

De definitieve versie van het NL GOV profile for CloudEvents 1.1 is
gepubliceerd op 17 maart 2026. De [specificatie van het NL GOV
profile for CloudEvents 1.1](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/)
is leidend voor de toepassing van het profiel binnen SOH.

Een CloudEvent beschrijft een gebeurtenis die binnen een
samenwerkfunctie heeft plaatsgevonden. Het CloudEvent bevat de
informatie die nodig is om de gebeurtenis te identificeren, te verwerken
en te relateren aan de betreffende samenwerkfunctie.

Het CloudEvent bevat niet de inhoudelijke gegevens waarop de gebeurtenis
betrekking heeft. De betekenis van de gebeurtenis, het betrokken object
en de inhoud van de bijbehorende gegevens worden bepaald door de
betreffende samenwerkfunctie.

Binnen *Samen Onder Handbereik* wordt het attribuut `id` van een
CloudEvent gebruikt als unieke identificatie van het CloudEvent. Het
CloudEvent `id` is niet de identificatie van een asynchrone interactie.

Een CloudEvent bestaat uit:

1.  Context-attributen

    Gestandaardiseerde metadata-attributen die informatie geven over de
    gebeurtenis, zoals de bron, het type gebeurtenis en het tijdstip
    waarop de gebeurtenis heeft plaatsgevonden.

2.  `data`

    De gegevens die bij de gebeurtenis horen. De structuur en betekenis
    hiervan worden bepaald door de betreffende samenwerkfunctie.

Een CloudEvent heeft in hoofdlijnen de volgende structuur:

``` json
{
  "specversion": "1.0",
  "id": "018f0f2a-7b3c-7def-8c4a-2f9d6b1e5a70",
  "source": "urn:nld:oin:<oin>:systeem:<systeemnaam>",
  "type": "nl.jzv.<samenwerkfunctie>.<gebeurtenis>",
  "time": "2026-03-03T10:15:30Z",
  "datacontenttype": "application/ld+json",
  "dataschema": "<schema-identificatie>",
  "subject": "<identifier>",
  "data": {}
}
```

Dit voorbeeld laat de generieke structuur van een CloudEvent zien. De
concrete invulling van de attributen `type`, `subject`, `dataschema` en
`data` wordt vastgesteld binnen de specificatie van de betreffende
samenwerkfunctie.

De afspraken in dit hoofdstuk hebben betrekking op het generieke gebruik
van CloudEvents.

# Vulling van context-attributen

## `specversion`

### Doel

Geeft aan welke versie van de CloudEvents-specificatie wordt gebruikt.

### Afspraken

-   De waarde is altijd `1.0`.
-   De waarde wordt opgenomen in ieder CloudEvent.

## `id`

### Doel

Identificeert het CloudEvent.

### Afspraken

-   Het attribuut `id` identificeert het CloudEvent waarin een
    gebeurtenis wordt beschreven.
-   Het attribuut `id` wordt gegenereerd door de producerende partij.
-   De waarde is uniek binnen de context waarin de producer CloudEvents
    uitgeeft.
-   Voor het attribuut `id` wordt binnen SOH UUIDv7 gebruikt.
-   De waarde wordt opgenomen als UUID-string, zonder het prefix
    `urn:uuid:`. Dit prefix wordt binnen SOH gebruikt voor de JSON-LD-`@id`
    van graph-nodes en wordt niet toegepast op `CloudEvent.id`.
-   Een eenmaal gebruikt `id` wordt niet opnieuw gebruikt, ook niet
    wanneer een CloudEvent opnieuw wordt aangeboden.

## `source`

### Doel

Identificeert de bron die het CloudEvent heeft geproduceerd.

### Afspraken

-   De waarde identificeert de producerende organisatie of applicatie.
-   De waarde wordt vastgelegd als URI.
-   De URI hoeft niet resolvable te zijn.
-   Voor een overheidsorganisatie wordt het Organisatie-identificatienummer
    (OIN) gebruikt.
-   Voor een niet-overheidsorganisatie wordt het KVK-nummer gebruikt.

Voorbeeldstructuur voor een overheidsorganisatie:

    urn:nld:oin:<oin>:systeem:<systeemnaam>

Voorbeeldstructuur voor een niet-overheidsorganisatie:

    urn:nld:kvknr:<kvk-nummer>:systeem:<systeemnaam>

De `source` verandert niet per gebeurtenis, maar is gekoppeld aan de
producerende bron.

## Herlevering en idempotente verwerking

Bij het aanbieden en verwerken van CloudEvents kan het voorkomen dat
hetzelfde CloudEvent meer dan één keer wordt aangeboden. Een herlevering
kan bijvoorbeeld plaatsvinden wanneer de verzender geen bevestiging
ontvangt en daardoor niet kan vaststellen of de eerdere aanbieding de
ontvanger heeft bereikt of is verwerkt. Ook een tijdelijke storing of
onbereikbaarheid van de ontvangende voorziening kan aanleiding zijn om
de aanbieding later opnieuw te proberen. De eerste aanbieding kan in
zo'n geval al zijn verwerkt, ook als de verzender daarvan geen bevestiging
heeft ontvangen.

Om te voorkomen dat een dergelijke herlevering leidt tot herhaalde
bedrijfsacties, kan de ontvanger reeds verwerkte CloudEvents herkennen.

Binnen SOH wordt hiervoor uitgegaan van de combinatie van de attributen
`source` en `id`.

### Afspraken

- De ontvanger controleert bij ontvangst of de combinatie van `source`
  en `id` al eerder is verwerkt.
- Als deze combinatie al is verwerkt, wordt de aanbieding als duplicaat
  behandeld en wordt dezelfde bedrijfsactie niet opnieuw uitgevoerd.
- Bij een herlevering gebruikt de verzender dezelfde waarden voor
  `source` en `id` als bij de oorspronkelijke aanbieding.
- Voor een nieuwe gebeurtenis wordt een nieuw `id` gebruikt.
- Voor deze controle is geen vergelijking van de overige CloudEvent-
  attributen of van `data` vereist. Er wordt evenmin een hash van het
  CloudEvent of van `data` gebruikt om duplicaten te herkennen.

Deze afspraken leggen alleen vast hoe duplicaten op basis van de
gebeurtenisidentificatie worden herkend. Ze doen geen uitspraak over het
detecteren van afwijkende inhoud bij een herhaald aangeboden CloudEvent.

## `type`

### Doel

Geeft het type gebeurtenis aan.

### Afspraken

-   Het attribuut beschrijft wat er functioneel is gebeurd.
-   Het attribuut beschrijft niet de technische verwerking van de
    gebeurtenis.
-   De toegestane waarden worden vastgesteld per samenwerkfunctie.
-   Het NL GOV Profile voor CloudEvents schrijft voor dat voor `type`
    Reverse Domain Name Notation wordt gebruikt.
-   Bij de invulling daarvan geeft het NL GOV Profile de voorkeur aan een
    aanduiding van een gegevensbron, domein of wet/regel. Deze aanduiding
    hoeft daarbij niet noodzakelijk overeen te komen met een daadwerkelijk
    geregistreerde DNS-domeinnaam.
-   Vanuit deze uitgangspunten wordt binnen SOH gekozen voor het prefix
    `nl.jzv`.
-   `JZV` staat voor *Jeugd, Zorg en Veiligheid* en wordt gebruikt als
    inhoudelijke aanduiding van het domein waarop de samenwerking betrekking
    heeft. Het is daarmee een domeinaanduiding en geen verwijzing naar de naam
    van het SOH-initiatief of naar één specifieke producerende organisatie.
-   `Samen Onder Handbereik` is de naam van het initiatief en beschrijft de
    samenwerking als geheel, maar is geen inhoudelijke domeinaanduiding.
    Daarom wordt `nl.samenonderhandbereik` niet als prefix gebruikt.
-   Naamgeving volgt het patroon:

        nl.jzv.<samenwerkfunctie>.<gebeurtenis>

-   Er wordt gebruikgemaakt van lower-case en puntnotatie.
-   Versienummers worden niet opgenomen in `type`.

Een voorbeeld van een concreet eventtype is:

        nl.jzv.uitwisselen-uitkomst-overleg.uitkomst-beschikbaar-gesteld

## `time`

### Doel

Geeft het tijdstip aan waarop de gebeurtenis waarover het CloudEvent
rapporteert, heeft plaatsgevonden.

### Afspraken

-   De producer vult het attribuut.
-   Het formaat is RFC 3339 (een profiel van ISO 8601).
-   De waarde wordt vastgelegd in UTC.
-   De waarde representeert het tijdstip waarop de gerapporteerde gebeurtenis
    heeft plaatsgevonden. Dit is niet noodzakelijk het tijdstip waarop het
    CloudEvent is aangemaakt of verzonden.
-   Wanneer de gebeurtenis betrekking heeft op een vastlegging of registratie,
    kan het registratiemoment het eenduidig vast te stellen tijdstip van de
    gebeurtenis zijn. In dat geval wordt dat registratiemoment in `time`
    opgenomen.
-   De samenwerkfunctie-specificatie bepaalt wat de gerapporteerde gebeurtenis
    inhoudt en welk tijdstip daarvoor als gebeurtenistijdstip geldt.

Bij de gebeurtenis *UitkomstOverleg beschikbaar gesteld* is de gebeurtenis
het beschikbaar komen van de vastgelegde UitkomstOverleg voor inzage via de
Inzage-API. Het tijdstip waarop de UitkomstOverleg wordt geregistreerd, is
het moment waarop deze beschikbaar komt. Dat registratiemoment wordt daarom
opgenomen in `time`. Hetzelfde moment wordt in de samenwerkfunctie-specifieke
PROV-graaf vastgelegd als het tijdstip van de beschikbaarstellingsactiviteit
(`soh:BeschikbaarStellenUitkomstOverleg.tijdstip`) en als het begin van de
beschikbaarheid via de Inzage-API (`soh:UitkomstOverleg.beschikbaarVanaf`).
Deze eigenschappen beschrijven hetzelfde tijdstip vanuit verschillende
semantische perspectieven.

## `datacontenttype`

### Doel

Geeft het formaat van de inhoud van `data` aan.

### Afspraken

De waarde wordt bepaald door de gebruikte representatie van de payload.

Voor JSON-LD wordt bijvoorbeeld gebruikt:

    application/ld+json

## `dataschema`

### Doel

Verwijst naar de beschrijving van de structuur en betekenis van de
payload.

### Afspraken

-   Het attribuut verwijst naar de technische beschrijving van de inhoud
    van `data`.
-   De concrete invulling wordt bepaald per samenwerkfunctie.
-   Voor JSON- of JSON-LD-payloads kan hiervoor een JSON Schema worden
    gebruikt.
-   Een JSON Schema beschrijft de JSON-structuur en kan ook profielafspraken
    vastleggen, zoals verplichte eigenschappen en toegestane datatypen.
-   Een JSON Schema valideert daarmee niet automatisch de volledige
    betekenisvolle samenhang van een JSON-LD-graaf.
-   Voor een PROV-JSON-LD-payload wordt binnen SOH het
    [PROV-JSON-LD JSON Schema](jsonschema/prov-jsonld.schema.json)
    gebruikt voor structurele validatie.
-   Aanvullende validatie van de betekenisvolle samenhang binnen de
    provenance-graaf, bijvoorbeeld met SHACL, kan in een later stadium
    worden toegevoegd. Hiermee kan bijvoorbeeld worden gecontroleerd of
    activiteiten, entiteiten en actoren op de juiste wijze met elkaar zijn
    verbonden.

Het JSON Schema is als zelfstandig bestand opgenomen in de repository,
zodat het rechtstreeks door validatietools en applicaties kan worden
gebruikt.

## `subject`

### Doel

Geeft het primaire object aan waarop de gebeurtenis betrekking heeft.

### Afspraken

-   Het attribuut wordt gebruikt wanneer de gebeurtenis betrekking heeft
    op een specifiek object binnen de bron.
-   De waarde identificeert niet het CloudEvent zelf, maar het primaire
    object waarop de gebeurtenis betrekking heeft.
-   Een gebeurtenis kan betrekking hebben op meerdere objecten. De
    samenwerkfunctie bepaalt welk object als `subject` wordt aangewezen
    en hoe dit object wordt geïdentificeerd.
-   De waarde sluit aan bij de identifierstrategie van het betreffende
    domeinobject.

# Het attribuut `data`

Het attribuut `data` bevat de gegevens die nodig zijn om de gebeurtenis
te interpreteren en te verwerken.

De exacte structuur en betekenis van `data` worden vastgesteld per
samenwerkfunctie.

Binnen *Samen Onder Handbereik* kan `data` onder andere worden gebruikt
voor:

-   gegevens die de gebeurtenis nader beschrijven;
-   verwijzingen naar objecten waarop de gebeurtenis betrekking heeft;
-   provenance-informatie die nodig is voor het vastleggen van de
    herkomst of het gebruik van gegevens.

Een samenwerkfunctie bepaalt welke gegevens in `data` worden opgenomen.
Inhoudelijke gegevens van domeinobjecten worden alleen opgenomen wanneer
deze nodig zijn voor de betreffende gebeurtenis.

Een samenwerkfunctie kan `data` gebruiken voor een specifieke
representatie van de gebeurtenis, zoals een PROV-JSONLD-graaf.

Wanneer `data` een PROV-JSON-LD-graaf bevat, heeft iedere node in die
graaf een eigen JSON-LD-`@id`. Binnen SOH wordt daarvoor een UUIDv7
gebruikt als `urn:uuid:`-URI. Deze node-identificatie is niet gelijk
aan het `id` van het omhullende CloudEvent. De generieke afspraken
voor node-identificaties zijn beschreven in het [Knowledge
graph-model](KnowledgeGraphModel.md#identificatie-van-nodes).

# Relatie tussen generieke afspraken en samenwerkfuncties

De generieke CloudEvents-afspraken bepalen:

-   de structuur van het CloudEvent;
-   de betekenis van standaard context-attributen;
-   de wijze waarop gebeurtenissen technisch worden beschreven.

De samenwerkfunctie bepaalt:

-   welke gebeurtenistypen beschikbaar zijn;
-   welke betekenis een gebeurtenis heeft;
-   welk object als `subject` wordt gebruikt;
-   welke gegevens in `data` worden opgenomen.

# Relatie met asynchrone verwerking

Het aanbieden en verwerken van CloudEvents verloopt volgens het generieke
patroon voor asynchrone interacties.

Een aanbieder levert een CloudEvent aan via de CloudEvent API. Na acceptatie
vindt de verwerking asynchroon plaats. Het attribuut `id` van het CloudEvent
identificeert het CloudEvent zelf en niet de asynchrone interactie die door
het aanbieden van dit CloudEvent ontstaat.

De voorziening die verantwoordelijk is voor de verwerking kent aan de
asynchrone interactie een afzonderlijk `interactieId` toe. Met dit
`interactieId` kan de aanbieder de interactieresource opvragen via
`GET /interacties/{interactieId}`. Deze resource bevat onder meer de actuele
verwerkingsstatus.

# Samenhang met API's

CloudEvents maken onderdeel uit van een breder patroon waarin verschillende
API-functies worden onderscheiden.

De generieke API-functies zijn:

-   de CloudEvent API voor het aanbieden van CloudEvents;
-   de interactieresource voor het opvragen van een interactie en de actuele
    verwerkingsstatus;
-   de resultaatresource voor het opvragen van een inhoudelijk resultaat,
    wanneer de interactie een resultaat oplevert.

De interactie- en resultaatfuncties zijn endpoints binnen de generieke
Asynchrone Interactie API; ze vormen geen afzonderlijke status- of
resultaat-API's.

Daarnaast kunnen samenwerkfuncties specifieke API's definiëren, zoals een
Inzage-API. Ook kunnen zij queryfunctionaliteit bieden voor het stellen van
informatievragen.

## Relatie met samenwerkfunctie-specificaties

De generieke CloudEvents-afspraken beschrijven de structuur en betekenis
van de standaard CloudEvent-attributen.

De samenwerkfunctie bepaalt:

-   welke gebeurtenissen worden uitgewisseld;
-   welk object als `subject` wordt gebruikt;
-   hoe het attribuut `data` inhoudelijk wordt ingevuld.
