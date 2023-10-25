# Wahl eines neuen Prozessors
Der Atmega328P ist nicht mehr zu bekommen. Ein neuer, verfuegbarer Prozessor muss her.
Zuerst hab ich mir eine Kopie angesehen, den LGT8F328. Es ist der Versuch eines Klons, aber schon das Pinout passt nicht in bestehende Layouts.
Der Chip wurde offensichtlich auf Geschwindigkeit und nicht auf niedrigen Stromverbrauch optimiert, daher fuer mein Projekt ungeeignet.

#Kriterien:
er sollte gleiche oder bessere technische Daten aufweisen, wie z.B. Stromverbrauch.
Auch ein grosser Flash Speicher ist interessant, wenn man weiter denkt und zum Beispiel ein LoRa Node bauen will. 
Wenn moeglich sollte es ein Paket fuer die Arduino IDE geben.
Er sollte vom Preis erschwinglich sein (niedrig).
er sollte in einer Bauform lieferbar sein die man auch als Amateur verarbeiten kann (also kein BGA)
er sollte lieferbar sein. 
Meine Wahl fiel auf die AVR8X (megaAVR 0-Serie) Prozessoren.

# Technische Parameter
## Allgemeines
Die technischen Daten des ATmega4808 sind mit dem Atmega328P vergleichbar, mit zahlreichen,teilweise sehr brauchbaren Verbesserungen. Eine wirklich gute Sache ist das SRAM von 4kBytes beim Atmega3208 und sogar 6kByte beim Atmega4808. Beim Atmega328P waren es nur 2kByte, wobei ich die Grenze mit dem TiNo schon erreicht habe und deshalb keine Klassen mehr dynamisch instanzieren konnte ohne einen Crash zu riskieren.
Beim Stromverbrauch ist man anscheinend im aktiven Modus sowie im Ruhemodus an eine Grenze gekommen. Die Werte im Datenblatt unterscheiden sich nur marginal vom Atmega328P.
    Das EEPROM hat sich auf 256 Byte (plus 64 Byte "Userrow") reduziert. Das schmerzt, weil ich bisher eine umfangreiche Tabelle im EEPROM gespeichert hatte welche die Drift des 32 MHz Quarzes des RFM Moduls modelliert. 

Daneben findet man bei dem neuen Prozessor eine Reihe neuer Funktionen, wie das "Event System", eine konfigurierbare Logik oder die "core independent Peripherals". Damit kann man z.B. eine LED blinken lassen waehrend der Prozessor schlaeft, als einfachstes Beispiel.Fuer die Verwendung dieser Moeglichkeiten beim TiNo2 fehlt mir allerdings im Moment die Phantasie. Eine Anwendung koennte sein, Pulse eines Aneometers zu zaehlen, den Prozessor regelmaessig aufzuwecken und den Zaehlerstand auslesen.
Ob und wie das geht weiss ich im Moment noch nicht.
Schade finde ich dass der ADC immer noch nur 10 Bit Aufloesung hat. Das reicht fuer die Batterieueberwachung im TiNo, aber fuer andere Aufgaben waere eine 12 bit Aufloesung wirklich wuenschenswert.

## Stromverbrauch
Die Angaben im Datenblatt kann ich nicht nachvollziehen. Im Datenblatt ist ein Hinweis, dass die Maximalwerte den Limits in der Produktion entsprechen. Das deutet darauf hin dass Microchip einfach einen Takt anlegt und den unprogrammierten Chip vermisst. Das ist natuerlich unrealistisch. Ich verwende zum Messen ein Testprogramm, aktiviere den internen Taktoszillator und messe den Strom waehrend einer ewigen Schleife.   
Takt[MHz]   gemessen@3.3V[mA]   Datenblatt
    1           0.91
    4           2.17
    5           2.70                1.6
    8           3.76                2.6
    10          4.72                3.2
    16          6.62
    20          7.44
    
im TiNo2 sind diese Werte sogar noch etwas hoeher, wohl weil der Sketch viele verschiedene Operationen ausführt, Peripherie anspricht und nicht einfach nur in einer Endlosschleife dreht.
    
    
    
