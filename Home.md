Jump to
Confluence navigation
Side navigation
Page
This page was in the background for too long and may not have fully loaded. Try to refresh the page

Home

Recent

Spaces

People

Apps
Templates

Create
Search

2



Quickstart

TP-INFO
SPACE SHORTCUTS


TP-INFO
tpinfo dokumentation
Software Architecture Document






Share


backend - TPDB och TPDB-API
Created by Lars Erik Röjerås
Last updated yesterday at 11:43 AM11 min read1 person viewed1 person viewed
 

Översikt
Informationshantering
Databasschema
TakPlattform
MetaPlattformHsaId
TakServiceComponent 
TakLogicalAddress 
TakServiceContract 
TakServiceDomain
TakCallAuthorization 
TakRouting 
TakRivtaProfile 
TakIntegration
StatDataTable
MetaSynonym
MetaVersion
Vyerna 
Databasuppdatering
tpdbupdate.php - inläsning från TAK-ap
tpdbupdate.php - inläsning av statistikinformation
loadSynonyms.php
Integrationer
Backend internt REST-API
dates
plattforms
components
contracts
domains
logicalAddress
plattformChains
counters
statPlattforms
version
integrations
TAK-api
Statistikinformation
Filformat
Regelverk
Leverans av statistikfil
Översikt
Den information som hanteras och visas i användargränssnitten lagras i en relationsdatabas. Ursprungligen utvecklades logiken i en MySQL. I produktion används dock MariaDB, och även Amazon Aurora har använts under utveckling och test. De två senare är kompatibla med MySQL. 
Förutom databasen finns ett antal PHP-script för att accessa och uppdatera databasinformationen.

Följande runtimte-relaterade filer ingår i backend-paketet:

leolib.php

leolib_sql.php

tpdbapi.php

tpdbupdate.php

mkstathistory.php

loadsynonyms.php

README.md

LICENSE

versionInfo.json

tpdbapi.php definierar det REST-api som frontend (Software Architecture Document#tpdbapi.js) använder för att hämta information. Programmet består till största delen av SQL SELECT-satser för att hämta ut information ur databasen. Datat returneras i JSON-format till frontend. 

tpdbupdate.php uppdaterar databasen med ny och förändrad information. Det hämtar TAK-information via Ineras TAK-api, samt statistikdata från lokala filer, och för in det i databasen. Det genererar också fram och sparar information om alla integrationer, dvs koppling från tjänstekonsument till tjänsteproducent via en eller flera tjänsteplattformar. Programmet körs dygnsvis.

loadsynonyms.php uppdaterar en tabell med synonymer för tjänstekontrakt och system. Det används fn i statistik-vyn. Programmet körs manuellt vid behov. 

mkstathistory.php läser ut statistikinformation och lägger på fil. 

leolib.php och leolib_sql.php innehåller funktioner som används av övriga PHP-script.

README.md är en README-fil med information om hur man exekverar backend. 

LICENSE innehåller licensinformation för TPINFO.  Denna fil återfinns också i källkodsbiblioteket för frontend.

versionInfo.json genereras i samband med att man skapar en ny docker-image med information om version (git tag) samt branch och datum. 

Informationshantering
Databasschema
Databasen består idag av 13 tabeller och tre vyer. 11 av tabellerna används för att spara information från de anslutna TAK-arna. Schemat stödjer historiskt data vilket gör det möjligt att läsa ut information som visar hur en TAK var beskaffad ett specifikt datum. 
En tabell lagrar synonymer, och en tabell är dedikerad till att lagra grunddata för statistik. Den senare är förberedd för att spara antal anrop per dygn samt genomsnittlig svarstid per dygn. 
Vyerna används enbart i samband med att databasen uppdateras från TAK-api. De samverkar till att extrahera information om integrationer (som kan vara över flera tjänsteplattformar). Resultatet lagras i en tabell som sedan används av vyerna. På detta sätt erhålls kortare svarstider än att nyttja vyerna direkt. 
Databasschemat ser ut som: 


 

 


Varje tabell och vy) har ett prefix som visar dess roll i informationshanteringen.

Tak - lagrar information från TAK-arna

Meta - innehåller konfigurationsinformation som endast undantagsvis förändras, och i så fall sker det manuellt

Stat - innehåller statistikunderlag

View - en vy

 

