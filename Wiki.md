# Proof of concept Simplicate

In de sprint Proof of Concept ga ik een opdrachtgever helpen met een data-driven online concept. In deze mini-meesterproef laat ik zien wat ik kan bereiken in 3 weken en pas ik daarbij alle opgedane kennis en vaardigheden toe die ik in semester 1 én semester 2 heb opgedaan.

Mijn opdracht gever in dit project is Simplicate. Simplicate is bedrijfssoftware voor digital agencies, architectenbureaus, accountants en soortgelijke professionele dienstverleners. Simplicate maakt de flow van het bedrijf, van het eerste klantcontact tot en met de factuur, zo efficiënt mogelijk. 

<img width="516" alt="image" src="https://github.com/Davidvboxt/proof-of-concept/assets/112856021/b2287e4b-023b-4097-873a-7212df5c38f9">

## Analyseren
De opdracht is het maken van een “Narrowcasting” die informatie uitzend voor een beperkt publiek op een specifieke locatie. Ik maak een narrowcasting applicatie met een of meer informatie-panelen, die getoond kan worden op een TV-scherm in een kantoor van een bedrijf dat Simplicate gebruikt.

Ik kwam met het idee om een overzichtspagina te maken van alle verjaardagen binnen de medewerkers van het kantoor. Dit wou ik doen doormiddel van een agenda.

### Project board
Ik begin het idee te verdelen in taken en vervolgens te verwerken in een project board. Vervolgens ging ik met mijn andere groepsleden een pokerspel met onze taken uit de project board spelen. We gaven elke taak van ons idee een nummer, hoe hoger de nummer hoe lastiger we het vonden om het te bouwen. Als het nummer hoger dan 18 was moesten we de taak verdelen in meerdere taken omdat het anders te moeilijk werd. Daarna bespraken we de redenen waarom we bepaalde taken een moeilijkheid niveau gaven en kregen we te horen wat andere vonden van die beslissingen en of ze er mee eens waren. Hierdoor kregen we een beter beeld wat we het meest uitdagend vonden en waar we het meeste tijd aan zouden besteden.

Project board: https://github.com/users/Davidvboxt/projects/2/views/1

### Debriefing
De debriefing is noodzakelijk voor de opdrachtgever om na te gaan of duidelijk is overgekomen wat hij voor ogen had. Maar ook voor mij en mijn team om te controleren of je alles goed hebt begrepen en geconcretiseerd.

Voordat ik naar de briefing van de opdrachtgever gaat bereid ik mij voor op het gesprek zodat je weet welke vragen je moet stellen. Na de briefing stuur ik de opdrachtgever een debriefing waarin ik in eigen woorden opschrijft wat jij denkt dat de opdracht inhoudt.

Debriefing: https://github.com/Davidvboxt/proof-of-concept/wiki/Debriefing

## Ontwerpen
In de ontwerpfase neem ik ontwerpbeslissingen en zorg ik dat ik precies weet wat je moet gaan bouwen.

### Agenda
Mijn plan was het maken vaan een agenda. Om precies te weten hoe ik dat moet gaan bouwen heb ik een ontwerp van een agenda getekend. Hierbij vertel ik ook alle breakdowns. Dit helpt mij om een goed begin te geven met het bouwen. Ik laat bijvoorbeeld al zien hoe ik de layout van de dagen van de maand moet tonen. Namelijk met een flex-wrap

<img width="516" alt="image" src="https://github.com/Davidvboxt/proof-of-concept/assets/112856021/7336c6cc-a99c-458e-b94e-fc9cfd59adcf">

### Concept Roulete
Ook kregen we tijdens de les de opdracht om een leuke interactie te schetsen om te gebruiken in je project. We begonnen met het maken van een vooronderzoek en een element bepalen van mijn stijl. Ik gebruikte hiervoor screenshots van Pinterest om een verzameling te maken. Vervolgens schets ik mijn concept. bedacht welke interacties, animaties en geluidsondersteuning ik nodig had.

