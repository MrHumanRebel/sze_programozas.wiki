## `If` utasítás
*Az `if` utasítást akkor használjuk egy kódblokk végrehajtására, ha egy bizonyos feltétel teljesül.
## Felépítése:
![alt text](https://i.postimg.cc/pT5zwy61/ifutasitas.png)
```
if(feltétel)
  {
  // ez hajtódik végre, ha a feltétel igaz.
  }
else
  {
  // ez hajtódik végre, ha a feltétel hamis.
  }
```
## 1. Példa kód elemzéssel
```cpp
#include <iostream>                                 //header (fejléc)
using namespace std;                                //használjuk az `std` névteret

int main()                                          //fő függvény
{                                                   //függvény test nyitása
  int szám=0;                                       //`szám` változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 0)
  cout<<"Adjon meg egy számot: "<<endl;             //kiírás a felhasználó számára 
  cin>>szám;                                        //`szám` változó bekérése
  if(szám>10)                                       //`if` utasítás feltétele 
    {                                               //`if` utasítás nyitása
    cout<<"A szám nagyobb 10-nél.";                 //ha a megadott `szám` változó kisebb mint 10, akkor ez a kiírás lép érvénybe
    }                                               //`if` utasítás zárása
  return 0;                                         //visszatérési érték
}                                                   // függvény test zárása
```
## 2. Példa kód elemzéssel
```cpp
#include <iostream>
using namespace std;

#include <iostream>                                 //header (fejléc)
using namespace std;                                //használjuk az `std` névteret

int main()                                          //fő függvény
{                                                   //függvény test nyitása
  int szám=0;                                       //`szám` változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 0)
  cout<<"Adjon meg egy számot: "<<endl;             //kiírás a felhasználó számára 
  cin>>szám;                                        //`szám` változó bekérése
  if(szám>10)                                       //`if` utasítás feltétele 
    {                                               //`if` utasítás nyitása
    cout<<"A szám nagyobb 10-nél.";                 //ha a megadott `szám` változó nagyobb mint 10, akkor ez a kiírás lép érvénybe
    }                                               //`if` utasítás zárása
  else                                              //`else` utasítás
    {                                               //`else` utasítás nyitása
    cout<<"A szám kisebb vagy egyenlő 10-zel.";     //ha a megadott `szám` változó kisebb vagy egyenlő mint 10, akkor ez a kiírás lép érvénybe
    }                                               //`else` utasítás zárása
  return 0;                                         //visszatérési érték
}                                                   // függvény test zárása
```