TakPlattform
Innehåller en rad per tjänsteplattform/TAK som hanteras. Förutom namn sparas även tidpunkt för senaste uppdatering samt prioritetsordning vad gäller hur mycket man skall lita på de beskrivande texterna som finns. 

MetaPlattformHsaId
Information som kopplar ett HSA-id till en tjänsteplattform. Det gäller de HSA-id som tjänsteplattformen visar när den uppträder som tjänstekonsument och/eller tjänsteproducent. Även information om vilket nätverk som detta HSA-id används på lagras. 

TakServiceComponent 
Lagrar HSA-id och beskrivande text för tjänstekomponenter (tjänstekonsumenter och tjänsteproducenter). Beskrivningen är alltid den senaste som återfinns för detta objekt i den tak med högst prioritet (enligt TakPlattform). 

TakLogicalAddress 
Lagrar logisk adress och dess beskrivning. Beskrivningen är alltid den senaste som återfinns för detta objekt i den tak med högst prioritet (enligt TakPlattform). TakServiceDomain 

Det tekniska domännamnet. Det är en subset av namnrymnden för tjänstekontrakten. 

TakServiceContract 
Tjänstekontraktets namnrymnd, namn och majorversion. Dessutom en referens till aktuell tjänstedomän i TakServiceDomain. 

TakServiceDomain
En lista av domäner i form av deras namnrymd. 

TakCallAuthorization 
Här lagras information om anropsbehörigheter. Det är en "kopplingstabell" som definierar en behörighet genom att via främmande nycklar referera en tjänstekonsument (tjänstekomponent), en logisk adress och ett tjänstekontrakt. En anropsbehörighet hör dessutom till en specifik tjänsteplattform, också definierat via en främmande nyckel. 
Denna tabell definierar även historik. En anropsbehörighet existerar under en specifik tidsperiod. Fältet dateEffective innehåller det första datum som behörigheten existerar, och dateEnd den sista. 

TakRouting 
Här lagras information om vägval. Det är en "kopplingstabell" som definierar ett vägval genom att via främmande nycklar referera en tjänsteproducent (tjänstekomponent), en logisk adress och ett tjänstekontrakt. Ett vägval hör dessutom till en specifik tjänsteplattform, också definierat via en främmande nyckel. Till varje vägval är också kopplat en URL och en RIVTA-profil. 
Denna tabell definierar även historik. En anropsbehörighet existerar under en specifik tidsperiod. Fältet dateEffective innehåller det första datum som behörigheten existerar, och dateEnd den sista. 

TakRivtaProfile 
Kopplar en RIVTA-profil till ett vägval. 
Denna tabell innehåller historik. 

TakIntegration
I denna tabell definieras de faktiskt integrationerna, dvs koppling mellan tjänstekonsument och tjänsteproducent via en eller flera tjänsteplattformar. Denna information tillhandahålls inte av TAK-api. Istället genereras det upp i samband med den dygnsvisa uppdateringen av tabellerna ovan. Tabellen byggs upp av främmande nycklar mot upp till tre tjänsteplattformar (första, mitten, sista i en kedja), logisk adress, tjänstekontrakt, tjänstedomän, tjänstekonsument och tjänsteproducent. Dessutom har varje integration ett start- och ett slutdatum. 
Denna information skulle i princip kunna selekteras dynamiskt. Det finns två huvudsakliga skäl till denna tabell:

Prestanda blir bättre när integrationerna för-genereras på detta sätt.

Integrationerna får ett unikt id i databasen. Detta id är konstant över tid. Det används som främmande nyckel i tabellen 

StatData. 

StatDataTable
Denna tabell innehåller en rad per TakIntegration och kalenderdag. I tabellen lagras antal anrop för denna integration aktuell dag (vilket kan vara ett genomsnitt av antal anrop per dag). Dessutom finns ett fält för genomsnittlig svarstid (som ännu inte används). 
Det existerar bara rader för de integrationer där vi har tillgång till statistikinformation. I dagsläget (2018-01-19) gäller det för SLL-RTP-Prod från och med 2017-07-31. 

MetaSynonym
Här lagras synonymer. I dagsläget finns sådana för tjänstekontrakt och tjänstekomponenter (tjänstekonsumenter och -produceter). 

MetaVersion
Innehåller aktuell version och senaste driftsättningsdatum av TPDB.

