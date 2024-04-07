

<details open>
 <summary>Week 4 (4-8 Maart)</summary>
<h2>API</h2>

<ul>

<li>
<h4>Oriënteren en Begrijpen</h4>
<p>Ik heb onderzocht hoe ik de API van The movie Database kan gebruiken om informatie over films en acteurs kan getten en kan weergeven op de pagina.

Ook heb ik gekeken naar de link tussen de node server en de MongoDB server. Ik heb de connectie kunnen leggen. Ik moet alleen nog even uitzoeken hoe het precies werkt met het loggen naar de DB.</p>
</li>

<li>
<h4>Verbeelden en Conceptualiseren</h4>
<p>Door de Api kan ik nu de gegevens weergeven van de films op de pagina. Zo kan ik nu het plaatjee, naam en de omschrijving van een acteur laten zien in de EJS.
<br>
<img width="432" alt="image" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/ddd3748c-3c34-437d-af3a-c9acb04b2a2d">
</p>
</li>

<li>
<h4>Prototypen en Uitwerken</h4>
<p>janken :')<br>
Ik ben naar Berry geweest met een vraag over de API. Vervolgens zijn we 45 min bezig geweest met het zoeken naar een oplossing.
We hebben 2 oplossingen gevonden, eentje is een omweg, dus deze gebruiken we niet.<br>
Achteraf beter naar het voorbeeld kijken -x Berry.</p>
<img width="825" alt="Screenshot 2024-04-07 at 21 13 33" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/db880079-361f-4add-8416-e0d89d3a2fd4"> 
<br>
Hier kreeg ik dus het volgende resultaat mee op de pagina!
<br>
<img width="1792" alt="Screenshot 2024-04-07 at 21 16 02" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/cdb274da-c2b9-424f-8e00-59e6058668a4">

</li>

<li>
<h4>Evalueren</h4>
<p></p>
</li>

</ul>

</details>





<details open>
 <summary>Week 5 (11-15 Maart)</summary>
<h2>Toevoegen van ID naar eigen database</h2>

<ul>

<li>
<h4>Oriënteren en Begrijpen</h4>
<p>Chris heeft mij donderdag een workshop basis express/GRUD gegeven. Ik vond dit nog heel lastig, maar ben heel blij dat hij mij hier mee heeft geholpen, ik denk dat ik nu zelf ook dingen kan maken.</p>
vervolgens zijn wij(chris en ik) bezig geweest met het koppelen van de acteurs aan de profielen, dus als je een acteur liked, dat dat opgeslagen wordt in je eigen profiel. Dit doen we met een like en dislike button 
<br>
<img width="106" alt="image" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/2891d5a6-9e77-4f82-8e1f-fb3b50657750">
Deze forms versturen wij door een POST te sturen met het ID van de acteur naar een Array in onze database.

</li>

<li>
<h4>Verbeelden en Conceptualiseren</h4>
<p>Vanuit onze requirements hebben we dat De gebruiker een acteur wilt like en dislike zodat hij deze ziet op zijn profiel. Het werkt nu goed met de twee buttons, maar het zou mooier en makkelijker zijn als dit 1 knop is. Hierom heb ik het knopje zo gemaakt dat het met 1 POST we wordt gecontroleerd of het ID er in staat of niet. Als het er in staat, wordt het verwijderd, en als het er niet in staat wordt het toegevoegd.
Nu dit werkt moet ik dit ook gaan doen voor films en series. Het is vrijwel hetzelfde, alleen wat andere variabelen en andere keys.
</p>
</li>

<li>
<h4>Prototypen en Uitwerken</h4>
<p>Tijdens het uitleggen van de de code hebben chris en ik samen de code gemaakt. Helaas werkt het nog niet, maar we gaan het zo snel mogelijk fixen. Als dit werkt, kan ik zelf goed aan de slag.</p>
</li>

<li>
<h4>Evalueren</h4>
<p>Het ging al een stuk beter, ipv dat Chris alles voorkauwde, liet hij mij zelf gissen en tot een oplossing komen, dit werkte goed.</p>
<p>Ook heb ik het even met Danny gehad over hoe ik het beste de ID kan opvragen, hij gaf als antwoord dat ik het in de mediaquery moest meegeven. Hierdoor heb ik een gedeelte opnoieuw moeten coderen, maar het is nu een stuk makkelijker!</p>
</li>

</ul>


</details>



<details open>
<summary>week 6 (18-22 Maart)</summary>

<h3>Koppelen profiel en database</h3>
<ul>

<li>
<h4>Oriënteren en Begrijpen</h4>
<p>Ik ben dezeweek bezig geweest met het koppelen van onze database en de TMDB(The Movie Database) API. Momenteel heb ik werkend dat we een trending page hebben met recente films en trending acteurs. Dit heb ik gedaan door mij wat verder te verdiepen in de API, zo kan ik alle trending films/series acteurs binnen halen.</p>
<img width="400" alt="Screenshot 2024-04-07 at 21 36 45" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/de04dbff-31f6-43a9-9866-966af7298d05">


</li>

<li>
<h4>Verbeelden en Conceptualiseren</h4>
<p>De gebruiker wilt graag alle gelikede films, series en acteurs zien. Dit kan ik doen door de Arrays op te roepen uit onze eigen database en voor elk item een list item te renderen.</p>


<img width="400" alt="Screenshot 2024-04-07 at 21 31 25" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/700fec21-4def-4cfc-ae02-25d626b5b98b">
</li>

