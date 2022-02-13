# Az `iostream` könyvtár
* Az `iostream` könyvtár szolgálja a kimenet és bemenet kezelését.
* `iostream` = `InputOutputStream`, ez a standard könyvtár része.
* iostream szétbontása:
  * `istream` -> Input Stream
  * `ostream` -> Output Stream
* Stream: egy bemeneti/kimeneti eszközről beolvasott vagy beírt karaktersorozat.
## `Istream` használata feltételként

`while(cin>>érték)`
* Amikor `istream` -et használunk feltételként, annak az adatfolyamnak az állapotát fogjuk tesztelni, amely a `cin`-nek az állapota.
* Ha az adatfolyam érvényes (vagyis nem ad hibaüzenetet) akkor a teszt sikeres.

## Példakód, elemzéssel
### A feladat:
* Kérjük meg a felhasználót, hogy adjon meg számokat (mi nem tudjuk hányat ad majd meg), majd adjuk össze őket a programunk segítségével.
* Egészen addig kérjük be a számokat amíg, egy nem szám karaktert adnak meg. 

```cpp
#include <iostream>                          //header (fejléc)
using namespace std;                         //használjuk az std névteret

int main()                                   // fő függvény
{                                            // függvény test nyitása
  int össz=0, ertek=0;                       // `össz` és `ertek` változók deklartálása
  while(cin>>ertek){                         // while ciklus indítása, istream feltétele, bemenet figyelése
    össz+=ertek;                             // `össz` változóhoz hozzá adja az `ertek` változó értékét.
  }                                          // while ciklus zárása.
  cout<<"Az összeg= "<<össz<<endl;           // kiírás, "Az összeg=" string után az `ertek` változó értékét írja ki.
  return 0;                                  // visszatérési érték.
}                                            // függvény test zárása.
```
## 1. Teszt (bemenetek space-el elválasztva)
* A példa bemenete:
  * 1 2 3 4 5 k
* A példa kimenete:
  * Az összeg= 15
## 2. Teszt (bemenetek enter-el elválasztva)
* A példa bemenete:
  * 1
  * 2
  * 3
  * 4
  * 5
  * k
* A példa kimenete:
  * Az összeg= 15

**Ebben az esetben teljesen mindegy, hogy a bemenetek enterrel, vagy space-el vannak elválasztva, mivel a bemenetet egészen addig figyeli a rendszer, amíg nem megfelelő értéket kap, az enter illetve a space ezt nem befolyásolja.**