Vyerna 
Vyerna söker fram (definierar) integrationer. En integration är i grunden en koppling av en anropsbehörighet och ett vägval som har samma tjänstekontrakt och logisk adress i samma TAK och existerar vid samma tidpunkt. Om en integration pekar ut en annan tjänsteplattform som tjänsteproducent, och dess TAK refererar till den första tjänsteplattformen som tjänstekonsument, så hittar vi en integration över två plattformar. 

Databasuppdatering
All uppdatering av databasen sker via PHP-scripten tpdbupdate.php och loadSynonyms.php. 

tpdbupdate.php - inläsning från TAK-ap
Detta script körs dygnsvis via ett cronjobb. Det gör två anrop mot TAK-api och hämtar samtliga cooperations och serviceProductions. 
En cooperation motsvarar en anropsbehörighet i en av TAK-arna. Den innehåller all information som behövs även för de ingående delkomponenterna; logisk adress, tjänstekonsument, tjänstekontrakt och vilken TAK det gäller. 
[{ "id": 0, "serviceConsumer": { "id": 0, "hsaId": "string", "description": "string" }, "logicalAdress": { "id":0, "logicalAddress": "string", "description": "string" }, "serviceContract": { "id": 0, "name": "string","namespace": "string", "major": "string", "minor": "string" }, "connectionPoint": { "id": 0, "platform":"string", "environment": "string", "snapshotTime": "string" }}] 

Utifrån detta data uppdateras (vid behov) respektive tabell i databasen. 
En serviceProduction motsvarar ett vägval. Det innehåller också komplett information för de ingående datamängderna: 
[{ "id": 0, "physicalAddress": "string", "rivtaProfile": "string", "serviceProducer": { "id": 0, "hsaId":"string", "description": "string" }, "logicalAdress": { "id": 0, "logicalAddress": "string", "description":"string" }, "serviceContract": { "id": 0, "name": "string" "namespace": "string", "major": "string","minor": "string" }, "connectionPoint": { "id": 0, "platform": "string", "environment": "string","snapshotTime": "string" }}] 

Utifrån denna information uppdateras tabeller för de ingående datamängderna (logisk adress, tjänstekomponent, tjänstekontrakt) samt vägvalstabellen, url-tabell och tabellen med RIVTA-profiler. 
Det faktum att cooperations och serviceProductions innehåller komplett information gör att övriga API-anrop mot TAK-api inte är nödvändiga. 
När grunddatatabellerna är uppdaterade enligt ovan sker en uppdatering av TakIntegration-tabellen. Indata till operationen är vyn ViewIntegrationsMulti.sql. Datat införs i TakIntegration, och datumfälten uppdateras. Ett slutdatum identifieras genom att en integration i TakIntegration inte längre genereras från vyn. Här är det också viktigt att inte förändra id-fältet för befintliga integrationer, eftersom tabellen StatData använder det som främmande nyckel. 

Det sista steget i uppdateringen är att statistikdata läses in och lagras i StatDataTable. Det mappas mot befintliga vägval och behörighetsposter. 

tpdbupdate.php - inläsning av statistikinformation
Steg 2 i tpdbupdate.php handlar om att läsa in statistikinformation från statikfiler

Grundinformation mappas mot TPDB. Det lagras i datastrukturer som möjliggör mappning mellan de naturliga identitetsbegreppen i statistikfilen mot de ID begrepp som används i grunddatatabellerna i TPDB.

Det läser in dagens statistikfil

För varje rad sker följande

Via TPDB-data läses HSA-id på producenten ut

OM startDate och endDate skiljer sig åt räknas medelvärden ut för calls och averageResponseTime

Om StatDataTable inte redan innehåller mer detaljerad information för dessa dagar så populeras StatDataTable för aktuell tidsrymd. De id'n som skall skrivas in hämtas från TPDB-datat, och populeringen baseras på ID-begreppen från TPDB.

OM ett naturligt id inte återfinns i TPDB skall det alltid loggas. Dessutom skall följande ske beroende på typ:

namespace: Skriv ut ett felmeddelande. Det skall inte vara möjligt att det passerar trafik för icke definierade tjänstekontrakt

original service consumer: Det kan inträffa att en ursprunglig konsument ej finns registrerad. Uppkommer exempelvis när konsumenten finns bakom en RTjP, och anropet sedan passerat NTjP till SLL-RTP. I dessa fall uppdaterar vi TakServiceComponent med denna nya tjänstekomponent. Den får en standardiserad beskrivning, ex "*** Okänt system ***". Den dag detta system TAK-as i någon ansluten TAK så kommer dess beskrivning att skriva över denna. Det blir då också möjligt att definiera en synonym för detta system. 

