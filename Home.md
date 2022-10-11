Deze deeltaak hoort bij de gedragscriterium:

Methodisch Handelen: Je past aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving toe.
Deze opdracht is done als:

 De 9 basis layouts en/of 9 advanced layouts zijn geïmplementeerd;
 Alle breakdown schetsen voor de layouts in je wiki zijn opgenomen;
 Bij elke schets staat een korte uitleg hoe je code werkt.
 Al je werk te bekijken is via GitHub pages;

Check alle layouts hier: ✨ http://check.student.fdnd.nl/ ✨ 

Ik heb tussen alle lay-outs groene lijnen geplaatst. Deze heb ik groen gemaakt, zodat ze goed te onderscheiden zijn van de andere kleurvlakken. Door deze lijnen te trekken krijg je een goed beeld van de hoeveelheid columns en rows. Bij deze opdracht stond er al en inline style. Voor de volgende keer zou ik zelf deze style in een apart css bestand zetten, zodat alle style-elementen bij elkaar blijven.

Bij alle layouts is de style hetzelfde:
<style>
     <br> body {
       <br> max-width: 40em;
        <br> margin: 0 auto;
        <br> padding: 1em;
        <br> gap: 0.5em;
        <br> display: grid;
        <br> grid-template-columns: 1fr;
        <br> grid-template-rows: 1.5fr 1fr 6fr 1fr;
        <br> grid-template-areas:
         <br> "header"
         <br> "navigatie"
         <br> "main"
         <br> "footer";
     <br> }
     <br> header {
        <br>grid-area: header;
      <br>}
      <br>nav {
        <br>grid-area: navigatie;
      <br>}
      <br>main {
        <br>grid-area: main;
      <br>}
      <br>footer {
        <br>grid-area: footer;
      <br>}
    <br></style>

De header heeft dus de naam "header" gekregen,
de nav heeft de naam "navigatie" gekregen,
de main heeft de naam "main" gekregen en 
de footer heeft de naam "footer" gekregen. 

Deze nieuwe namen die je hebt bedacht kun je dus bij je grid-template-areas gebruiken.

<img width="590" alt="Schermafbeelding 2022-10-10 om 13 28 26" src="https://user-images.githubusercontent.com/112861144/194856267-475b6ad5-5835-4720-aad8-44ac202920d0.png">

<img width="494" alt="Schermafbeelding 2022-10-03 om 12 06 32" src="https://user-images.githubusercontent.com/112861144/194856864-2edf19fb-0945-467f-958a-69ba69e44b59.png">

:point_right: _**Layout 1**_ 
Voor mijn eerste layout had ik 2 kolommen nodig, en 3 rijen. De navigatie-bar en de main moesten wat hoger zijn, dus daar heb ik 2fr en 4 fr van gemaakt. Dit werkte goed, en gaf de layout die ik wilde.

  <br>grid-template-columns: 1fr 2fr;
  <br>grid-template-rows: 1fr 4fr 0.5fr;
  <br>grid-template-areas:
    <br> "header header"
    <br> "navigatie main"
    <br> "footer footer";

<img width="643" alt="Schermafbeelding 2022-10-03 om 12 08 31" src="https://user-images.githubusercontent.com/112861144/194857493-7a7b9ea4-51e3-4363-ac3b-e0be8e09b4de.png">

:point_right: _**Layout 2**_
Bij mijn tweede layout heb ik gebruik gemaakt van 1 kolom en 4 rijen. Met de volgorde; header>navigatie>main>footer
  <br>grid-template-columns: 1fr;
  <br>grid-template-rows: 1.5fr 1fr 6fr 1fr;
  <br>grid-template-areas:
    <br> "header"
    <br> "navigatie"
    <br> "main"
    <br> "footer";

<img width="607" alt="Schermafbeelding 2022-10-03 om 12 18 40" src="https://user-images.githubusercontent.com/112861144/194860867-dfac3e4f-6c98-4b55-9182-1d141ab9e53f.png">

:point_right: _**Layout 3**_
Bij mijn derde layout heb ik gebruik gemaakt van 2 kolommen en 3 rijen. 
  <br>grid-template-columns: 1fr 1fr;
  <br>grid-template-rows: 4fr 1fr 1fr;
  <br>grid-template-areas:
    <br> "main main"
    <br> "footer footer"
    <br> "header nav"

