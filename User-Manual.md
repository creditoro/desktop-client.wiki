## Brug af applikationen
### Søg efter produktioner og kanaler
Når man kører programmet, starter man på [forsiden](https://gyazo.com/50b4e9502c302ed0ee02c319bac26cf6). Her har man mulighed for at søge efter produktioner eller kanaler ved hjælp af søgefeltet i midten af skærmen, samt at vælge om det er en produktion eller en kanal man vil søge efter i choiceboksen til højre.  

Man kan også, hvis man ikke har noget at søge efter, trykke på 'burgermenuen' i øverste venstre hjørne. Dette giver  [denne sidemenu](https://gyazo.com/ad2b055dd4423d04910e019d405d9a9e), hvor man kan trykke på enten kanaler eller programmer.  

Hvis man trykker på programmer, kommer man frem til [dette view](https://gyazo.com/d263922a90fe7a7eea5759d58468ff78). Her ser man en scrollbar liste, med alle programmer i programmet. Der er mulighed for at søge i programmerne, både efter bogstav og søgekritierie i søgefeltet. Ydermere er det muligt at sortere programmerne i alfabetisk og omvendt alfabetisk rækkefølge.  

Hvis man har lyst til at se krediteringerne for et program, kan man trykke på disse. Dette tager en videre til [dette view](https://gyazo.com/cfc571ef2349c99ed2c36b9a9fe6442b).

### Log ind for flere funktioner
Hvis man har lyst til at logge ind for at tilføje, opdatere eller slette en kreditering, kan man trykke på logoet i øverste venstre hjørne. Man kommer nu tilbage på forsiden hvor man i øverste højre hjørne har mulighed for at trykke på en 'log ind' knap. Dette bringer en videre til [dette view](https://gyazo.com/0df8156d084972925532141a6d61bbe5). Hvis man bruger kontooplysningerne: _*string@string.dk*_ og _*string*_ kan man logge ind som systemadministrator.  

Man bliver nu redirected til forsiden, hvor man kan bruge enten søgefeltet eller sidemenuen til at navigere rundt. Hvis man trykker på 'Kanaler' i sidemenuen, bliver man ført hen til [et view](https://gyazo.com/f51c4e2f0b0e462486ad1f14630633ce), hvor man kan se alle kanalerne i programmet. Man kan her søge ligesom i programmerne. Hvis man trykker på en kanal, kan man se de produktioner der høre til den specifikke kanal. Hvis man trykker på et af programmerne, kommer man frem til samme view som hvis man gik ind på et program fra 'Program' viewet. Her har man muligheden for at trykke på 'plus' knappen, for at redigere krediteringerne. Man kommer frem til [dette view](https://gyazo.com/9084cfcfc95b94d74bfee2b6fab2a2e6). Her har man mulighed for at tilføje en ny kreditering, vælge en allerede eksisterende kreditering og slette den, eller slette alle krediteringer for programmet.  

Man har mulighed for at importere krediteringer fra en .txt filer, hvor format skal følge [dette eksempel](https://github.com/creditoro/desktop-client/blob/master/importTestFile.txt). Man har også mulighed for at eksportere krediteringerne.



## How do I compile?
In order to compile the program you need to have [Maven](https://maven.apache.org/install.html) installed and Java JDK version 13 (either [Oracle's JDK 13](https://www.oracle.com/technetwork/java/javase/downloads/jdk13-downloads-5672538.html) or [OpenJDK 13](https://openjdk.java.net/projects/jdk/13/))

`mvn package --file pom.xml`

### How do I run the program?
`java -jar /path/to/program.jar`

### Mentions
This project uses an implementation of the MVVM design pattern as taught by [@Troels Mortensen](https://github.com/TroelsMortensen) in his [video series](https://www.youtube.com/watch?v=rLRcyshTKwQ&list=PL5I0mJDB37i80IfjquADX-ioSrZ3BHPxz). 