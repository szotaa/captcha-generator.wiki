## Main.java

### Lista pól:

1. private Stage primaryStage
2. private BorderPane rootLayout

### Lista metod:

1.  public static void main(String[] args)
2.  public void start(Stage primaryStage)
3.  public void stop()
4.  private void initRootLayout()
5.  private void showCaptchaOverview()


### Działanie


Main jest główną klasą zawierającą metode _public static void main(String[] args)_ wykonywaną bezpośrenio po uruchomieniu programu. W metodzie tej nastepnie wywoływana jest metoda _launch(args)_ uruchamiająca interfejs użytkownika i powodująca wykonanie metody _public void start(Stage primaryStage)_ która ustawia pole primaryStage na argument otrzymany z JVM ( zawiera on "windowsowe" okno), nadaje tytuł tego okna na nazwę programu i ustawia jego ikonę na plik icon.jpg znajdujący się w katalogu resources. Następnie wywołuje on metodę _private void initRootLayout()_ która wczytuje plik _RootLayout.fxml_ z katalogu view (zawiera on informacje o wyglądzie głównej sceny, w tym wypadku jedynie paska narzędzi)
i ustawia go jako scene dla primaryStage i wyswietla primaryStage. Kolejną wywołaną metodą jest _private void showCaptchaOverview()_ która wczytuje layout _CaptchaOverview.fxml_ z katalogu view i utawia go na środku rootLayout. Jest to układ zawierający przyciski, rozwijane listy i miejsce na wpisywanie informacji opisane dalej.

Metoda _public void stop()_ jest wykonywana przez JVM w momencie zamkniecia programu i usuwa ona wszystkie pliki tymczasowe (temp.bmp).


