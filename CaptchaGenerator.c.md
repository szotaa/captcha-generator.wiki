## CaptchaGenerator.c

### Lista funkcji:

1. unsigned char** generateCaptchaPixelArray(int numberOfDigits, int messValue)
2. void writeBMP(unsigned char **pixel_array, int height, int width)
3. int main(int argc, char *argv[])

## Opis działania:

**Funkcja _int main(int argc, char *argv[])_** jest wywoływana bezposrednio po uruchomieniu pliku .exe. Otrzymuje ona dwa argumenty gdzie nas raczej interesuje tylko char *argv[] czyli tablica stringów. Są to argumenty przekazane przez jave gdzie pierwszym stringiem (argv[1]) jest liczba cyfr jakie maja zostac wygenerowane a argv[2] wartością rozmycia.

Funkcja _unsigned char** generateCaptchaPixelArray(int numberOfDigits, int messValue)_ generuje tablice kolorów pixeli. Zawiera ona 10 predefiniowanych tablic o 6400 elementach zawierajacych warosci koloru red pixeli z obrazów o wymiarach 80x80px. Kazda tablica zawiera pixele obrazów przedstawiajacaych graficznie liczby 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. Tablice zostały wygenerowane przy uzyciu nastepującego "mini-programu" napisanego w javie:

    public static void main(String[] args)
    {
        ArrayList<Integer> redList = new ArrayList<>();
        BufferedImage img = null;
        try
        {
            img = ImageIO.read(new File("input.bmp"));
        }
        catch(IOException e)
        {
            System.out.println("Failed to load bitmap!");
        }
        int width = img.getWidth();
        int height = img.getHeight();
        int red;
        int rgb;
        for(int i = 0; i < width; i++)
        {
            for(int j = height - 1; j >= 0; j--)
            {
                rgb = img.getRGB(i, j);
                red = (char)((rgb >> 16) & 0xFF); // konwersja z typu TYPE_INT_ARGB na wartosc r z RGB
                redList.add(red);
            }
        }
        System.out.print("{");
        int num = 0;
        for(int i = 0; i< redList.size() ; i++)
        {
            System.out.print(redList.get(i) +", ");
            num ++;
        }
        System.out.print("};\n" + num);
    }


Drukuje on je w konsoli (przez co program nawet nigdy nie wyszedl poza IDE bo nie bylo takiej potrzeby) skąd metodą kopiuj wklej (pamietajac o usunieciu ostatniego niepotrzebnego przecinka) przenioslem je do C.

Funkcja na początku alokuje dynamicznie pamiec dla tabilicy temp tymczasowo przechowywującej warotsci pixeli. Tablica ta ma wymiary numberOfDigits * 6400 * sizeof(unsigned char) gdzie numberOfDigits to liczba cyfr do wygenerowania, 6400 to liczba pixeli skaldajacych sie na jedna liczbe w postaci graficznej. Następnie program losuje liczby z zakresu 0 - 9 tyle razy ile liczb ma zostac wygenerowanych i kopiuje zawartosc tych tablic do tablicy temp. Zmienna skip upewnia sie liczby nie beda kopiowane w to samo miejsce. 

Nastepnie tworzone jest rozmycie. Generowane sa dwie liczby z zakresu <0, 6399> i te pozycje w tablicy zamieniane sa miejscami. To działanie wykonywane jest tyle razy ile okresla argument messValue. Im wieksza liczba tym wieksze rozmycie bo tym wiecej zamienimy miejscami pixel czarny z bielym (pixel z liczby z pixelem z tła). Poniewaz funckja rand() nie generuje liczb wiekszych niz ~32000 zastosowałem obejscie za kazdym razem dodajac do wygenerowanej liczby j * 6400 gdzie j to pozycja obecnie rozmywanej liczby.

Nastepnie funkcja tworzy dwuwymiarowa tablice output o wymiarach 80 na 80 * numberOfDigits gdzie przepisuje wartosci z tablicy temp ktora potem jest zwalniana. Output jest zwracany i funkcja konczy swe działanie.


**Funckja _void writeBMP(unsigned char **pixel_array, int height, int width)_** zapisuje tablice pixel_array do pliku bmp pamietajac o zapisaniu nagłówka wg nastepującego schematu:

![](https://upload.wikimedia.org/wikipedia/commons/c/c4/BMPfileFormat.png)

Uzywalem zmiennych typu uint32_t itp. aby miec pewnosc co do ich sizeof() wymaganych wg powyzszego schematu. Następnie zapisalem tablice pixeli otrzymana jako argument pixel_array w kolejnosci od lewego dolnego rogu do prawego górnego rogu, kolumna po kolumnie. Nastepnie plik jest zapisywany jako temp.bmp skad dalej obsluguje go java.
