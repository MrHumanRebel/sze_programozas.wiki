# Alapok
## Függvény
* A függvény egy kódblokk, amely valamilyen műveletet fog végrehajtani. 
* Minden C++ program tartalmaz függvényeket, közülük egy fő (main) függvény van. 

## Egy egyszerű `main` függvény:
```cpp
int main()
{
return 0;
}
```

* Ez az egyszerű main függvény csupán vissza ad egy értéket (0-t) az operációs rendszernek.
* Az `int` (integer = egész számot visszadó) egy függvény típus.

## Függvény felépítése:
* Visszatérési típus (pl. `int`)
* Függvény neve (pl. `main`)
* Zárójelben a függvény paraméterei (pl. `()`, a paraméter lista üres is lehet)
* Függvény test (a függvény testet a kapcsos zárójelen belüli részek adják)

## Az első komplett C++ program:
```cpp
#include <iostream>             // Header (fejléc)
using namespace std;            // Névtér funkció beállítása
int main()                      // Főfüggvény
{                               // Függvény test nyitása
  cout<< "Szevasz világ!";      // Utasítások (cout = kiírás)
  return 0;                     // Visszatérési érték megadás
}                               // Függvény test zárása
```

# Típusok

## Típus
* Meghatározza az adatelem tartalmát és az adatokon lehetséges műveleteket is.
* A típus határozza meg, hogy milyen típusú adatelemről van szó és, hogy milyen műveleteket hajthatunk velük végre.

### Példa
```cpp
int alma;  // Ebben az esetben az alma nevű változó int (integer) típusú.
```

Amikor egy `v` nevű változó típusa `T`, akkor gyakran mondjuk, hogy `v` egy `T` típusú változó, vagy hogy `v` egy `T`.