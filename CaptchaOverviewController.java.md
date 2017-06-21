## CaptchaOverviewController.java
### Lista pól:


* private Spinner<Integer> numOfDigits
* private ComboBox<String> blur
* private TextField captcha
* private ImageView imageView
* private Label result
* private Label welcomeText
* private String response

### Lista metod:

1. private void initialize()
2. private void handleGenerate()
3. private void handleSave()
4. private void handleTry()


### Opis działania:

Metoda _private void initialize()_ jest wywoływana przez JVM bezposrednio po załadowaniu CaptchaOverview.fxml i sprawdza czy plik .exe znajduje sie w tym samym katalogu co plik .jar. Jesli nie przerywa dzialanie programu wyswietlajac błąd.


Metoda _private void handleGenerate()_ jest wywoływana gdy uzytkownik wcisnie przycisk Generate. Pobiera ona wybrane wartosci i wywoluje metode_ BmpGenerator.buildOutput(String, String)_ uwzywajac pobranych wartosci jako argumentow. Wynik przypisuje do pola response (wynikiem jest wygenerowany kod captcha w postaci String'a - niezbedne do pozniejszej weryfikacji czy uzytkownik poprawnie przepisal kod. Po wiecej informacji zajrzyj do opisu klasu BmpGenerator.java )
i wyswietla obrazek wygenerowany przez .exe.

Metoda _private void handleSave()_ jest wywoływana gdy uzytkownik wcisnie przycisk Save i służy do zapisywania wygenerowanych obrazków. Zapisuje je w postaci kodCaptcha_captcha.bmp. Metoda przred zapisem sprawdza czy plik o danej nazwie istnieje, jesli tak pyta sie czy nadpisac jesli nie zapisuje uzytkownika informujac go o miejscu zapisu i nazwie pliku.

Metoda _private void handleTry()_ jest wywoływana gdy uzytkownik wcisnie przycisk Try i służy do sprawdzenia czy uzytkownik poprawnie przepisal kod Captcha porownujac to co wpisal z polem response. W zaleznosci od poprawnosci przepisania wyswietlany jest symbol ✓ lub ✘. Gdy uzytkownik spróbuje kod captcha przed wygenerowaniem go, zostanie poproszony o uprzednie wygenerowanie kodu.
