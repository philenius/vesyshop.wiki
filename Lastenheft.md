#Lastenheft

* Es soll eine Webapplikation mit Java entwickelt werden, welche auf einem Apache oder Lighttpd lauffähig ist.
* Die Webanwendung soll einen Web-Shop darstellen.
* Die Anwendung soll beliebig skalierbar sein, d.h. es sollen beliebig viele Server hinzugefügt oder entfernt werden können.
  * Manuelle Skalierung (in einem ersten Schritt)
  * Automatische Skalierung
  * Es müssen immer mindestens m Server zur Verfügung stehen.
  * Das System soll einem "Heise-DOS" standhalten können.
* Die Anwendung soll als verteiltes System agieren.
* Das Hauptziel ist die Sicherstellung von Ausfallsicherheit.
  * Dafür werden redundante Server benötigt.
  * Es soll "Zero Down Time" erreicht werden.
  * Das System muss dauerhafte Verfügbarkeit aufweisen, auch während Wartungszeiten / Upgrades.
* Der Web-Shop soll Produkte, Kunden und Waren (im Warenkorb) umfassen.
* Es soll für den Kunden möglich sein, Produkte in den Warenkorb zu legen.
* Der Kunde soll seine Bestellung abschließen können.
* Der Kunde soll sich später einloggen können, um seinen Bestellstatus und vorige Bestelldetails einzusehen.
* Der Bezahlvorgang soll als Stub eingeplant werden.
* Die Session des Kunden soll getrackt und aufrechterhalten werden. Die Session darf nicht durch einen Server-Absturz verloren gehen. Die aktuelle Session soll auf allen Servern verfügbar sein.
* Der Kunde soll mit geographisch nächstliegenden Infrastruktur bedient werden.
* In der letzten Vorlesung wird eine 5 minütige Live-Demo erwartet.

![This patrick.](patrick.gif)