consumer: Samma hantering som original service consumer.

producer: Statistikfilen innehåller ingen information om tjänsteproducent. Inläsningsprogrammet får söka fram denna via TakRouting. Indata till sökningen är; tjänstekontrakt, logisk adress, aktuell TP (TAK) samt datum. Om ingen träff men standardvägval används finns det ett vägval definierat med logisk adress "SE". Denna undersöks och används.  Om trädklättring använts i den aktuella TPn (dvs den vi tar fram statistiken för) så är det inte säkert att det alls går att identifiera en producent.  I detta fall nöjer vi oss med ett felmeddelande och posten sparas inte. Detta bör inte förekomma i RTP (där trädklättring inte sker). Den dag vi ansluter andra plattformar till statistiken kan vi tvingas se över detta på nytt.

logisk adress: Pga trädklättring och standardadressering finns det fall där den logiska adressen inte återfinns i TakLogicalAddress. I dessa fall uppdaterar vi TakLogicalAddress med denna nya logiska adress. Den får en standardiserad beskrivning, ex "*** Okänd adress ***". Den dag denna adress TAK-as i någon ansluten TAK så kommer dess beskrivning att skriva över denna. Det blir då också möjligt att definiera en synonym för denna adress. 

Programmet avslutas


loadSynonyms.php
Detta script läser en fil med synonymdefinitioner och populerar tabellen MetaSynonym. Indata är en CSV-fil med följande kolumner:

