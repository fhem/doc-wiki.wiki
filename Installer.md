Ich möchte einen Installer schreiben, der eine Liste von Quellen, die jeweils eine strukturierte Liste von Modulen mit Quellen enthält, durchsuchen und die gelisteten Module installieren kann. 

Jedes gelistete Modul muss dazu eine Installationsdatei (Makefile?) mitbringen, die nach einem Download gestartet wird und die eigentliche Installation und Konfiguration des Moduls übernimmt. 

Die gespeicherten Module sollen dabei persistiert werden. 

Der Installer soll eine Liste der installieren Module führen, die persistier und bei einer Neuinstallation automatisch installiert wird. 



Man muss hier zwischen mehreren Teilen trennen:
* FHEM-Modul als graphischer Installer
* Package mit Logik
* CLI App als textbasierter Installer

### Offene Fragen
* Was kann vom FHEM Installer benutzt werden? Ist es sinnvoll diesen zu erweitern? Julian ist ATM nur wenig bei FHEM aktiv.
* Gibt es CPAN-Module für Git? Ja: [Git](https://metacpan.org/pod/Git)
* Wie installiert man den Installer?

### Siehe auch
* Siehe auch  [CPAN::Mini::Inject](https://metacpan.org/release/CPAN-Mini-Inject) für eine Möglichkeit, Module in einen lokalen CPAN-Mirror zu injizieren. 
