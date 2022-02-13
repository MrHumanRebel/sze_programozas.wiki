## Mi az a komment és miért fontos?
* A kommentek/megjegyzések, olyan programszövegek, amelyeket a fordító figyelmen kívül hagy.
* A kommentek segítik a program sorai közötti tájékozódást az olvasók számára.
## Két féle komment típus létezik:
### // Egysoros megjegyzés
  * Az egysoros megjegyzés dupla per jellel (//) kezdődik és új sorral végződik.
  * A szöveg bármit tartalmazhat, még dupla per jeleket is.
* Példa egysoros megjegyzésre:
```cpp
#include <iostream>
using namespace std;

int main()
{
  cout<<"Ez egy példa szöveg.";
  //Ez egy egysoros komment, amit figyelmen kívül hagy a fordító.
  return 0;
}
``` 
### /* Páros megjegyzés */
* Két határolót használ. (/*  ...  */)
* Ezek a megjegyzések bármit tartalmazhatnak ami nem */ , mivel ez a lezáró határoló.
* Példa egy páros megjegyzésre:
```cpp
#include <iostream>
using namespace std;

int main()
{
  cout<<"Ez egy példa szöveg.";
  /*Ez egy páros komment.
  Ezt figyelmen kívül hagyja a fordító.
  cout<<"Még ezt is figyelmen kívül hagyja!;*/
  return 0;
}
``` 
* **Fontos: Egy megjegyzés páron belül nem helyezhetünk el még egy megjegyzés párt!!!**

* ~/* Ilyen nincs /* nem is volt, nem is lesz */ soha */~


## Mi lesz a kimenet?
Teszteljétek tudásotokat és találjátok ki mik lesznek ezek a kimenetek.
```
1. std::cout << "/*";
2. std::cout << "*/";
3. std::cout << /* "*/" */;
4. std::cout << /* "*/" /* "/*" */;
```