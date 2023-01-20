Das heraussuchen und bestellen der Hardware (Sensor für Torerfassung) war Zeitintensiver als gedacht. Der Kompromiss zwischen funktionstüchtigem Sensor, welcher bezahlbar sein soll sowie den Anforerdungen entsprechen muss, macht die Voraussetzung nicht einfach.
Schlussendlich haben wir mit einem Sensor (E-18-D80NK) einen vermeintlich guten Kompromiss gefunden. Die Realität hat unsere Euphorie relativ schnell wieder gebremst. Der Sensor ist zwar in Betrieb, aber die Schaltdistanz kann auch nach ewigem Justieren nicht eingestellt werden, dass der Sensor etwas sieht.
Um nicht unnötig viel Zeit zu verlieren wird Plan B in die Realität umgesetzt. Anstatt der automatischen Torerkennung über den Sensor, wird nun die Torerkennung manuell über die Taster A und B vom MicroBit angesteuert. Einen externen Reset-Taster wird trozdem noch verwendet.
Die Hardwaretechnische realisation mit dem vorhandenen Reset-Taster gestaltete sich als einfach. 

Das Programm haben wir versucht aufzubauen wie wir es gelernt haben. Zuerst haben wir die Eingangssignale aufgenommen, welche wir verarbeiten möchten --> Reset-TasterAB, Eingabe A für Tore -, Eingabe B für Tore +. 
Als Ausgänge haben wir die zwei MicroBit Display's. 
Des weiteren haben wir alle benötigten Variablen von Beginn an probiert aufzuschreiben um einen möglichst guten Überblick zu haben.

Das Prgoramm wird von Schlaufen dominiert. Wir fragen jeweils die Zustände ab welche die jeweilige Schlaufe benötigt.
