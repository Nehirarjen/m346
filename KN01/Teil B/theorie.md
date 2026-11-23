## Erklärung mit den Konzepten aus der Theorie

### CPU-Zuweisung: Zeitscheiben und Threads

Bei der CPU-Zuweisung ist es möglich, einer VM mehr virtuelle Prozessoren zuzuweisen, 
als physische/ logische Prozessoren im Host-System vorhanden sind.

Der Grund dafür ist, dass der Hypervisor die verfügbare Rechenzeit verwaltet und mithilfe von Zeitscheiben auf die verschiedenen virtuellen Prozessoren verteilt. 
Die virtuellen Prozessoren müssen also nicht dauerhaft gleichzeitig auf einem eigenen physischen CPU-Kern laufen.

Auch Threads spielen dabei eine wichtige Rolle. Ein physischer Prozessorkern kann durch Simultaneous Multithreading mehrere logische Prozessoren bereitstellen.
Der Hypervisor kann diese logischen Prozessoren für die Ausführung der virtuellen Maschinen nutzen.

Wenn mehr virtuelle Prozessoren vorhanden sind, als gleichzeitig ausgeführt werden können, müssen diese auf ihre Rechenzeit warten. 
Dadurch kann die Leistung sinken. Eine höhere Anzahl zugewiesener vCPUs bedeutet deshalb nicht automatisch mehr Rechenleistung.


### RAM-Zuweisung: Swap und Speicherverwaltung

Bei der RAM-Zuweisung ist die Situation anders als bei der CPU. 
Arbeitsspeicher wird von den virtuellen Maschinen benötigt, um Prozesse und Daten zu speichern.

Ein Hypervisor kann mehr virtuellen RAM zuweisen, als physisch im Host-System vorhanden ist. 
Dieses Verfahren nennt man Memory Overcommitment.

Wenn der physische Arbeitsspeicher knapp wird, kann das Betriebssystem mithilfe von Swap weniger häufig benötigte Speicherdaten auf die Festplatte auslagern. 
Dadurch wird physischer RAM freigegeben, der für andere Prozesse verwendet werden kann.

Jedoch ist eine Festplatte deutlich langsamer als RAM. Wenn zwischen RAM und Swap häufig Daten verschoben werden müssen, kann das System langsamer werden.

Wichtig ist, dass Swap nicht automatisch bedeutet, dass jede beliebige RAM-Zuweisung möglich ist. Das Backend kann bereits bei der Erstellung einer VM eine maximale Speichergrenze festlegen.