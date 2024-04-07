<img width="300px" src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/be018468-e9a8-4ce7-8139-1960668a0ba1" alt="MongoDB logo">


De threads is een toevoeging aan de detail pagina wat ervoor zorgt dat gebruikers een reactie kunnen plaatsen bij hun favoriete serie, film en of acteur. Ik zal het uitleggen zowel aan de achterkant van de website als de voorkant.


De achterkant
De database op MongoDB heeft de naam Threads gekregen, hierin worden voor elke pagina waar comments geplaatst kunnen worden een collectie opgeslagen. De naam van de collectie correspondeert met de naam van waar de pagina over gaat. Het is niet zo dat alle collecties van alle pagina's direct aangemaakt zullen worden. pas wanneer een gebruiker een reactie achterlaat op een pagina wordt er gekeken of er een collectie al bestaat, zo ja dan wordt de post in de collectie toegevoegd, zo nee dan wordt er eerst een collectie aangemaakt om vervolgens de post toe te voegen.
<br>
<p>De structuur zoals deze in MongoDB is opgesteld</p>
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/1945ddb0-27a1-4ca2-9526-9747c48dbb5e" alt="Database structuur">
<br>
<p>De data objecten voor een post in de collectie, hier worden de volgende gegevens opgeslagen: de naam van de gebruiker die de post heeft aangemaakt, de profielfoto van de gebruiker, de tekst van de post, op welke dag en welke tijd de post is geplaatst en het aantal up en downvotes die de post heeft</p>
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/d679de0a-e535-41a9-88ea-68f50f4bdad5" alt="post van Mo">
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/15a32f28-d24d-43ab-9808-343a50c0fb9e" alt="post van Hans">
<hr>
<p>Op programmeer niveau ziet het er als volgt uit.</p>
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/0e1493b2-5221-4800-89dd-1b73c1fff657" alt"create a post">
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/d4e8a41a-cb8c-4c4c-ab19-6a6d34d13874" alt"show all posts">
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/4ca48a48-2766-4d34-bb51-e596fa83884d" alt"how the post data gets posted in the database">
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/8f39045f-6104-48c2-a9e0-80eca5a5d713" alt"how the send friend request button werkt">
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/218814da-29f3-45ab-9a87-de255bd590da" alt"The posts fetch, that has an error failsafe">


De voorkant
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/62494ee0-78d2-4f17-b2b2-004649d95fa6" alt="post aanmaken">
<img src="https://github.com/Christian199815/ProjectTech24Team2/assets/45289692/9951d5e9-1288-4f5a-93b7-1129baee2b4f" alt="posts laten zien">




