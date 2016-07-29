# Användningsfall

## AF 1: Skapa en lokalbokning

### Användare
Administrativ personal på församlingsexpeditionen.

### Beskrivning av användningsfall
Användaren ska ha möjlighet att skapa en lokalbokning.

### Startvillkor
Användaren har loggat in i applikationen. Startsidan visas.

### Slutvillkor
Lokalbokningen skapas.

### Aktiviteter
#### A: Navigering till formuläret för att skapa lokalbokningen
1. Användaren trycker på fliken "Boka" som finns på startsidan
2. Applikationen visar nytt innehåll på startsidan.
3. Användaren klickar på knappen "Boka Lokal/Plats".
4. Applikationen visar formuläret där ett nytt lokalbokning kan skapas.

#### B: Ange lokalbokningsuppgifter
1. Applikationen visar tydligt vilka fält som krävs för att spara en lokalbokning.
2. Användaren väljer en kund i Select-menyn.
3. Applikationen visar inte längre en röd markering vid kundfältet.
4. Användaren anger en starttidpunkt som är efter sluttidpunkten.
5. Applikationen autokorrigerar detta så att sluttidpunkten är efter starttidpunkten.
6. Användaren väljer en lokal i Select-menyn.
7. Applikationen visar inte längre en röd markering vid lokalfältet.
8. Användaren väljer en möblering i Select-menyn
9. Användaren väljer antal personer.
10. Applikationen visar inte längre en röd markering vid fältet för antal personer. Applikationen gör nu knappen "Spara" möjlig för användaren att klicka på.

#### C: Spara lokalbokning
1. Användaren trycker på spara-knappen.
2. Applikationen skapar en ny lokalbokning och navigerar användaren till en kalendervy där den nya lokalbokningen finns med.

### Alternativa aktiviteter
#### C2(a): Applikationen sparar inte lokalbokningen, utan meddelar istället att lokalen redan är bokad under denna tidpunkt.
1. Användaren väljer en annan tidpunkt, eller lokal och sparar igen.

#### B(a): Användaren fyller inte i all nödvändig information
1. Applikationen förhindrar användaren ifrån att klicka på Spara-knappen.
2. Användaren fyller i all nödvändig information tills Spara-knappen blir möjlig att klicka på.

### Huvudflöde
* Aktivitet A
* Aktivitet B
* Aktivitet C

## AF 2: Skapa en resursbokning

### Användare
Administrativ personal på församlingsexpeditionen.

### Beskrivning av användningsfall
Användaren ska ha möjlighet att skapa en resursbokning.

### Startvillkor
Användaren har loggat in i applikationen. Startsidan visas.

### Slutvillkor
Resursbokningen skapas.

### Aktiviteter
#### A: Navigering till formuläret för att skapa resursbokningen
1. Användaren trycker på fliken "Boka" som finns på startsidan
2. Applikationen visar nytt innehåll på startsidan.
3. Användaren klickar på knappen "Boka Resurs".
4. Applikationen visar formuläret där ett nytt resursbokning kan skapas.

#### B: Ange resursbokningsuppgifter
1. Applikationen visar tydligt vilka fält som krävs för att spara en resursbokning.
2. Användaren väljer en kund i Select-menyn.
3. Applikationen visar inte längre en röd markering vid kundfältet.
4. Användaren anger en starttidpunkt som är efter sluttidpunkten.
5. Applikationen autokorrigerar detta så att sluttidpunkten är efter starttidpunkten.
6. Användaren väljer en resurs i Select-menyn.
7. Applikationen visar inte längre en röd markering vid lokalfältet.
8. Användaren antal resurser.
9. Applikationen visar inte längre en röd markering vid fältet för antal resurser. Applikationen gör nu knappen "Spara" möjlig för användaren att klicka på.

#### C: Spara resursbokning
1. Användaren trycker på spara-knappen.
2. Applikationen skapar en ny resursbokning och navigerar användaren till en kalendervy där den nya resursbokningen finns med.

### Alternativa aktiviteter
#### C2(a): Applikationen sparar inte resursbokningen, utan meddelar istället att alla resurser redan är bokade under denna tidpunkt.
1. Användaren väljer en annan tidpunkt eller resurs och sparar igen.

#### B(a): Användaren fyller inte i all nödvändig information
1. Applikationen förhindrar användaren ifrån att klicka på Spara-knappen.
2. Användaren fyller i all nödvändig information tills Spara-knappen blir möjlig att klicka på.

### Huvudflöde
* Aktivitet A
* Aktivitet B
* Aktivitet C

## AF 3: Skapa en måltidsbokning

### Användare
Administrativ personal på församlingsexpeditionen.

### Beskrivning av användningsfall
Användaren ska ha möjlighet att skapa en måltidsbokning.

### Startvillkor
Användaren har loggat in i applikationen. Startsidan visas.

### Slutvillkor
Måltidsbokningen skapas.

### Aktiviteter
#### A: Navigering till formuläret för att skapa måltidsbokningen
1. Användaren trycker på fliken "Boka" som finns på startsidan
2. Applikationen visar nytt innehåll på startsidan.
3. Användaren klickar på knappen "Boka Måltid".
4. Applikationen visar formuläret där en ny måltidsbokning kan skapas.

#### B: Ange måltidsbokningsuppgifter
1. Applikationen visar tydligt vilka fält som krävs för att spara en måltidsbokning.
2. Användaren väljer en kund i Select-menyn.
3. Applikationen visar inte längre en röd markering vid kundfältet.
4. Användaren anger en starttidpunkt som är efter sluttidpunkten.
5. Applikationen autokorrigerar detta så att sluttidpunkten är efter starttidpunkten.
6. Användaren väljer en måltid i Select-menyn.
7. Applikationen visar inte längre en röd markering vid lokalfältet.
8. Användaren antal måltider.
9. Applikationen visar inte längre en röd markering vid fältet för antal resurser. Applikationen gör nu knappen "Spara" möjlig för användaren att klicka på.

#### C: Spara måltidsbokning
1. Användaren trycker på spara-knappen.
2. Applikationen skapar en ny måltidsbokning och navigerar användaren till en kalendervy där den nya måltidsbokningen finns med.

### Alternativa aktiviteter

#### B(a): Användaren fyller inte i all nödvändig information
1. Applikationen förhindrar användaren ifrån att klicka på Spara-knappen.
2. Användaren fyller i all nödvändig information tills Spara-knappen blir möjlig att klicka på.

### Huvudflöde
* Aktivitet A
* Aktivitet B
* Aktivitet C