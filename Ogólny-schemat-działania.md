# Budowa programu

CaptchaGenerator składa się z dwóch plików:

### 1. CaptchaGenerator.jar

Jest to plik uruchamiany przez uzytkownika, zawiera on intefejs użytkownika ( UI ) napisany w Java 8 SE z wykorzystaniem frameworka JavaFX, zaimplementowanym zgodnie z wzrocem projektowym Model View Controller (MVC). Tutaj użytkownik wybiera ilość cyfr jakie maja zostać wygenerowane (1 - 10), ich rozmycie (blur) mogący przyjąć następujące wartości:

* None (brak)
* Low (niskie)
* Medium (średnie)
* High (wysokie)
* Unreadable (nieczytelne)

Następnie po kliknięciu przycisku generate zostanie wyswietlony wytworzony obraz. 
Uzytkownik moze spróbować go przepisac w pole "try captcha" i po kliknięciu 'try' zostanie wyswietlony symbol informujący czy kod został przepisany poprawnie. Guzik save służy do wyeksportowania obrazu do 256 kolorowej bitmapy.

Na pasku akcji znajduje się lista App w ktorej znajdziemy następujące pola:

* About 

   Wyswietla informacje o autorach.

* Exit

   Konczy działanie programu.


Plik .jar umozliwia debugowanie programu, aby to uczynic nalezy go uruchomic z wiersza polecen tak aby bylo widac wydruki z konsoli z metody "System.out.println()" Rekomendowana metoda to utworzenie pliku .bat z nastepującymi poleceniami w srodku:



_java -jar %~dp0CaptchaGenerator.jar %*_

_pause_



i uruchomienie go w tym samym katalogu co plik CaptchaGenerator.jar


### 2. CaptchaGenerator.exe

Jest to "silnik" programu, generuje on bitmapy o parametrach przekazanych przez argumenty i zwraca wygenerowany kod w postaci łańcucha znaków ( tak aby umożliwic późniejszą weryfikacje czy użytkownik przepisał poprawnie ).



