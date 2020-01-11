# Så her er et python script til å ta hevn på "slemme datamenn".

### Step 1.
last ned python scriptet via kode tabben til venstre over wikien her. og les comments.

### Step 2.
scriv noe random i feltene
![fyll inn felter](https://i.imgur.com/QX3rnIU.png)

så trykk f12 får å åpne utviklerverktøy i nettleseren. deretter velg nettverk. 
det skal se utt som bildet under
![network tab](https://i.imgur.com/yQXWQil.png)

huk av der det står "preserve log", og klikk registrer. dette gjør vi så vi kan se hvor ting sendes og hva variablene vi skal jobbe med i scriptet må hete.

### Step 4.
du burde få noen filer som kommer opp. hva man får opp er avhengi av hvordan skjema er laget. men her burde du se noe lignende det under.
![network resultat](https://i.imgur.com/OZ4S1xd.png)

her velger jeg saveaccount.php og ser etter Form Data, og Request URL. url pleier og være øverst og form data nederst. 
![url](https://i.imgur.com/S0YUoy8.png)
![variableer](https://i.imgur.com/Rc12MSX.png)

nå har vi alt vi trenger til å fylle inn i python scriptet. så herifra er det bare å fylle inn riktig url i scriptet. og navn på variablene. scriptet vi bruker er alt laget for dette skjemaet.

### Step 5.
så gå i mappen du har scriptet ditt. og åpne en terminal. og skriv 
`python scam.py`
som vist under. dette vill kjøre en fake login like mange ganger som det er navn i navnelisteen vi jobber med, og så stoppe av seg selv.
![kjøring](https://i.imgur.com/8FIlr9V.png)