## Założenia

Aby przeprowadzić symulację, konieczne są dane dotyczące rozkładu pomieszczeń, drzwi i odległości między nimi, a także mechanizm przemieszczania się ochroniarzy. Poniżej przedstawiono opis danych wejściowych i wyjściowych, czyli rozkładu prawdopodobieństwa wystąpienia intruza w zależności od czasu.

### Dane wejściowe statyczne - opis budynku

Dany jest opis budynku w postaci grafu połączeń między pomieszczeniami. Graf ten jest:

* skierowany - nie wszystkie połączenia umożliwiają przejście w obu kierunkach,
* ważony - długość krawędzi odpowiada czasowi przejścia między pomieszczeniami,
* spójny - z każdego pomieszczenia istnieje ścieżka do dowolnego innego pomieszczenia.

Wierzchołkami grafu są punkty centralne pomieszczeń oraz drzwi. Waga krawędzi między wierzchołkami oznacza czas przejścia między nimi. Ponadto każdą krawędź opisuje prawdopodobieństwo przejścia intruza. Intruz może pozostać w miejscu - taka akcja możliwa jest jeżeli prawdopodobieństwa opuszczenia pokoju poszczególnymi krawędziami nie sumują się do 1.

Elementem danych wejściowych jest także stan początkowy obecności intruza w budynku, ilustrowany przez rozkład prawdopodobieństwa - każdy węzeł typu pomieszczenie posiada wartość oznaczającą, z jakim prawdopodobieństwem intruz znajduje się w nim w chwili początkowej.

### Dane wejściowe dynamiczne - opis ruchu ochroniarzy

Dany jest stan początkowy ochroniarzy w budynku - dla każdego ochroniarza przypisano węzeł typu pomieszczenie, w którym znajduje się on przed rozpoczęciem symulacji.

Ponadto dany jest algorytm ruchu ochroniarzy. Dla zadanego stanu grafu i pozycji ochroniarza zwraca on węzeł, do którego ochroniarz ma się przemieścić. Możliwy jest zarówno ruch do sąsiedniego pomieszczenia, jak i pozostanie w miejscu. 

### Dane wyjściowe

Jako wynik symulacji zwracany jest dla dowolnego momentu opis prawdopodobieństwa wystąpienia intruza w danym wierzchołku.

## Działanie symulacji
### Ruch ochroniarza
    
Działanie ochroniarza polega na wykonywaniu w cyklu dwóch rodzajów akcji: ruch do dowolnego sąsiadującego wierzchołka lub oczekiwanie (postój) przez wybrany okres czasu. Wybór akcji określa funkcja zdefiniowana na potrzeby konkretnej symulacji. 

### Oddziaływanie ochroniarza na prawdopodobieństwo wystąpienia intruza

Obecność ochroniarza redukuje prawdopodobieństwo obecności intruza w danym pomieszczeniu o określony procent w każdym kwancie czasu. Prawdopodobieństwo to nigdy nie wynosi 0 ani 1. Czas przebywania ochroniarza jest liczony od momentu przejścia przez drzwi.