type (tillåtna typer är "serviceContract" och "serviceComponent"

originalIdentifier (för tjänstekontrakt är det namespace, för tjänstekomponenter dess HSA-id)

synonym (den synonym som skall kunna visas istället för beskrivningsfältet)


Eventuellt övriga kolumner läses inte. Om en synonym i filen är tom så tas den även bort från tabellen. 
Filen skall ha namnet "MetaSynonym.csv". 
Detta kommando är inte schemalagt utan måste exekveras manuellt i samband med att filen uppdaterats.

Integrationer
Backend internt REST-API

tpdbapi.php exekverar på servern i anslutning till databasen.
Den består till största delen av SQL SELECT satser som hämtar ut data ur databasen.
Datat formateras och returneras i JSON-strukturer.
För vissa anrop komprimeras JSON-strukturen för att minska datamängden och öka den upplevda prestandan.
API't tillhandahåller följande anrop.

dates

Exempelanrop:https://<server>/tpdbapi.php/api/v1/dates

Svarsschema:

{


  "dates": {
    "integrations": [
      "2018-04-25"
      …
    ],
    "statistics": [
      "2018-04-22"
      …
    ]
  }
} 


Parameterar: - 
Beskrivning:

plattforms

Exempelanrop: https://<server>/tpdbapi.php/api/v1/plattforms 


Svarsschema:
[
  {
    "id": 2,
    "platform": "NTJP",
    "environment": "QA",
    "snapshotTime": "2018-04-25"
  },
  …
] 


Parameterar: - 
Beskrivning:
Anropet returnerar information om vilka tjänsteplattformars TAK-ar som finns i TP-DB.

components

Exempelanrop: https://<server>/tpdbapi.php/api/v1/components 


Svarsschema:
[
  {
    "id": 1,
    "description": "Inera AB -- Tjänsteplattform -- Verifiering mot MVK",
    "hsaId": "SE2321000016-A12C"
  },
  …
]


Parameterar: - 
Beskrivning:
Anropet returnerar information om vilka tjänstekomponenter (tjänsteplattformar, tjänstekonsumenter och tjänsteproducenter) som finns i TP-DB.

contracts

Exempelanrop: https://<server>/tpdbapi.php/api/v1/contracts 


Svarsschema:
[
  {
    "id": 1,
    "name": "GetListing",
    "serviceDomainId": 1,
    "namespace": "urn:riv:crm:carelisting:GetListingResponder:1",
    "major": 1,
    "synonym": "Listningsinformation"
  },
  …
] 


Parameterar: - 
Beskrivning:
Anropet returnerar information om vilka tjänstekontrakt som finns i TP-DB.

domains

Exempelanrop: https://<server>/tpdbapi.php/api/v1/domains 


Svarsschema:
[
  {
    "id": 1,
    "domainName": "crm:carelisting"
  },
  …
] 


Parameterar: - 
Beskrivning:
Anropet returnerar information om vilka tjänstekontrakt som finns i TP-DB.

 

logicalAddress

Exempelanrop: https://<server>/tpdbapi.php/api/v1/logicalAddress 


Svarsschema:
[
  {

    "id":1,
    "description":"Stockholm (länskod)",
    "logicalAddress":"01"
  },
  …
]

Parameterar: - 


Beskrivning:
Anropet returnerar information om vilka logiska adresser som finns i TP-DB.



plattformChains

Exempelanrop: https://<server>/tpdbapi.php/api/v1/plattformChains


Svarsschema:
[
  {
  {
    "id": "2"
  },
  {
    "id": "2-4"
  },
  },
  …
] 


Parameterar: - 
Beskrivning:
Anropet returnerar information om de tjänsteplattformar och tjänsteplattformskombinationer som återfinns i TPDB. Varje element innehåller enbart ett "id". Värdet är antingen en integer eller en följd av integers med bindestreck ("-") mellan. En enstaka integer representerar en tjänsteplattform, och vilken fås genom att söka upp motsvarande id i TakPlattforms. I det fall integrationer går över två (i framtiden tre) tjänsteplattformar så identifieras dessa med sina id-begrepp med bindestreck mellan. Den första plattformen i kedjan är den som tjänstekonsumenten är ansluten till, den sista den där tjänsteproducenten är kopplad. 

 

counters

Exempelanrop: https://<server>/tpdbapi.php/api/v1/counters


Svarsschema:
{
  "consumers": 559,
  "contracts": 313,
  "domains": 64,
  "plattformChains": 12,
  "logicalAddress": 8135,
  "producers": 424
}


Parameterar: - 
Beskrivning:
Anropet är inte färdigimplementerat. Red ut! 

 

statPlattforms

Exempelanrop: https://<server>/tpdbapi.php/api/v1/statPlattforms


Svarsschema:
[
  {
    "id": 3,
    "platform": "SLL",
    "environment": "PROD"
  },
  {
    "id": 4,
    "platform": "SLL",
    "environment": "QA"
  },

  ...
]

Parameterar: - 
Beskrivning:
Anropet returnerar information om vilka tjänsteplattformar som har statistikinformation i TPDB.

 

version

Exempelanrop: https://<server>/tpdbapi.php/api/v1/version


Svarsschema:
[
  {
    "version": "6.0",
    "deployDate": "2018-09-15"
  }
]

Parameterar: - 
Beskrivning:
Anropet returnerar aktuell version av TPDB och driftsättningsdag för den versionen.

 

integrations

Exempelanrop: https://integrationer.tjansteplattform.se/tpdb/tpdbapi.php/api/v1/integrations?consumerId=969&contractId=1&producerId=316&logicalAddressId=1&dateEffective=2018-11-05&dateEnd=2018-11-05&firstPlattformId=3&lastPlattformId=3


Svarsschema:
{
  "integrations": [
    [
      integrationsId,
      firstPlattformId,
      middlePlattformId,
      lastPlattformId,
      logicalAddressId,
      contractId,
      domainId,
      consumerId,
      producerId
    ],
    [
      ...
    ]
  ],
  "maxCounters": {
    "consumers": 574,
    "contracts": 316,
    "domains": 64,
    "plattformChains": 12,
    "logicalAddress": 10142,
    "producers": 423
  }
}



Svarsexempel:


{
  "integrations": [
    [
      104,
      4,
      null,
      4,
      1,
      1,
      1,
      969,
      316
    ],
    [
      126012,
      4,
      null,
      4,
      189,
      270,
      65,
      969,
      919
    ],
    [
      213454,
      4,
      null,
      4,
      189,
      326,
      68,
      969,
      919
    ]
  ],
  "maxCounters": {
    "consumers": 574,
    "contracts": 316,
    "domains": 64,
    "plattformChains": 12,
    "logicalAddress": 10142,
    "producers": 423
  }
}


Parameterar: 

Anropet stödjer följande parametrar. Inget av dem är obligatoriskt, för att hålla ner storleken på svaret bör anropet inte ske helt utan parametrar. 

consumerId

contractId

domainId

producerId

logicalAddressId

dateEffective

dateEnd

firstPlattformId

lastPlattformId

Fn kan varje parameter enbart förekomma en gång. Svaret filtreras så att enbart integrationer som uppfyller samtliga parametrar returneras. Enda undantaget är dateEffective och dateEnd. De fungerar så att enbart integrationer som har existerat inom datumintervallet finns med i svaret. 

Beskrivning:
Anropet returnerar två JSON-strukturer. 

Den första strukturen, "integrations" består av en array av integrationsarrayer. En integrationsarray innehåller idbegreppen för varje element.

Den andra strukturen, "maxCounters", innehåller antalet element av respektive typ, för det datumintervall som sökningen gäller. 

TAK-api

Nödvändigt grunddata för både hippo och statistikfunktionen hämtas från ett restbaserat TAK-api som tillhandahålls av Inera. API't finns dokumenterat och tillgängligt via http://api.ntjp.se/coop/doc/index.html . 
Det innebär att en organisation som vill presentera sin information via hippo och/eller statistikfunktionen först måste sätta upp en process för att föda TAK-api med grunddata. Ineras dokumentation för exportformat beskrivs här: https://skl-tp.atlassian.net/wiki/spaces/SKLTP/pages/275251201/SKLTP+TAK+-+Export+av+takdata . Kontakta Inera att komma överens och sätta upp en process för detta.

Statistikinformation
 

Filformat

Filen med statistikinformation skall ha följande format: 

{  

    "plattform": "SLL-QA",  

    "endDate": "2018-02-01",  

    "startDate": "2018-02-01",  

    "statistics": [{  

        "consumerId": "SE2321000016-9KP4",  

        "url": "https://qa.esb.ntjp.se:443/vp/infrastructure/eservicesupply/patientportal/AddMessageToPatientPortalInbox/1/rivtabp21",  

        "logicalAddress": "SE2321000016-A29F",  

        "namespace": "urn:riv:infrastructure:eservicesupply:patientportal:AddMessageToPatientPortalInboxResponder:1",  

        "calls": 19,  

        "averageResponseTime": 1234,  

        "originalConsumerId": "null"  

    }, {...  

    }]  

}  


Filnamn: OrganisationMiljö{}StartdatumSlutdatum{_}.STAT.json. Exemplet ovan skulle ha namnet: SLL-QA_2018-02-01-2018-02-01.STAT.json 
Innehållet är i JSON-format med följande attribut:

plattform: Organisationer som äger plattformen, ett bindestreck, typ av miljö (PROD/QA/TEST). Exempel "SLL-QA", "NTJP-PROD".

startDate: Första dagen för det tidsintervall denna statistikfil beskriver

endDate: Sista dagen för det tidsintervall denna statistikfil beskriver

statistics: En array bestående av följande attribut:

consumerId: HSA-id för den tjänstekonsument som direkt anropat denna plattform.

originalConsumerId: HSA-id för den ursprungliga tjänstekonsumenten enligt header x-rivta-original-serviceconsumer-hsaid. Detta fält kan enbart vara satt när consumerId refererar till en tjänsteplattform.

logicalAddress: Logisk adress

namespace: Hela tjänstekontraktets namnrymd

url: Den URL som aktuell tjänsteplattform använde för att anropa tjänsteproducenten.

calls: Totalt antal anrop för denna kombination av värden ovan under aktuellt tidsintervall.

averageResponseTime: Genomsnittlig svarstid för alla anrop för denna kombination av värden under aktuellt tidsintervall.

Regelverk
Informationen om anrop och genomsnittlig svarstid nycklas i praktiken på en kombination av:

day

consumerId

originalComsumerId

logicalAddress

namespace

En fil kan spänna över en eller flera dagar, vilket anges av attributen startDate och endDate. Den interna lagringen sker per dag. I det fall filen innehåller anrop för mer än en dag så kommer antal anrop att divideras med antal dagar.

Information för samma nyckel (se ovan) kan anges flera gånger (i flera filer). En fil med ett kortare tidsspanne (dvs endDate-startDate) antas ge en bättre noggrannhet och kommer att skriva över ett värde som kommer från en fil med längre tidsspann.

Filen kommer att läsas in en gång per dygn.

 

Leverans av statistikfil
Leverans av statistikfil sker mha sftp. Kontakta förvaltningsobjekt Informationsinfrastruktur på SLL för att komma överens om detaljer för denna överföring. Adressen är informationsinfrastruktur@sll.se. 

 

No labels




No labels
LikeBe the first to like this

Write a comment…


