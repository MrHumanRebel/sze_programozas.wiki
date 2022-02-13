## Az irányítás folyamata:
* Az utasítások általában szekvenciálisan hajtódnak végre.
* Szekvenciáis sorrend:  | Kezdés --> Kijelentés1 --> Kijelentés2 --> Kijelentés3 --> Vége |
## While utasítás:
* A feltételes ciklus olyankor használatos, amikor nem feltétlenül ismert előre, hogy futásidőben hányszor kell a ciklusnak lefutnia.
* Az viszont ismert, hogy milyen feltétel teljesülése esetén kell a programnak tovább futnia vagy leállnia.
* A feltétel teljesülését vizsgálhatjuk a ciklusfejben vagy a ciklusvégben is; a különbség abban fog állni, hogy legalább egyszer lefut-e a ciklus.

## Felépítése:
![alt text](https://i.imgur.com/32hSBYN.png)
```
Ismételd, amíg a feltétel igaz
  utasítások
ciklus vége
```
## 1. Példa kód elemzéssel
```cpp
#include <iostream>                      //header (fejléc)
using namespace std;                     //használjuk az std névteret
int main()                               //fő függvény
{                                        //függvény test nyitása
  int szám=1;                            //szám változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 1)
  while(szám<=10)                        //while(feltétel), ezesetben, amíg a szám nevű változó kisebb egyenlő, mint 10, addig ismétli magát a ciklus. 
    {                                    //while ciklus nyitása
    cout<<"Hello, szia"<<endl;           //végrehajtandó utasítás, kiírja, hogy "Hello, szia"
    szám=szám+1                          //a kiírás után megnöveli a szám változót 1-el.
    }                                    //while ciklus zárása, amint a szám változó nagyobb lesz mint 10, véget ér a ciklus, véget ér a program.
  return 0;                              //visszatérési érték
}                                        //függvény test zárása
```
## 2. Példa kód elemzéssel
```cpp
#include <iostream>                      //header (fejléc)
using namespace std;                     //használjuk az std névteret
int main()                               //fő függvény
{                                        //függvény test nyitása
  int szám=1, össz=0;                    //szám változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 1)
  while(szám<=10)                        //while(feltétel), ezesetben, amíg a szám nevű változó kisebb egyenlő, mint 10, addig ismétli magát a ciklus. 
    {                                    //while ciklus nyitása
    össz += szám;                        //végrehajtandó utasítás, az össz változóhoz értékéhez hozzá adja a szám változó értékét.
    szám++;                              //végrehajtandó utasítás, megnöveli a szám változót 1-el.
    }                                    //while ciklus zárása, amint a szám változó nagyobb lesz mint 10, véget ér a ciklus, véget ér a program.
  cout<<"A számok összege"<<össz<<endl;  //kiírja a számok összegét, miután véget ér a ciklus.
  return 0;                              //visszatérési érték
}                                        //függvény test zárása
```


