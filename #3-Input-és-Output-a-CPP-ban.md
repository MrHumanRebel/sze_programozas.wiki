# Az `iostream` könyvtár
* Az `iostream` könyvtár szolgálja a kimenet és bemenet kezelését.
* `iostream` = `InputOutputStream`, ez a standard könyvtár része.
* iostream szétbontása:
  * `istream` -> Input Stream
  * `ostream` -> Output Stream
* Stream: egy bemeneti/kimeneti eszközről beolvasott vagy beírt karaktersorozat.

## Az iostream könyvtár négy bemeneti/kimeneti objektuma:
* `cin` - szabványos bemenet -> Istream típusú
* `cout` - szabványos kimenet -> Ostream típusú
* `cerr` - szabványos hibaobjektum -> Ostream típusú
* `clog` - általános információk (pl napló) -> Ostream típusú

A `cin` illetve a `cout` parancsokat használjuk legtöbbször!

## Példakód, elemzéssel

```cpp
#include <iostream>                                                       //header (fejléc)
int main()                                                                //fő függvény
{                                                                         //függvény test nyitása
  std::cout<<"Adjon meg két számot: "<<std::endl;                         //Ezt a sort széjjel bontjuk, lejjebb megtalálod a magyarázatát.
  int n1=0, n2=0;                                                         //változók deklarálása (int=egészek)
  std::cin>>n1>>n2;                                                       //Ezt a sort széjjel bontjuk, lejjebb megtalálod a magyarázatát.
  std::cout<<"A számok"<<n1<<"és"<<n2<<"összege: "<<n1+n2<<std::endl;     //Ezt a sort széjjel bontjuk, lejjebb megtalálod a magyarázatát.
return 0;                                                                 //visszatérési érték
}                                                                         //függvény test zárása

``` 

### Kiemelt sorok elemzése

```
std::cout<<"Adjon meg két számot: "<<std::endl;

- std:: = szabványos (STandarD) könyvtár
- std::cout = használja a program kiírásra a cout-ot, amely a szabványos (standard) könyvtár hatókörébe tartozik.
- <<.....<< = a balra mutató dupla relációs jeleket szabványos kimeneti operátoroknak nevezzük.
- "Adjon meg két számot: " = string (karakterlánc) literál, ez lesz kiírva a felhasználó számára.
- endl = end line.
- std::endl = manipulátor, manipulálja az adatfolyamot és a következő sorba viszi az irányítást (soremelés).
``` 

```
std::cin>>n1>>n2;  

- std:: = szabványos (STandarD) könyvtár
- std::cin = használja a program bekérésre a cin-t, amely a szabványos (standard) könyvtár hatókörébe tartozik.
- >>.....>> = a jobbra mutató dupla relációs jeleket szabványos bementi operátoroknak nevezzük.
- std::cin>>n1>>n2; = kérjen be két egész számot és az elsőt az n1-be a második az n2 változóba tárolja el.

``` 
```
std::cout<<"A számok"<<n1<<"és"<<n2<<"összege: "<<n1+n2<<std::endl;  

- std:: = szabványos (STandarD) könyvtár
- std::cout = használja a program kiírásra a cout-ot, amely a szabványos (standard) könyvtár hatókörébe tartozik.
- <<.....<< = a balra mutató dupla relációs jeleket szabványos kimeneti operátoroknak nevezzük.
- "A számok: " = string (karakterlánc) literál, ez lesz kiírva a felhasználó számára.
- <<n1<< = az n1-ben tárolt érték kiírása.
- "és" = string (karakterlánc) literál, ez lesz kiírva a felhasználó számára.
- <<n2<< = az n2-ben tárolt érték kiírása.
- "összege: " = string (karakterlánc) literál, ez lesz kiírva a felhasználó számára.
- <<n1+n2<< = n1 és n2 változókban tárolt számok összege, amely kiírásra is kerül.
- endl = end line.
- std::endl = manipulátor, manipulálja az adatfolyamot és a következő sorba viszi az irányítást (soremelés).

``` 