# Arduino IDE support
Atmega4808, Atmega3208 und Atmega1608 werden mit dem MegaCoreX unterstuetzt. Daneben gibt es noch einen Core fuer einen "Arduino Nano Every", welcher im Prinzip auch funktionieren koennte. 
Im Prinzip funktionieren einfache Sketches des Atmega328P unveraendert auch auf dem Atmega3208. Da die Peripherie der Atmega 0-Serie komplett neu ist, 
wird es bei Timern/PWM, Ruhemodi, Interrupts oder ADC komplizierter, und man muss sich mit dem Datenblatt beschaeftigen, soweit man die Moeglichkeiten des Chips verstehen will. Hier moechte ich ausdruecklich Stefan Wagner fuer die Beispiel Sketches danken. Er hat mit dem "Wagiminator" das erste Makerboard zur Verfuegung gestellt, und einige grundlegende Code Schnipsel mit dazu die sehr wertvoll fuer mich sind.

# Schlafmodi
Schlafmodus ist durch den MegaCoreX verfuegbar. Der Timer wird mit dem Internen 32 KHz Oszillator betrieben oder per externem 32.768kHz Quarz. 
In beiden Modi messe ich einen Ruhestrom von etwas unter 2uA. 

# Watch Dog Timer
Mit dem PIT (Periodic Interrupt Timer) ist ein perfekter Mechanismus vorhanden um den TiNo regelmaessig aus dem Schlaf aufzuwecken und Messungen machen zu lassen. Danke an Stefan Wagner für den Code Schnipsel. 

# ADC
es gibt einen einzigen ADC mit 10 bit. Seine Eingänge und Referenzspannugen kann man auswaehlen. Nicht alle Pins sind Analogeingaenge. Als Referenzspannungen hat man intern 0.55V, 1.1V, 1.5V, 2.4V, 4.3V oder die Versorgungsspannung zur Auswahl. Als ADC Eingang stehen neben 15 moeglichen GPIO's auch die interne Referenzspannung und ein Temperatursensor zur Verfuegung. Damit kann man ohne externe Bauteile und ganz einfach die Batteriespannung ueberwachen, mit etwa 10mV Aufloesung, wie gehabt. Den Temperatursensor hab ich noch nicht getestet.

# Fuses
Wie bisher programmiert die Arduino IDE die Fuses zusammen mit dem Bootloader. Die wichtigste Fuse ist dabei die Auswahl zwischen internem 16MHz oder 20 MHz Osczillator. Ist die Fuse auf 20MHz eingestellt, kann man Code kompilieren der auch mit 10 oder 5 MHz arbeitet, weil der Kompiler nur den Frequenzteiler vorgibt (hier 2 oder 4). Beim TiNo ist 16MHz per Fuse voreingestellt. Der Standard Sender Sketch wird fuer 4 MHz Takt kompiliert.

# System Takt
Der Chip operiert mit einem internen 20MHz bzw. 16 MHz Oszillator. 
Niedrigere Taktfrequenzen erreicht man indem man den Takt herunter teilt. Dies geschieht in der Arduino IDE per Auswahl im Menu. Hinweis an Designer: Die eigentliche F_CPU wird zur Laufzeit in der Function init() eingestellt, die sich in der Core Datei wiring.c findet. 
Der Atmega4808 hat - anders als sein Vorgaenger - KEINEN Quarzoszillator verbaut. Man kann ihn mit einem externen Takt fuettern, dazu benoetigt man aber einen externen TCXO oder so. 
Der TiNo2 arbeitet mit dem interen Oszillator, per Fuse auf 16 MHz eingestellt. Beim alten TiNo musste man die Fuses umprogrammieren fuer den Empfaenger Sketch. Das ist jetzt nicht mehr notwendig. Ich waehle fuer den Empfaenger 16MHz und fuer den Sender 1 MHz Takt.


# Pin Change Interrupts
Anders als beim Atmega328P gibt es keine expliziten externen Interrupts. 
Es gibt Interrupts fuer einen ganzen Port. Ein Port fasst immer 8 Pins zusammen. Es gibt Ports von A bis F. Wenn ein Port Interrupt ausgeloest wird, kann man in einem Interrupt-Flag-Register sehen welcher Pin den Interrupt ausgeloest hat. 
Die Flanke bei der ein Interrupt ausloest kann man nur bei 2 Pins pro Port definieren, naemlich an Pins Px2 und Px6. Das sind die "voll asynchronen Pins". Bei den anderen muss man selbst herausfinden welche Flanke den Interrupt ausgeloest hat, und man muss den Interrupt auf BOTHEDGES stellen, was in der Arduino IDE der Einstellung CHANGE entspricht. Sonst funktioniert der Interrupt nicht. Siehe Datenblatt 16.3.3.1 und Fussnote 2 unter der Tabelle in Abschnitt 4.1. Das ist tricky!
Die "voll asynchronen" Pins sind beim TiNo uebrigens nur Pins 10,14,18, und 22. Die anderen theoretisch vorhandenen voll asynchronen Pins haben andere Funktionen wie z.B. I2C oder SPI Bus.

