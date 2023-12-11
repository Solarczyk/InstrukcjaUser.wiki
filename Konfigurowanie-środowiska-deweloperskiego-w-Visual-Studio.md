Ta dokumentacja prezentuje jak skonfigurować program Visual Studio Code do pracy w wybranych językach programowania. Prezentowany będzie tutorial dla języka **Java**, **Python** oraz **C#**. Tutorial zakłada, że użytkownik posiada już program _Visual Studio Code_ zainstalowany na swojej maszynie.



# Konfiguracja środowiska dla języka Python
Podobnie jak w poprzednim języku wymagane są działania poza aplikacją. Musimy pobrać interpreter pythona, który dostępny jest na [oficjalnej stronie pythona](https://www.python.org/downloads/).

Po instalacji możemy upewnić się o pomyślności instalacji wpisując w wierszu poleceń komendę `py -3 --version`
![py-cmd](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/b201ad9e-b423-4c6a-ae60-3db5fb6d48e9)
Teraz możemy przejść do VSCode by kontynuować konfigurację

## Instalacja rozszerzeń
Aby python poprawnie działał w aplikacji Visual Studio Code potrzebne nam będzie odpowiednie rozszerzenie. Aby poprawnie je zainstalować należy:

1. **Wejść do menu rozszerzeń w aplikacji**
![ext-menu](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/c782476d-04aa-43d1-8bc7-06f5b5745cc4)


2. **Wybrać wtyczkę i zainstalować ją**
(Wybierając wtyczkę upewnij się, że pochodzi ona od firmy Microsoft)
![py-ext](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/e9d7f0c5-55cd-42b6-a95c-91224904fe09)

Gdy strona wtyczki będzie wyglądać tak, to proces instalacji przebiegł pomyślnie
![py-done](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/aad3cbc9-ca2a-4aad-81ff-6c92622194b1)

## Tworzenie nowego projektu
Po wykonaniu powyższych kroków możemy założyć nowy folder, w którym znajdować będzie się nasz projekt. Następnie założymy nowe środowisko. Aby to zrobić należy wpisać w pasku wyszukiwania frazę `>python`, a następnie wybrać opcję __Python: Create environment__
![py-env](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/b99cec38-563f-45c9-9249-3e6cc0a10e1f)

Wybieramy opcję **Venv**, a następnie naszą wersję interpretera Python.
![py_sel](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/ba524558-8f48-4365-85ee-b0289cf8c336)

W naszym katalogu powinien się pojawić folder **.venv**. Teraz możemy stworzyć plik z rozszerzeniem .py, w którym będziemy zapisywać kod.
![py-file](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/3a7c0569-c6b5-48ad-8481-7bbd6feeb912)

Teraz możesz swobodnie pracować w języku python w Visual Studio Code.

# Konfiguracja środowiska dla języka C#
Przed podjęciem działań bezpośrednio w aplikacji VSCode należy zaopatrzyć się w `.NET SDK`. Jeżeli nie posiadasz zainstalowanego .NET SDK, to możesz go pobrać z [oficjalnej strony producenta](https://dotnet.microsoft.com/en-us/download).

Następnie możemy przystąpić do konfiguracji w aplikacji

## Instalacja rozszerzeń
Aby język C# działał poprawnie w aplikacji Visual Studio Code, potrzebne nam będzie odpowiednie rozszerzenie. Aby poprawnie je zainstalować należy:

1. **Wejść do menu rozszerzeń w aplikacji**
![ext-menu](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/c782476d-04aa-43d1-8bc7-06f5b5745cc4)

2. **Wybrać wtyczkę i zainstalować ją**
(Wybierając wtyczkę upewnij się, że pochodzi ona od firmy Microsoft)
![csharp-ext](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/b0b4b410-876e-4aa4-ae4e-af6f88da9ab4)

Gdy strona wtyczki będzie wyglądać tak, to proces instalacji przebiegł pomyślnie
![csharp-done](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/00c27b35-5e67-455c-ad44-758d582fa231)

## Tworzenie nowego projektu
Po wykonaniu powyższych kroków możemy założyć nowy folder, w którym znajdować będzie się nasz projekt. Następnie możemy przystąpić do założenia projektu.
Aby to zrobić należy wpisać w pasku wyszukiwania frazę `>NET`, a następnie wybrać opcję __.NET: New Project...__
![csharp-proj](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/352a42a9-c3f7-4703-9f29-45c73579b508)


Następnie wyskoczy nam wiele szablonów projektów. W tym przypadku wybierzemy **Console App**
![csharp-choose](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/a06d0602-3437-402e-81e0-9b12a5806d0c)

Wybieramy nazwę dla naszego projektu oraz folder (domyślny otwarty w VSCode, lub dowolny wybrany przez nas folder). W tym momencie zostanie utworzony dla nas szablon projektu z prostą aplikacją _Hello World!_. Aby uruchomić nasz kod naciskamy klawisz `F5` i wybieramy opcję z `C#`. Naciśniecię tego przycisku ponownie spowoduje ponowne uruchomienie naszego kodu.

Tak wygląda gotowy projekt po uruchomieniu
![csharp-results](https://github.com/Solarczyk/InstrukcjaUser/assets/100097010/05fc56ce-aedc-4e90-99cd-171c30ccbf10)

Teraz możesz swobodnie pracować w języku C# w Visual Studio Code.

# Autor
**Krzysztof Solarczyk 4tp**
* Tel: +48 600 100 100
* e-mail: [krzysztof.solarczyk@zsegw.pl](mailto:krzysztof.solarczyk@zsegw.pl)


