## Az irányítás folyamata:
* Az utasítások általában szekvenciálisan hajtódnak végre.
* Szekvenciáis sorrend:  | Kezdés --> Kijelentés1 --> Kijelentés2 --> Kijelentés3 --> Vége |
## While utasítás:
* **A while utasítás ismételten végrehajtja a kód egy részét, mindaddig amíg az adott feltétel igaz!**
## Felépítése:
![alt text](https://i.imgur.com/32hSBYN.png)
## 1. Példa kód elemzéssel
```
#include <iostream>                      //header (fejléc)
using namespace std;                     //használjuk az std névteret
int main()                               //fő függvény
{                                        //függvény test nyitása
  int szám=1;                            //szám változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 1)
  while(szám<=10)                        //while(feltétel), ezesetben, amíg a szám nevű változó kisebb egyenlő, mint 10, addig ismétli magát a ciklus. 
  {                                      //while ciklus nyitása
    cout<<"Hello, szia"<<endl;           //végrehajtandó utasítás, kiírja, hogy "Hello, szia"
    szám=szám+1                          //a kiírás után megnöveli a szám változót 1-el.
  }                                      //while ciklus zárása, amint a szám változó nagyobb lesz mint 10, véget ér a ciklus, véget ér a program.
  return 0;                              //visszatérési érték
}                                        //függvény test zárása
```
## 2. Példa kód elemzéssel
```
#include <iostream>                      //header (fejléc)
using namespace std;                     //használjuk az std névteret
int main()                               //fő függvény
{                                        //függvény test nyitása
  int szám=1, össz=0;                    //szám változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 1)
  while(szám<=10)                        //while(feltétel), ezesetben, amíg a szám nevű változó kisebb egyenlő, mint 10, addig ismétli magát a ciklus. 
  {                                      //while ciklus nyitása
    össz += szám;                        //végrehajtandó utasítás, az össz változóhoz értékéhez hozzá adja a szám változó értékét.
    szám++;                              //végrehajtandó utasítás, megnöveli a szám változót 1-el.
  }                                      //while ciklus zárása, amint a szám változó nagyobb lesz mint 10, véget ér a ciklus, véget ér a program.
  cout<<"A számok összege"<<össz<<endl;  //kiírja a számok összegét, miután véget ér a ciklus.
  return 0;                              //visszatérési érték
}                                        //függvény test zárása
```


