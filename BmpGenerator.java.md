## BmpGenerator.java


###  Lista pól:

* _brak_

### Lista metod: 

1. public static String buildOutput(String numOfDigits, String messValue)

### Opis działania:

Metoda _public static String buildOutput(String numOfDigits, String messValue)_ przyjmuje dwa argumenty:

* String numOfDigits określa ile liczb chce wygenerowac użytkownik, spodziewane wartosci to liczby calkowite z zakresu 1 - 10 wyrazone w postaci zmiennej typu String.

* String messValue określa poziom rozmycia, spodziewane wartosci to 0, 1000, 3000, 5000, 7000 pojawiające się gdy użytkownik wybierze odpowiadającą wartość rozmycia w Spinnerze blur: None, Low, Medium, High, Unreadable.


Metoda ta jest połączeniem pomiędzy CaptchaGenerator.java a CaptchaGenerator.exe i przy uzyciu klasy Process wysyła żądanie do naszego .exe przekazując mu argumenty takie aby .exe wygenerował odpowiedni obraz. Następnie klasa process czeka na zakończenie procesu generowania ( _process.waitFor()_ ) i pobiera wygenerowany kod w postaci Stringa przy uzyciu klasy BufferedReader i zwraca go.


   







