### 1. Pobieramy:

* **NetBeans** [link](http://download.netbeans.org/netbeans/8.1/final/bundles/netbeans-8.1-windows.exe) _Jest to środowisko, w którym będziemy odpalać nasz projekt_
* **Java JDK** [link](http://download.oracle.com/otn-pub/java/jdk/8u65-b17/jdk-8u65-windows-i586.exe) _Jest to java potrzebna do naszego środowiska_
* **WAMP** [link](http://downloads.sourceforge.net/project/wampserver/WampServer%202/Wampserver%202.5/wampserver2.5-Apache-2.4.9-Mysql-5.6.17-php5.5.12-32b.exe?r=&ts=1450216134&use_mirror=netassist) _Jest to serwer www wraz z mysql, które będziemy potrzebować_
* **SVN Client** [link](https://sourceforge.net/projects/tortoisesvn/files/1.9.3/Application/TortoiseSVN-1.9.3.27038-win32-svn-1.9.3.msi/download?accel_key=61%3A1450216289%3Ahttps%253A//tortoisesvn.net/downloads.html%3Afbe47fb9%24974009c00948966432beb7d8ef874d40d8389e9a&click_id=ff15ef0a-a375-11e5-a3b7-0200ac1d1d9c&source=accel)  _Jest to program dzięki, któremu będziemy mogli wymieniać się plikami_

### 2. Instalacja

* instalujemy Jave
* instalujemy netbeans
* instalujemy svn
* instalujemy wampa

### 3. Konfiguracja


* Tworzymy w dowolnym miejscu folder o dowolnej nazwie
* klikamy ppm na ten folder i wybieramy z menu **svn checkout**
* podajemy ścieżkę https://github.com/marcin3412/lotek.git
* jeżeli zostaniemy poproszeni o login i hasło podajemy te same co do logowania z github'em 
* uruchamiamy program wamp
* wchodzimy na strone http://localhost/phpmyadmin/
* wchodzimy w użytkownicy
* zakładamy użytkownika totalizator z hasłem totalizator
* zaznaczamy opcje aby utworzyło baze danych o tej samej nazwie i nadało do niej uprawnienia
* klikamy na dole strony wykonaj
* wchodzimy po lewej stronie w baze **totalizator**
* z top menu wybieramy importuj
* importujemy plik z /TL/web/ZASOBY/database.sql
* zamykamy strone phpmyadmin
* uruchamiamy netbeans
* po uruchomieniu z menu FILE wybieramy **open project**
* wybieramy folder TL, któr wcześniej utworzyliśmy
* klikamy na zieloną strzałkę w netbeans
* Gotowe

### 4 Dodatkowe INFO

* aby rozpocząć kolejny raz prace należy uruchomić program _wamp_ oraz _netbeans_
* po uruchomieniu netbeans klikamy zieloną strzałkę

### 5 Committ Update
* aby pobrać najnowszy projekt klikamy na folder TL ppm i wybieramy Update
* aby zapisać naszą prace klikamy na folder TL ppm i wybieramy commit
 * podczas komitowania zapisujemy co zrobiliśmy!!!