<li>
<h4>Prototypen en Uitwerken</h4>
<p>Samen met Chris heb ik een functie gemaakt dat met de huidige acteur opgeslagen wordt in onze database. Deze kan ik nu vervolgens loggen op de profiel pagina.
Alleen gaat de profiel pagina nu kapot als de array leeg is. De oplossing is denk ik om een array aan te maken op het moment dat de eerste like wordt gegeven. Zo kan ik een if statement geven om te kijken of er een array is of niet.

[UPDATE]
Het werkt! ik heb inderdaad gekeken bij de eerste like of er een array is of niet, en dan maakt hij er eentje aan en voegt hij het ID toe.
<br>
</p>
<img width="400" alt="Screenshot 2024-04-07 at 21 49 58" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/497014b2-8534-473f-89b9-9a81815b4fa4">


</li>

<li>
<h4>Evalueren</h4>
<p>---</p>
</li>

</ul>


</details>


<details open>
<summary>week 7 (25-28 Maart)</summary>

<h3>CMD Competenties</h3>
<ul>

<li>
<h4>Oriënteren en Begrijpen</h4>
<p> Het is leuk en aardig nu, dat ik alle trending films,series en acterus heb, maar ik wil graag ALLE films,series en acteurs kunenn zien. Ik ga verder zoeken in de TMDB API om te kijken of er een search manier is om dit te doen.</p>
</li>

<li>
<h4>Verbeelden en Conceptualiseren</h4>
<p>Op de TMDB guide heb ik een "multi search" functie gevonden. hier ga ik even mee klooien in Postman.</p>
<img width="500" alt="Screenshot 2024-04-07 at 22 05 44" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/885e8a1f-5104-4ab5-b3c8-30779c27b665">

</li>

<li>
<h4>Prototypen en Uitwerken</h4>
<p>
Door met een form de text door te geven in de mediaquery(net als het ID van een film) kan ik een search doen op die input.
<br>
<img width="500" alt="Screenshot 2024-04-07 at 22 09 47" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/5c9c8cce-2c49-419e-8648-762e285f2d11">
<br>
Hier krijg ik weer een lijst in die ik in een json kan gooien en vervolgens weer omrederen naar de EJS!
Helaas zit hier wel een hoop troep in, veel lege resultaten. Dit kan vervelend zijn voor de gebruiker en onoverzichtelijk. Deze kan ik er makkelijk uitfilteren door te checken of er een plaatje is of niet.
</p>


<img width="300" alt="image" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/e1d2b8b0-f657-46df-ae80-dfe7e6383b30"> <p>---- Is toch veel netter! ---></p>
<img width="300" alt="image" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/92aaf9ef-b8a7-4c82-bae4-51532abbfcc3">


</li>

<li>
<h4>Evalueren</h4>
<p>
Deze week ben ik aan de slag gegaan met nog een sectie toevoegen. Ook heb ik de series toegevoegd en een zoek knop die in de database van TMDB gaat zoeken. Hier ben ik best blij mee, want hier heeft een hoop tijd in gezeten en het werkt eindelijk!
<br>
Het enige wat ik nog zou willen, ik weet niet of het lukt, maar om als je een naam of een titel verkeerd invult, dat hij gaat zoeken op dingen die er op lijken.</p>
</li>

</ul>

</details>

<details open>
<summary>week 8 (2-5 April)</summary>

<h3>CMD Competenties</h3>
<ul>

<li>
<h4>Oriënteren en Begrijpen</h4>
<p>Doordat ik het hele fetchen van de API nu een stuk beter begrijp ben ik er achter gekomen dat je wel degelijk trailer en cast members kan fetchen! Beetje laat!! Maar beter laat dan nooit toch?!
</p>
</li>

<li>
<h4>Verbeelden en Conceptualiseren</h4>
<p>
Dit is voor de gebruiker toch wel belangrijk en hebben we besloten dit toch nog in te bouwen. Eerst wilde we gewoon een knopje met die je doorlinkt naar youtube, maar vaak vinden gebruikers dan niet fijn en willen ze op de pagina blijven. Daarom hebben we gekozen om de trailers op de pagina zelf te embedden.
<br>
<img width="500" alt="Screenshot 2024-04-07 at 22 48 36" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/e2cc48f5-bb0f-4d29-98ce-5fe7a064450e">
(trailer is rechts onderin)

</p>
</li>

<li>
<h4>Prototypen en Uitwerken</h4>
<p>
Door de cast lijst binnen te halen kan ik deze bij de films inladen en ook nog filteren op de positie die ze hebben. Hierdoor kan ik ook de Regisseur eruit halen!
<br>
Voor de Trailer krijg ik een key van allemaal losse cijfers en letters. Deze kan ik achter een youtube link plakken en dan krijg ik de bijbehorende trailer.
<img width="300" alt="Screenshot 2024-04-07 at 22 46 26" src="https://github.com/Christian199815/ProjectTech24Team2/assets/150897738/a1662c3d-3101-4433-ba4c-750153589bb6">
</p>
</li>

<li>
<h4>Evalueren</h4>
<p>We hebben door elkaar nog feedback te geven en nog kritisch naar de website te kijken elkaar kunnen helpen en de puntjes op de i te zetten. </p>
</li>

</ul>

<hr>


</details>


<hr>
<a href="https://github.com/Christian199815/ProjectTech24Team2/wiki/Teamwerk">Naar feedback overview</a>