<img width="516" alt="image" src="https://github.com/Davidvboxt/proof-of-concept/assets/112856021/4d00ff33-547b-4b2c-8640-ad7c27eb2e46">

<img width="516" alt="image" src="https://github.com/Davidvboxt/proof-of-concept/assets/112856021/3595601e-a9ba-48a3-9ff5-16c3b0f9419a">

## Bouwen
### Api
Om te kunnen laten zien wie er allemaal in de huidige maand jarig was moest ik data uit de Siplicate api halen. Dit deed ik doormiddel van een get request. In de get request moest ik een Authentication-Key en een Authentication-Secret toepassen. Dit was voor mij nog nieuw en had daarom veel tijd nodig om dit uit te vogelen. De Simplicate omgeving heeft een authentication key en authentication secret gegenereerd om de API calls te autoriseren.

`app.get('/', (req, res) => {
  const urlPersonen = "https://demofdnd.simplicate.nl/api/v2/crm/person?limit=100";
  const headers = {
    'Authentication-Key': "gS7sibGSth6GQfDkGdLx9AU8T3cj1DoB",
    'Authentication-Secret': "eiZOT04oWOcQUg2XEzkiI42XyvNInifc"
  }`

### Filteren
Ook moest ik de data filteren om alleen de verjaardagen te laten zien die alleen die maand afspeelde. Dit was voor mij ook een uitdaging en kon ik ook niet zonder hulp van een docent bouwen. Ik filterde het doormiddel van een `dataArray.filter`. Hierin vertelde ik dat ik alleen de 2de object wou laten zien. Het 2de object in de array was namelijk de maand waarin de persoon jarig was. Door dit aan te geven moest ik het object splitten. Dit deed ik doormiddel van een .split functie.

`
      let currentMonth = d.getMonth() - 3;
      let currentDay = d.getDay();
      console.log(urlPersonen)

      // Laat alleen de verjaardagen van deze maand en de huidige dag zien.
      const birthdaysThisMonth = dataArray.filter(person => {
        if (person.date_of_birth) {
          const month = person.date_of_birth.split('-')[1]
          const day = person.date_of_birth.split('-')[2]
          console.log(data);


          if (Number(month) == currentMonth) {
            return person
          }
        }
      })
`

## Integreren
Met dit project heb ik mijn website online gezet met Cyclic. Ik heb dit gekozen omdat mij nog niet lukt om project online te hosten via anderen websites. Ook heb ik GitHub desktop gebruikt om pushes te maken naar GitHub en het project bij te houden.

## Testen
### Code/Design-review
Tijdens een Code/Design-review verzamelde ik feedback op mijn prototype door een User Test te doen. Dit deed ik met een groepje leerlingen die allemaal een andere opdrachtgever hadden. We gingen gezamenlijk onze project presenteren van wat we tot nu toe gebouwd hadden. Hierin lieten we zien waarom we voor dit idee kozen en hoe het zou moeten werken voor de gebruiker. Ook kregen we te zien wat andere mensen gebouwd hadden om eventueel inspiratie te krijgen. Toen ik mijn project presenteerde kreeg ik vooral tops over hoe kleurrijk en clean het eruit zag. Ook kreeg ik de tip om klein te beginnen om te voorkomen dat ik vast zou lopen omdat ze vond dat mijn idee te vergrijpend zou zijn.

### Lighthouse
<img width="516" alt="image" src="https://github.com/Davidvboxt/proof-of-concept/assets/112856021/f10fa2cd-199a-4e29-b52c-ad2793c4ca03">



Ik heb ook een lighthouse test gedaan op accessbility en deze is best goed terug gekomen alleen had de achtergrond- en voorgrondkleuren een onvoldoende contrastverhouding. Dit zou ik kunnen oplossen door met mijn opdrachtgever te overleggen welke kleur anders dan grijs hij als achtergrond kleur wilt.



