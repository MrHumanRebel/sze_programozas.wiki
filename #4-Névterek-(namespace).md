# Mi az a névtér?
* A névtér egy deklaratív régió, amely hatókört biztosít a benne lévő azonosítóknak (típusok, függvények, változók, stb... nevei).
* A névterek a kód logikai csoportokba rendezésére és a névütközések megelőzésére szolgálnak, amelyek különösen akkor fordulnak elő, ha a kód több könyvtárat tartalmaz
* pl: `std::cout` - a `cout` a szabványos könyvtárban van deklarálva.
* A névtér egy olyan régi, amely megadja az azonosító hatókörét.
## Az std névtér:
* Nem írthatunk egy kódban simán `cin`-t vagy `cout`-ot, mivel az `std` névtér alá tartoznak, ezért `std::cin`-t és `std::cout`-ot kell használnunk.
* Ezzel sokkal több karaktert kell használunk és nagyobb a hibaéehetőség is.
## Névterek deklarálása
* A 'using' deklaráció lehetővé teszi, hogy a névtérből származó nevet használjuk anélkül, hogy a nevet `névtér_neve::prefixum` előtaggal minősítenénk.
## 1. Példa kód elemzéssel.

```cpp
#include <iostream>                     //header (fejléc)
using std::cout;                        /*"használjuk a szabványos könyvtár cout-ját", mivel a program tudja, hogy a szabványos könyvtár cout-járól van 
                                          szó ezért ezt fogja használni.*/
int main()                              //fő függvény
{                                       //függvény test nyitása
  cout<<"Adjon meg egy számot: ";       /*mivel tudattuk a rendszerrel, hogy a szabványos könyvtárból származó cout-ot használjuk, ezért itt nem kell 
                                          kitenni az std:: előtagot. */                 
  int n1=0;                             //változó deklarálása (int=egész)
  std::cin>>n1;                         /*bekért érték eltárolása n1-be, a cin elé még kötelező az std::, mivel nem mondtuk meg a névtérben, hogy ő 
                                          melyik könyvtár hatókörébe tartozik.*/ 
  cout<<"A megadott szám: "<<n1;        //a megadott szám kiírása
return 0;                               //visszatérési érték
}                                       //függvény test zárása

``` 
## 2. Példa kód elemzéssel.

```cpp
#include <iostream>                      //header (fejléc)
using std::cin;                          /*"használjuk a szabványos könyvtárból a cin,cout,endl prefixumokat, mivel a program tudja, hogy a szabványos 
                                         könyvtárból a cin,cout,endl prefixumokról van szó, ezért ezt fogja használni.*/
using std::cout;
using std::endl;

int main()                               //fő függvény 
{                                        //függvény test nyitása
  cout<<"Adj meg egy számot:"<<endl;     /*mivel tudattuk a rendszerrel, hogy a szabványos könyvtárból származó cout-ot és endl-t használjuk, ezért itt 
                                           nem kell kitenni az std:: előtagot.*/
  int n1=0;
  cin>>n1;                               //változó deklarálása (int=egész)
  cout<<"A megadott szám: "<<n1;         /*mivel tudattuk a rendszerrel, hogy a szabványos könyvtárból származó cout-ot használjuk, ezért itt 
                                           sem kell kitenni az std:: előtagot.*/
  return 0;                              //visszatérési érték
}                                        //függvény test zárása


Probléma: minden egyes használt névhez (pl: cin,cout,endl) meg kell adnunk a névteret, tehát nem vagyunk előrébb ha ezt a módszert használjuk.
Megoldás: használjuk ezek összefoglalóját: using namespace std;
```
## 2. Példa kód using namespace std; -vel.
```cpp
#include <iostream>                      //header (fejléc)
using namespace std;                     //használjuk az std névteret

int main()                               //fő függvény 
{                                        //függvény test nyitása
  cout<<"Adj meg egy számot:"<<endl;     /*mivel tudattuk a rendszerrel, hogy a szabványos könyvtárt használjuk, ezért itt 
                                           nem kell kitenni az std:: előtagot.*/
  int n1=0;
  cin>>n1;                               //változó deklarálása (int=egész)
  cout<<"A megadott szám: "<<n1;         /*mivel tudattuk a rendszerrel, hogy a szabványos könyvtárt használjuk, ezért itt 
                                           sem kell kitenni az std:: előtagot.*/
  return 0;                              //visszatérési érték
}                                        //függvény test zárása
```