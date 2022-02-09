# Alapok
## Függvény:
* A függvény egy kódblokk, amely valamilyen műveletet fog végrehajtani. 
* Minden C++ program tartalmaz függvényeket, közülük egy fő (main) függvény van. 
## Egyszerű main függvény:

```
int main()
{
return 0;
}
```

* Ez az egyszerű main függvény csupán vissza ad egy értéket (0-át) az operációs rendszernek.
* Az int (intiger=egész számot visszadó) egy függvény típus.

## Függvény felépítése:
* Visszatérési típus (pl:int)
* Függvény neve (pl: main)
* Zárójelben a függvény paraméterei.() (a paraméter lista üres is lehet)
* Függvény test ( a függvény testet a kapcsos zárójelen belüli részek adják.)

## Az első komplett C++ program:

```
#include <iostream>             //Header (fejléc)
using namespace std;            //Névtér funkció beállítása
int main()                      //Fő függvény
{                               //Függvény test nyitása
  cout<<"Szevasz világ!;        //Utasítások (cout=kiírás)
  return 0;                     //Visszatérési érték megadás
}                               //Függvény test zárása
```
# Típusok
## Típus:
* Meghatározza az adatelem tartalmát és az adatokon lehetséges műveleteket is.
* A típus határozza meg, hogy milyen típusú adatelemről van szó és, hogy milyen műveleteket hajthatunk velük végre.
### Példa:
* Amikor egy "v" nevű változó típusa "T", akkor gyakran mondjuk, hogy "v" egy "T" típusú változó, vagy "v" egy "T".
* Példa: int alma  // Ebben az esetben az alma nevű változó int (integer) típusú.