# I2C, SPI und Sensor Bibliotheken
    Die I2C Bibliotheken vom TiNo konnte ich 1:1 auf den TiNo2 uebertragen. Es gab keinerlei Probleme. 
    Anders als beim TiNo moechte ich aber nur noch Bibliotheken unveraendert uebernehmen. Deshalb wird es beim TiNo2 keine I2C Emulation ("SoftI2C" oder "SoftwareWire") geben. Alle verwendeten Bibliotheken stuetzen sich auf "Wire", dem im MegaCoreX integrierten TWI Interface.

# Wahl eines neuen Feuchtigkeitssensors
    SHT21, HTU21D und SHT31 sind in die Jahre gekommen. Von Sensirion gibt es einen interessanten Ersatz, den SHTC3, welcher in etwa die selben Daten aufweist wie ein SHT21, aber speziell fuer batteriebetriebene Anwendungen als low-cost IC konzipiert ist. 
    Inzwischen gibt es auch die neue Reihe SHT40,SHT41,SHT43 und SHT45. SHT40 und SHT41 sind neben den guten Daten auch preislich interessant. Das DFN4 Gehaeuse ist aber wirklich klein!
    Auf dem TiNo2 sind Landeflaechen fuer SHTC3 oder SHT4x vorgesehen. 

# Serial Port 
    Der Atmega4808 hat einen fraktionalen Baudraten Generator. Damit sind bei niedriger Taktfrequenz wesentlich hoehere Baudraten moeglich als beim Atmega328P. Ich verwende einen Takt von 1 MHz und kommuniziere ohne Probleme mit 57600 Bd. Schneller gehts laut Datenblatt bei 1MHz nicht. Beim Atmega328P musste ich den Taktgenerator nachstimmen um mit 4800 Bd sicher kommunizieren zu koennen. Das ist ein grosser Fortschritt, allerdings stehen Tests ueber Temperatur noch aus.

# Bootloader und Programmer
    Die vom MegaCoreX bereitgestellten Optiboot Bootloader funktionieren soweit. Ich habe 3 verschiedene UPDI Programmer am TiNo2 ausprobiert, alle drei funktionieren gut.
    1. JTAG2UPDI: ein Arduino Pro Mini als Programmer. Der Sketch dazu stammt von einem "ElTangas". Im original Sketch verwendet er einen UNO mit 16MHz Takt. 
    Am pro Mini musste ich den Takt auf 8MHz reduzieren und auch die Uebertragungsrate auf 57600Bd reduzieren. Das ist etwas tricky, so dass ich diese Variante Anfaengern nicht empfehle.
    2. SerialUPDI: Ein modifizierter handelsueblicher USB-Serial Adapter bei dem die RX Leitung ueber eine Schottky Diode mit der TX Leitung verbunden wird. Funktionierte auf Anhieb, auch mit hohen Baudraten. Ein sehr kontenguenstiger Programmer (< 1 Euro!) der auch noch zuverlaessig funktioniert und von der Arduino IDE unterstuetzt wird.
    3. Atmel ICE programmer und Debugger. Der Programmer kostet gut 100 Euro, aber wer mit Microchip Studio arbeiten will und debuggen will, fuer den lohnt sich die Anschafffung.
    (Randnotitz: wenn man regelmaessig mit dem Debugger arbeitet, wird man denkfaul. Ich benutze den Debugger sehr sehr selten, nur wenn ich gar nicht mehr weiter komme.)


# Einstellungen in der Arduino IDE
MegaCoreX installieren (link)
Fuer den TiNo2: Boardsmanager -> MegaCoreX

Board: ATmega4808
Clock: internal 1MHz oder internal 4MHz
BOD: Bod disabled                           nur fuer Bootloader Programmierung wichtig
EEPROM: EEPROM retained                     nur fuer Bootloader Programmierung wichtig
Pinout: 32 pin standard
Reset pin: Reset                            nur fuer Bootloader Programmierung wichtig
Bootloader: Optiboot (UART0 default pins)   nur fuer Bootloader Programmierung wichtig

Fuses werden beim Programmieren des Bootloaders geschrieben.
