Das heraussuchen und bestellen der Hardware (Sensor für Torerfassung) war Zeitintensiver als gedacht. Der Kompromiss zwischen funktionstüchtigem Sensor, welcher bezahlbar sein soll sowie den Anforerdungen entsprechen muss, macht die Voraussetzung nicht einfach.
Schlussendlich haben wir mit einem Sensor (E-18-D80NK) einen vermeintlich guten Kompromiss gefunden. Die Realität hat unsere Euphorie relativ schnell wieder gebremst. Der Sensor ist zwar in Betrieb, aber die Schaltdistanz kann auch nach ewigem Justieren nicht eingestellt werden, dass der Sensor etwas sieht.
Um nicht unnötig viel Zeit zu verlieren wird Plan B in die Realität umgesetzt. Anstatt der automatischen Torerkennung über den Sensor, wird nun die Torerkennung manuell über die Taster A und B vom MicroBit angesteuert. Um die Anzeige zu reseteren werden beide Taster auf dem MicroBit zusammen verwendet.
Die hardwaretechnische Realisation mit dem vorhandenen Buzzer, welcher ertönt wenn das Spiel zu ende ist und die 10 Tore erreicht sind, gestaltete sich als einfach. 

Das Programm haben wir versucht aufzubauen wie wir es gelernt haben. Zuerst haben wir die Eingangssignale aufgenommen, welche wir verarbeiten möchten --> Reset-TasterAB, Eingabe A für Tore -, Eingabe B für Tore +. 
Als Ausgänge haben wir die zwei MicroBit Display's. 


Über While-Schleifen werden die Taster abgefragt. Das war nicht so einfach wie wir uns vorgestellt hatten. Die Schwierigkeit war, mit einem Tastendruck nur um ein Tor hoch zu zählen. Bei einem Tastendruck hat die Anzeige mit jedem Zyklus hochgezählt, solange der Taster gedrückt war.
Deshalb haben wir anstatt einer If-, eine While-Schleife verwendet, deren Bedingung es war, dass der Taster nicht schon gedrückt war, welche wir über eine Hilfsvariable "NotBlocked" realisiert haben.

Ausserdem mussten wir eine Toleranz einbauen, da es sehr Schwierig ist, die Taster A und B genau zur selben Zeit zu drücken. Dazu haben wir nach der Eingabe der Tasten A und B einen Sleep-Timer von 100ms eingebaut, bevor wir den Button AB abgefragt haben. 
Da es auch nicht gleich hochzählen soll, wenn man die Reset-Buttons nicht ganz genau gleichzeitig loslässt, haben wir nach dieser Abfrage noch einen weiteren Timer von 200ms programmiert. 