<img width="591" alt="Schermafbeelding 2022-10-03 om 12 22 42" src="https://user-images.githubusercontent.com/112861144/194860899-0c4ffc5e-a97a-4d1d-9e1c-db9ffc06d8a7.png">

:point_right: _**Layout 4**_
Bij mijn vierde layout heb ik gebruik gemaakt van 2 kolommen en 2 rijen. 
  <br>grid-template-columns: 4fr 1fr;
  <br>grid-template-rows: 1fr 1fr;
  <br>grid-template-areas:
    <br> "main header"
    <br> "footer nav"

<img width="593" alt="Schermafbeelding 2022-10-03 om 12 26 20" src="https://user-images.githubusercontent.com/112861144/194860923-7a1e637e-25ce-437f-bf2b-8313b6d902f5.png">

:point_right: _**Layout 5**_
Bij mijn vijfde layout heb ik gebruik gemaakt van 2 kolommen en 3 rijen.  Ik heb met de groottes van de waardes gespeeld zodat de vormen overeenkomen met het voorbeeld.
  <br>grid-template-columns: 1fr 1fr;
  <br>grid-template-rows: 1fr 4fr 0.5fr;
  <br>grid-template-areas:
    <br> "header header"
    <br> "main nav"
    <br> "main footer"

<img width="593" alt="Schermafbeelding 2022-10-03 om 12 34 35" src="https://user-images.githubusercontent.com/112861144/194860943-cc8e28d9-2171-4573-b2ab-825ccac0a367.png">

:point_right: _**Layout 6**_
Bij mijn zesde layout heb ik gebruik gemaakt van 3 kolommen en 2 rijen. 
  <br>grid-template-columns: 1fr 3fr 1fr;
  <br>grid-template-rows: 0.5fr 2fr;
  <br>grid-template-areas:
    <br> "header header footer"
    <br> "nav main footer"

<img width="597" alt="Schermafbeelding 2022-10-03 om 12 38 11" src="https://user-images.githubusercontent.com/112861144/194860978-ba605892-b60b-45a7-bf29-b49c08e4eb01.png">

:point_right: _**Layout 7**_
Bij mijn zevende layout heb ik gebruik gemaakt van 2 kolommen en 3 rijen. 
  <br>grid-template-columns: 0.5fr 1fr;
  <br>grid-template-rows: 1fr 4fr 0.5fr;
  <br>grid-template-areas:
    <br> "nav header"
    <br> "nav main"
    <br> "nav footer"

<img width="593" alt="Schermafbeelding 2022-10-03 om 12 40 56" src="https://user-images.githubusercontent.com/112861144/194861009-b8ab1360-c840-45b0-8a73-0abcca6b69b3.png">

:point_right: _**Layout 8**_
Bij mijn achtste layout heb ik gebruik gemaakt van 3 kolommen en 2 rijen. 
  <br>grid-template-columns: 1fr 1fr 1fr;
  <br>grid-template-rows: 0.4fr 1fr;
  <br>grid-template-areas:
    <br> "header header header"
    <br> "nav main footer"

<img width="588" alt="Schermafbeelding 2022-10-03 om 12 46 00" src="https://user-images.githubusercontent.com/112861144/194861023-7e5a9b46-7189-4bc9-bffc-ec9f5348b608.png">

:point_right: _**Layout 9**_
Bij mijn negende layout heb ik gebruik gemaakt van 2 kolommen en 3 rijen. 
  <br>grid-template-columns: 0.25fr 1fr;
  <br>grid-template-rows: 1fr 2.75fr 1fr;
  <br>grid-template-areas:
    <br> "header nav"
    <br> "main main"
    <br> "footer footer"

<img width="596" alt="Schermafbeelding 2022-10-03 om 12 51 47" src="https://user-images.githubusercontent.com/112861144/194861049-be803276-ab5c-4e3d-a4d6-f76c4170ad11.png">

:point_right: _**Advanced Layout 1**_
Bij mijn negende layout heb ik gebruik gemaakt van 3 kolommen en 4 rijen. 
  <br>grid-template-columns: 0.25fr 1fr;
  <br>grid-template-rows: 1fr 2.75fr 1fr;
  <br>grid-template-areas:
    <br>  ". header header"
    <br>  "nav nav ."
    <br>  ". main main"
    <br>  ". footer footer";