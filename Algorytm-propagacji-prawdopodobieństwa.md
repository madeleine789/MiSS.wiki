Wprowadźmy następujące oznaczenia:

* `Pi(n)` - prawdopodobieństwo pozostania intruza w pomieszczeniu po n-tym kroku
* `Ti,j(n)`- prawdopodobieństwo przyjścia intruza z i-tego do j-tego pomieszczenia po n-tym kroku, Ti,j(0)=0
* `Di(n)`- prawdopodobieństwo wykrycia intruza przez roboty znajdujące się w i-tym pomieszczeniu w n-tym kroku

Ideę zależności prawdopodobieństw określa pseudo-równanie:

`Pc(n) = Pc(n-1) + (suma po i sąsiadujących z c)Ti,c(n-1) - Dc(n) - (suma po i sąsiadujących z c)Tc,i(n)`


Dc oraz Tc,i są funkcjami bieżącego Pc, dlatego pseudokod wyliczenia Pc(n) wygląda następująco:

`Dane: Pc(n-1) i Ti,c(n-1)`

```
// wylicz prawdopodobieństwo zostania lub przyjścia do pokoju
Ptmp := Pc(n-1) + Ti,c(n-1)
// wylicz i uwzględnij prawdopodobieństwo wykrycia
Dc(n) := Dc(Ptmp)
Ptmp := Ptmp - Dc(n)
// wylicz i uwzględnij prawdopodobieństwo opuszczenia pokoju
Tc,i(n) := Tc,i(Ptmp)
Ptmp := Ptmp - Tc,i(n)  
Pc(n) := Ptmp
```

Fakt, że do obliczenia Pi oraz Ti,j potrzebne są jedynie wartości z poprzednich kroków zapewnia, że wartości dla kolejnych kroków są zawsze możliwe do wyznaczenia, dla dowolnych poprawnych danych wejściowych.

Powyższe zależności nie uwzględniają odległości między pokojami. Wprowadzenie czasu przejścia (długości krawędzi w grafie) wymaga opóźnienia propagacji Ti,j o długość krawędzi.