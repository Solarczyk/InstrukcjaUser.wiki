# Konfigurowanie środowiska deweloperskiego w Visual Studio Code
Ta dokumentacja prezentuje jak skonfigurować program Visual Studio Code do pracy w wybranych językach programowania. 







# Konfiguracja środowiska dla języka Java
Zanim przejdziemy do działań bezpośrednio w programie musimy pobrać Java Development Kit (JDK). Jest to oprogramowanie udostępniające środowisko niezbędne do pracy w tym języku. Poniżej podane zostały polecane przez twórców VSCode źródła, z którym możemy pobrać JDK:
* [Oracle Java SE](https://www.oracle.com/java/technologies/javase-downloads.html)
* [Amazon Corretto](https://aws.amazon.com/corretto)
* [Azul Zulu](https://www.azul.com/downloads/?package=jdk#zulu)
* [Eclipse Adoptium's Temurin](https://adoptium.net/)
* [IBM Semeru Runtimes](https://developer.ibm.com/languages/java/semeru-runtimes)
* [Microsoft Build of OpenJDK](https://www.microsoft.com/openjdk)
* [Red Hat build of OpenJDK](https://developers.redhat.com/products/openjdk/download)
* [SapMachine](https://sapmachine.io/)
Następnie możemy przystąpić do konfiguracji w aplikacji

## Instalacja rozszerzeń
Aby język działał w programie VSCode potrzebne nam będą odpowiednie rozszerzenia. Najprostszym sposobem będzie instalacja paczki rozszerzeń [Extension Pack for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack), która zawiera wiele przydatnych wtyczek do pracy w tym środowisku. Aby ją zainstalować należy:
1. **Wejść do menu rozszerzeń w aplikacji**
![ext-menu](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/da6292f9-c0f1-4955-af8a-0c6deecb4936)

2. **Wybierz wtyczkę i zainstaluj ją**
(Wybierając wtyczkę upewnij się, że pochodzi ona od firmy Microsoft)
![ext-dwn](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/2ea85dd5-eb2d-41f1-907b-015801eebaca)

Gdy strona wtyczki będzie wyglądać tak, to proces instalacji przebiegł pomyślnie
![ext-done](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/83ca6ed5-2a6c-4d7e-9480-e69f1c347f5f)

## Tworzenie nowego projektu
Po wykonaniu powyższych kroków możemy założyć nowy projekt. Aby to zrobić wpisz w pasku wyszukiwania `>java`, a następnie kliknij w _create java project_
![java_proj](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/ef5f7d15-669d-4e07-81df-4c971a4bbf99)

Nastepnie zaznaczamy opcję jedną z podanych opcji. W przypadku tego tutorialu będzie to opcja **No Build Tools**. Po wybraniu tej opcji wyświetli się okienko wyboru lokalizacji projektu. Jeżeli nie wybierzemy żadnego folderu, VSCode poprosi nas o wpisanie nazwy projektu w pasku, którego używaliśmy wcześniej.
Jeżeli wszystko pomyślnie przeszło struktura projektu powinna wyglądać tak:

![java-end](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/45a0753f-2a83-4aa5-84ae-362568c117ea)

Teraz możesz swobodnie pracować w języku java w Visual Studio Code.

# Konfiguracja środowiska dla języka C/C++
Podobnie jak w poprzednim języku wymagane są działania poza aplikacją. Musimy pobrać interpreter pythona, który dostępny jest na [oficjalnej stronie pythona](https://www.python.org/downloads/).