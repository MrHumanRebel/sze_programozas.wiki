## `Else if` utasítás
* Az `else if` utasítás egy új feltétel megadására szolgál.
## Felépítése:
![alt text](https://i.postimg.cc/vTFhXCvj/elseifutasitas.png)
```
if(feltétel1)
  {
  // ez hajtódik végre, ha a feltétel1 igaz.
  }
else if(feltétel2)
  {
  // ez hajtódik végre, ha a feltétel1 hamis és a feltétel2 igaz.
  }
else
  {
  // ez hajtódik végre, ha a mind a két feltétel hamis.
  }
```
## Példa kód elemzéssel
```cpp
#include <iostream>
using namespace std;

#include <iostream>                                 //header (fejléc)
using namespace std;                                //használjuk az std névteret

int main()                                          //fő függvény
{                                                   //függvény test nyitása
  int szám=0;                                       //szám változó deklarálása (int=egész) (a mi esetünkben a szám változó értéke 0)
  cout<<"Adjon meg egy számot: "<<endl;             //kiírás a felhasználó számára 
  cin>>szám;                                        //szám változó bekérése
  if(szám>10)                                       //if utasítás feltétele 
    {                                               //if utasítás nyitása
    cout<<"A szám nagyobb 10-nél.";                 //ha a megadott szám változó nagyobb mint 10, akkor ez a kiírás lép érvénybe
    }                                               //if utasítás zárása
  else if(szám>10)                                  //else if utasítás feltétele
    {                                               //else if utasítás nyitása
    cout<<"A szám kisebb 10-nél.";                  //ha a megadott szám változó nagyobb mint 10, akkor ez a kiírás lép érvénybe
    }                                               //else if utasítás zárása
  else                                              //else utasítás
    {                                               //else utasítás nyitása
    cout<<"A szám kisebb vagy egyenlő 10-zel.";     //ha a megadott `szám` változó egyenlő 10-zel, akkor ez a kiírás lép érvénybe
    }                                               //else utasítás zárása
  return 0;                                         //visszatérési érték
}                                                   // függvény test zárása
```