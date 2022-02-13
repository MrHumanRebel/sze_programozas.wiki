## Az irányítás folyamata:
* Az utasítások általában szekvenciálisan hajtódnak végre.
* Szekvenciáis sorrend:  | Kezdés --> Kijelentés1 --> Kijelentés2 --> Kijelentés3 --> Vége |
## For utasítás:
* A számláló ciklus általánosságban olyan elöltesztelő ciklust jelent, amely egy felsorolható típus adott intervallumán léptet végig, speciálisan egész számokon.
* Üres intervallumra nem fut le.

## Felépítése:
![alt text](https://i.imgur.com/zkkMiwP.png)
```
Ismételd, amíg a feltétel igaz
  utasítások
  számláló frissítés
ciklus vége
```
## 1. Példa kód elemzéssel
```cpp
#include <iostream>                      //header (fejléc)
using namespace std;                     //használjuk az std névteret
int main()                               //fő függvény
{                                        //függvény test nyitása
  for(int i=1; i<=10;i++)                //for(i változó deklarálása i=1; amíg i<=10 addig ismétli a programot; i változó növelése 1-el.        
    {                                    //for ciklus nyitása
    cout<<"Hello, szia"<<endl;           //végrehajtandó utasítás, kiírja, hogy "Hello, szia"
    }                                    //for ciklus zárása, amint az i változó nagyobb lesz mint 10, véget ér a ciklus, véget ér a program.
  return 0;                              //visszatérési érték
}                                        //függvény test zárása
```
## 2. Példa kód elemzéssel
```cpp
#include <iostream>                       //header (fejléc)
using namespace std;                      //használjuk az std névteret
int main()                                //fő függvény
{                                         //függvény test nyitása
  int össz=0;                             //szám változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 1)
  for(int i=1;i<=10;i++)                  //for(i változó deklarálása, i=1; amíg i<=10 addig ismétli a programot; i változó növelése 1-el. 
    {                                     //for ciklus nyitása
    össz += i;                            //végrehajtandó utasítás, az össz változóhoz értékéhez hozzá adja az i változó értékét.
    }                                     //for ciklus zárása, amint a szám változó nagyobb lesz mint 10, véget ér a ciklus, véget ér a program.
  cout<<"A számok összege: "<<össz<<endl; //kiírja a számok összegét, miután véget ér a ciklus.
  return 0;                               //visszatérési érték
}                                         //függvény test zárása
```


