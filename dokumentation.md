---
title: 3D Druckkurs - Heinrich-Böll-Bibliothek
tags: 3d print
description: 3D Druck Einführungskurs für die Heinrich-Böll-Bibliothek
type: slide
slideOptions:
  transition: fade
  theme: solarized
---

<style>
.text-left{
  text-align: left    
}

.slides section .text-smaller{
    font-size: 0.8em;    
}

.two-column-layout {
  column-count: 2; /* Set column number */
  column-gap: 10px;
  max-width: 100%;
  overflow: hidden;
}
    
.three-column-layout {
  column-count: 3; /* Set column number */
  column-gap: 10px;
  max-width: 100%;
  overflow: hidden;
}

/* Media query for mobile devices */
@media (max-width: 768px) {
  .two-column-layout {
    column-count: 1; /* Switch to single column on small screens */
    column-gap: 0;   /* Optional: Set gap to 0 for single column */
  }
}

.markdown-body, .ui-infobar {
    max-width: unset !important;
}

.two-column-layout ul, 
.two-column-layout ol {
  margin: 0;
  padding-left: 20px;
}
    
.slides .two-column-layout ul, 
.slides .two-column-layout ol {
    font-size: 0.8em;
}

.two-column-layout strong {
  font-weight: bold;
}

.two-column-layout em {
  font-style: italic;
}
    
.two-column-layout h1,
.two-column-layout h2,
.two-column-layout h3,
.two-column-layout h4,
.two-column-layout h5,
.two-column-layout h6 {
    margin-top: 0;    
}
    
code.blue {
  color: #337AB7 !important;
}
code.orange {
  color: #F7A004 !important;
}
    
.reveal code{
  background-color: #0000000a;
  }
</style>

# Einführung 3D Modellierung und Drucken

Note:
<small>Dieses Dokument ist für den 3D Kurs der [Heinrich-Böll-Bibliothek Berlin](https://www.berlin.de/stadtbibliothek-pankow/bibliotheken/heinrich-boell-bibliothek/) entstanden.
Der Kurs richtet sich an Einsteiger:innen im 3D Druck und ist voraussetzung dafür, den 3D Drucker in der Bibliothek nutzen zu können.
In der [Folienansicht](https://hackmd.io/@sethiele/3D-Druck-Einfuehrung-Boell?type=slide#/) dient dieses Dokument als Präsentation im Kurs. In dieser Dokumentenansicht soll es als Nachschlagewerk und Anleitung für die Benutzung des Druckers in der Bibliothek aber auch außerhalb dienen.
</small>

:::spoiler Inhaltsverzeichnis
[TOC]
:::

---

## 1. Vorstellrunde
**Sebastian ([www](https://links.sethiele.de/))** 

<div class="text-smaller">
    
`#Berliner`, `#Ehemann`, `#Vater`, `#Dipl. Wirtschaftsinformatiker`, `#KI Projekte für den Öffentlichendienst`, `#Hausautomatisierung`, `#3D Druck`

</div>

----

<div class="three-column-layout">
    
![grafik](https://hackmd.io/_uploads/HkQq0aIh-x.png) Erster Drucker: Creality Ender 5 Pro 14. Januar 2021

![grafik](https://hackmd.io/_uploads/B1H0y0Lhbe.png) Zweiter Drucker: Bambu Lab A1 (Mit AMS) 20. Dezember 2023
    
![grafik](https://hackmd.io/_uploads/r1WLx0U2Wl.png) Dritter Drucker: Bambu Lab X1C 01. Juni 2025
    
</div>

----

**Wer seid ihr?**

:wave: Wer seid ihr?
:question: Wie seid ihr auf das Thema 3D Druck gekommen?
:key: Was muss der Kurs beinhalten, damit er am Ende für euch ein Erfolg war?
:bulb: Wie seid ihr auf den Kurs aufmerksam geworden?

---

### "Nützliche" Drucke
![nuetliches](https://hackmd.io/_uploads/rJWsBR82-g.png)

---

### "Schöne" Drucke

![schoenes](https://hackmd.io/_uploads/HkHiLRUhbx.png)

---

## 2. Von der Idee zum Modell

**Wir bauen unser erstes Modell**

---

### Benötigte Software
* Um 3D Modelle zu erstellen wird eine sogenannte CAD Software benötigt
* CAD (von englisch computer-aided, zu Deutsch rechnerunterstütztes Konstruieren)
* 3D Modelle bestehen aus einfachen geometrischen Figuren/Körpern die aneinander gereiht zu einem Modell werden.
* 3D = Breite x Länge x Höhe (X-Achse x Y-Achse x Z-Achse)

---

#### Beispiele für CAD-Software

<div class="three-column-layout">

<img src="https://hackmd.io/_uploads/HywOwCInWx.png" style="background-color: #ffffff">

<small>Kostenpflichtig (Teils kostenlos für Bildung) [:link:](https://www.autodesk.com/de/products/fusion-360/overview)</small>

<img src="https://hackmd.io/_uploads/ryRqwAU2Wx.png" style="background-color: #ffffff">

<small>Kostenlos [:link:](https://www.freecad.org/)</small>

<img src="https://hackmd.io/_uploads/ByTsPAUhZe.png" style="background-color: #ffffff">

<small>Kostenlos (Eingeschränkt) [:link:](https://www.onshape.com/en/)</small>

</div>

---

### TINKERCAD

<div class="two-column-layout">
<img src="https://hackmd.io/_uploads/ryF_9R8nbx.png" style="background-color: #FFDAB9">

Kostenlos – gut geeignet für Beginner [:link:](https://www.tinkercad.com)

Kann nicht nur 3D Modellierung
</div>

Login mit Zugangsdaten:
https://www.tinkercad.com/joinclass/

Note:
Klassencode & Anmeldecode wurden vor der Schulung ausgeteilt
:::warning
Wenn ihr Tinkercad weiter nutzen wollt, legt euch bitte einen kostenlosen Account an.
:::

---

### TINKERCAD Basics

![grafik](https://hackmd.io/_uploads/Bkxb0AIhZg.png)
    
**Grundkörper**
* einfachen Würfel
* Größen ändern durch ziehen
* Größen festlegen (Ecken anklicken): 50x50x50

---

<div class="two-column-layout">
    
* Zoom: Rein und Raus Scrollen
* Rotieren: Strg + LMT (RMT)
* Bewegen: TBD
* Schnelle Positionierung (1)
* Schnell zur Ausgangsposition (2)
* Auto Zoom (3)
* Flache Ansicht (später) (4)
    
![grafik](https://hackmd.io/_uploads/Hkuxkkwh-x.png)
    
</div>

---

![grafik](https://hackmd.io/_uploads/rJ_qJyDnZg.png)

* Zylinder: R25 (50mm Durchmesser) Höhe: 50
    * Runder machen (Seiten)
* Beide Objekte verbinden (5)
* Objekte lösen (6)
* Körper ausrichten (7)
* Auf einer Achse bewegen (Shift Taste)
* Spiegeln (8)

---

![grafik](https://hackmd.io/_uploads/r1801Jv3bl.png)

Bohrungen

---

### Mehr als nur die Summe der Teile

<div class="three-column-layout">

![grafik](https://hackmd.io/_uploads/Sy2HekPh-x.png)
![grafik](https://hackmd.io/_uploads/Hk7Ixyw2Wl.png)
![grafik](https://hackmd.io/_uploads/SkvKg1D2bl.png)
    
</div>

Note:
#### Vorlagen der vergangenen Modelle

![Vorlage-Dietrich](https://hackmd.io/_uploads/rJNs1OcnWe.png)
Vorlage für den Einkaufswagendietrich: [TinkerCAD Vorlage](https://www.tinkercad.com/things/aWWEuePSQwc-einkaufswagendietrich-boll)

![Vorlage-Ostern](https://hackmd.io/_uploads/rJVl6w5hbl.png)
Vorlage für Osteranhänger <small>vom 13.03.2026</small>: [TinkerCAD Vorlage](https://www.tinkercad.com/things/hq0Yrh0DoDP-osteranhanger-boll)

![Vorlage-Weihnachten](https://hackmd.io/_uploads/SJ6AgucnZg.png)
Vorlage für Weihnachtsanhänger <small>vom 20.12.2025</small>: [TinkerCAD Vorlage](https://www.tinkercad.com/things/bioGymZUSBr-weichnachten-boll)

----

#### Bonus: Münzsammler

![grafik](https://hackmd.io/_uploads/Bk2--yvnbe.png)

Note:
##### Münzsammler Bedingungen

* Für 10 ct bis 2 Euro
* Mindestens 30 x 2 Euro Münzen müssen platz haben
* Es soll von außen zu sehen sein wieviel Geld enthalten ist
* Wand- & Bodenstärke 2mm
* Alles soll ein Objekt sein

##### Hilfestellung / Maße

* 5 Eckiges Polygon zum Ausrichten
* 66 mm höhe + 2mm Boden
* Wand 2mm

| Münze  | Durchmesser | Bohrung  |
| ------ | ----------- | -------- |
| 2,00 € | 29,75 mm    | 25,75 mm |
| 1,00 € | 27,25 mm    | 23,25 mm |
| 0,50 € | 29,25 mm    | 24,25 mm |
| 0,20 € | 26,25 mm    | 22,25 mm |
| 0,10 € | 23,75 mm    | 19,75 mm |

* Blickfenster
  * Höhe: 66mm
  * Breite: 10mm

---

### Exportieren

<div class="two-column-layout">
    
![grafik](https://hackmd.io/_uploads/ryn6XFvnWl.png)
* **STL** ist ein Standard Format für CAD-Dateien.
Es beschreibt 3D Objekte.</li>
* **OBJ** Dateien sind ähnlich, haben mehr Details, ist in der Regel aber nicht nötig. Hier können mehrfarbige Dateien exportiert werden.

![grafik](https://hackmd.io/_uploads/Sy0WVtPnbe.png)

</div>

---

## 3. Das Modell in Schichten schneiden

Das Modell Slicen

---

### Quellen für Modelle

| Anbieter | Hersteller | Link |
| -------- | -------- | -------- |
| Makerworld | Bambulab | [makerworld.com](https://makerworld.com/de) |
| Thingeverse | | [thingiverse.com](https://www.thingiverse.com) |
| Printables | PRUSA | [printables.com](https://www.printables.com) |
| THANGS | | [thangs.com](https://thangs.com) |
| Cults | | [cults3d.com](https://cults3d.com) |


[Beispiel für den Einkaufswagen Dietrich](https://makerworld.com/en/models/1484121-einkaufswagen-dietrich)

Note:
Nicht immer muss man das Rad neu erfinden. Auf den oben genannten Seiten, gibt es viele 3D Modelle die kostenlos (teilweise aber auch gegen Geld) zur Verfügung gestellt werden. Dabei bietet jeder Anbieter mehr oder weniger offensichtlich seine eigene Plattform an, die dann natürlich auch schon fertige Dateien speziell für die das eigene Ökosystem vorbereitet sind. So kann man auf `Makerworld` oft bereits fertig vorbereitete Druckdateien (3mf-Dateien) herunterladen, die direkt gedruckt werden können.

---

### 3D Modell in G-Code übersetzen

G-Code ist eine Programmiersprache, die in der Fertigungstechnik verwendet wird, um Maschinen wie CNC-Fräsmaschinen, 3D-Drucker oder Drehmaschinen zu steuern. Er besteht aus einer Reihe von Befehlen, die die Bewegung der Maschinenachsen und andere Aktionen definieren.

Die Software die ein 3D Modell in G-Code übersetzt und damit dem Drucker sagt was wann zu tun ist nennt sich Slicer. Viele 3D Drucker Hersteller bieten spezielle Software die für ihre Drucker optimiert sind.

Note:
Beispiel für G-Code

----

#### Beispiel für G-Code

```
N080 … 
N090 G00 X-1,6 Z2 
N100 G42 
N110 G01 Z0 F10 
N120 G01 X0 F20 
N130 G03 X20 Z-10 I0 K-10 
N160 G40 
N170 …
```

---

### Slicer Software

| Name | Kostenlos | Betriebssystem |
| -------- | -------- | -------- |
| **[Bambu Studio](https://bambulab.com/en/download)** | **Ja** | **Windows & MacOS & Linux** |
| <small>[OrcaSlicer](https://github.com/SoftFever/OrcaSlicer)</small> | <small>Ja OpenSource</small> | <small>Windows & MacOS & Linux</small> |
| <small>[UltiMaker Cura](https://ultimaker.com/software/ultimaker-cura/)</small> | <small>Ja</small> | <small>Windows & MacOS & Linux</small> |
| <small>[PrusaSlicer](https://www.prusa3d.com/de/page/prusaslicer_424/)</small> | <small>Ja</small> | <small>Windows & MacOS & Linux</small> |
| <small>[Simplify3D](https://www.simplify3d.com/)</small> | <small>Nein</small> | <small>Windows & MacOS & Linux</small> |

Note:
:warning: Für den Drucker in der Bibliothek (Bambulab P1S) empfehle ich sehr die Software BambuStudio.

---

### Bambu Studio Basics

![bambu-1](https://hackmd.io/_uploads/SktuEqDn-l.png)

Note:
Es gibt im Internet sehr umfangreiche Anleitungsvideos. Ich empfehle euch da ein paar von anzuschauen, sie gehen weiter in die Tiefe als das ich das hier machen kann. [Beispiel](https://www.youtube.com/watch?v=WgIrA9qRijY )

{%youtube WgIrA9qRijY %}

----

#### Einstellungen

![grafik](https://hackmd.io/_uploads/HJ9fw9PnWl.png)

Note:

* Drucker Auswählen
  * Bambu Lab P1S (Bibliothek)
* Düse
  * Durchmesser: 0.4 (Bibliothek)
  * Fluss: Standard (Bibliothek)
* Projekt Filament
  * Auswahl in der Bibliothek per Syc Infos Button (Je nachdem welches Filament eingelegt ist)
* Prozess
  * 0.40 mm Standard @BBL P1S (nicht auf dem Bild)

----

#### Qualität

![grafik](https://hackmd.io/_uploads/H1Cyicv3Zl.png)

Note:
* Die Schichthöhe beeinflusst Höhe je Schicht
    * Die erste Schicht kann abweichen
* Die Naht entsteht bei jedem Schichtwechsel und kann zu unschönen "Narben" führen. Diese können auf das Modell verteilt werden.

----

#### Stärke

![grafik](https://hackmd.io/_uploads/Bywx2cDhZe.png)

Note: 
* Die Anzahl der Wände beeinflusst die Stärke des finalen Objektes.
* Die Muster sind rein für die Optik.
* Die Dichte der Füllung hilft für die Optik und für die Sauberkeit der oberen Schichten. <small>Sie hat keinen Einfluss auf die Stabilität.</small>

----

##### Übersicht der Muster
![Muster](https://hackmd.io/_uploads/rkdERqv3Ze.png)

----

#### Stützen

![grafik](https://hackmd.io/_uploads/SJGwJov2We.png)

Note:

* Stützsttrukturen **sollten** bei Überhängen von mehr als 50° bis 60° aktiviert werden.

----

##### Gitter- & Baumstützen

![grafik](https://hackmd.io/_uploads/BkVmeiw2We.png) 
<small>Gitterstränge</small>
![grafik](https://hackmd.io/_uploads/S1jEgsPnZl.png) 
<small>Baumstruktur</small>


Note:
Stützstrukturen lassen sich vom Objekt lösen, da sie eine Schicht nicht bedrucken. Dadurch wird der Bereich nocht so "schön".
:bulb: Ich nutze gerne die Baumstruktur mit der Option "Nur auf Druckplatte". Dadurch werden keine Stützen auf der Oberseite von Objekten gedruckt.

----

#### Sonstige

![image alt](https://hackmd.io/_uploads/Bk83MoPhZl.png "Einstellungen") 
Siehe [Fehler: Objekthaftung](#Objekthaftung)

Note:
##### Schürzenlaufen:
* **Druckbett-Reinigung:** Er reinigt die Nozzle (Düse) von Filamentresten, bevor der eigentliche Druck beginnt.
* **Druckaufbau:** Der Skirt sorgt dafür, dass sich der Druckkopf aufheizt und das Filament gleichmäßig fließt, bevor das eigentliche Bauteil gedruckt wird.
* **Druckbett-Reinigung:** Er reinigt die Nozzle (Düse) von Filamentresten, bevor der eigentliche Druck beginnt.
* **Druckaufbau:** Der Skirt sorgt dafür, dass sich der Druckkopf aufheizt und das Filament gleichmäßig fließt, bevor das eigentliche Bauteil gedruckt wird.

----

#### Mehrfarbigkeit

![grafik](https://hackmd.io/_uploads/rkoSPovhZl.png)

Note:
:warning: Der Drucker kann dank des AMS bis zu vier Farben drucken.
Bitte beachtet, dass beim mehrfarbigen Druck sehr viel Müll entsteht. Wenn ihr mehrfarbig drucken wollt, empfieht es sich das Objekt so auf die Druckplatte zu platzieren, dass möglichst viel innerhalb einer Schicht- bzw. in aufeinanderfolgenden Schichten in einer Farbe gedruckt wird um den Farbwechsel so gering wie möglich zu halten.

* **Reinigungsturm**
    * Beim verwenden von mehreren Farben, müssen diese Farben gewechselt werden. Dadurch entsteht Abfall, weil die Düse von der alten Fabre gesäubert werden und die neue Farbe ausreichend durchgedrückt werden müssen.
    * Damit Temperatur und das Filament gesäubert ist, wird ein Reinigungsturm mit gedruckt.
* **Optionen für die Düsenreinigung**
    * Die Reinigung kann auch in ein Objekt gesäubert werden. (Das Objekt kann ausgesucht werden.) Das kann aber zu unsauberen Farben führen.
* **Spezialmodus**
    * Druckreinfolge (auch für Mehrfarbig geeignet) entscheidet ob jedes Objekt je Schicht gedruckt werden soll oder Ob erst ein Objekt fertig gedruckt werden soll und dann das nächste.
        * Wenn jedes Objekt einzeln gedruckt werden soll, benötigen die Objekte mehr Platz auf dem Druckbett, damit sie nicht gegenseitig beeindrächtigt werden.

---

### Objekte platzieren und bearbeitung im Slicer

![grafik](https://hackmd.io/_uploads/B1rxjiPh-x.png)


----

#### Objekte platzieren

![grafik](https://hackmd.io/_uploads/rJ2aoovh-e.png)

1. Neues Objekt hinzufügen
2. Neue Druckplatte hinzufügen
3. Objekte automatisch auf die Platte legen
4. Objekte automatisch anordnen
5. Dynamische Schichthöhe

----

#### Objekt bewegen

![grafik](https://hackmd.io/_uploads/Hy012jP2Wg.png)

<small>Ein Objekt muss ausgewählt sein.</small>

1. Objekt auf der Platte verschieben
2. Objekt rotieren
3. Größe des Objektes verändern
4. Objekt an andere Fläche legen

----

#### Objekt bearbeiten

![grafik](https://hackmd.io/_uploads/B1BsnjD3Zg.png)

<small>Ein bzw. zwei Objekt(e) muss/müssen ausgewählt sein.</small>

1. Ein Objekt teilen (Beispielsweise, wenn es zu groß zum Drucken ist)
2. Objekte ausschneiden
3. Objekte zusammenbauen
4. Einfärben (Ganz, Teilweise)
5. Text auf Objekt bringen


Note:

##### Objekt schneiden
![grafik](https://hackmd.io/_uploads/ByclpjPhWx.png)

**Anleitungsvideo**

{%youtube 1guO6U9aEcg %}

----

#### Objekt & Struktur

![grafik](https://hackmd.io/_uploads/rkrNCjvhZg.png)

1. Individuelle Stützen. Wenn an besonderen Stellen doch eine Stütze benutzt werden soll.
2. Die (vgl. [Qualität](#Qualit%C3%A4t)) kann individuell gelegt werden.
3. Randohren (Mikey Mouse Ohren), zum Fixieren des Objektes am Druckbett. (vgl. [Objekthaftung](#Objekthaftung))
4. Fuzzy Skin Bemalung

---

### Vorschau

![grafik](https://hackmd.io/_uploads/Skk97nD2Wl.png)

Note:
* In der Vorschau, lässt sich genau sehen, wie der Drucker sich verhält.
* In der Vorschau, lassen sich alle Schichten einzeln betrachten um so vielleicht Fehler bei Druck zu erkennen oder im _Nachhinein zu identifizieren.
![grafik](https://hackmd.io/_uploads/By5HN2v2Zx.png)
* :warning: In der Vorschau lässt sich auch ablesen wie lange der Druck dauer wird.
![grafik](https://hackmd.io/_uploads/HyOCN2whZx.png)

---

### Drucken

![grafik](https://hackmd.io/_uploads/SyWJI2w3Wl.png)

Note:
* Ansicht der Zeit <small>(Im Beispiel 1h 29m)</small>
* Ansicht des verbrauchten Materials <small>(Im Beispiel 36,13 g Filament)</small>
* Auswahl des Druckers <small>In der Bibliothel P1S</small>
* Auswahl der Druckplatte <small>(PEI ist die einzige Platte die verwendet werden kann)</small>
* An dieser Stelle könnt ihr auch nochmal die finale Zuordnung zwischen der Farbe im Slicer und dem Filament im Drucker (im AMS) vornehmen.

Nach dem Betätigen des Buttons `Senden` wird der G-Code über die Bambu-Cloud an den Drucker gesendet.
<small>(Der Weg über die Cloud ist auf Grund der Netzwerkonstellation in der Bibliothek notwendig.)</small>

----

#### Drucker Vorbereiten

:information_source: <small>Diese Aufgaben werden in der Regel durch das Bibliothespersonal durchgeführt.</small>

1. Filament einlegen
2. Druckbett ausrichten
3. Druckbett reinigen
4. Düse reinigen

Note
Wenn ihr euch selbst einen 3D Drucker anschaffen wollt sind folgende Zubehörteile durchaus sinnvoll:
![grafik](https://hackmd.io/_uploads/SkdHYG5h-l.png)
Isopropanol für das reinigen des Druckbettes (entfernt Fettrückstende die durch die Finger übertragen werden können.)

![grafik](https://hackmd.io/_uploads/rkUwFM5hbe.png)
Ein Mikrofasertuch, um das Druckbett von Staub und Drech zu befreien.

![grafik](https://hackmd.io/_uploads/By-uKzchWx.png)
Es gibt Sets für das Reinigen und Warten des Druckers.
* Dratbürsten für das Reinigen der Düse.
* Feine, flexible Nadeln zum durchstechen der Düse, sollte diese verstopft sein.
* Diverse Schraubendreher

---

### Jetzt arbeitet der Drucker

---

#### Der Drucker legt los

In der Regel wird der Drucker folgende Schritte durchführen (je nach Modell)

![grafik](https://hackmd.io/_uploads/r1OFuFDnZx.png)

---

#### Warten wir mal auf den Drucker

![Mr Mayor Waiting GIF by NBC](https://hackmd.io/_uploads/HJyxcFvn-x.gif)

---

## Drucken in der Böll

1. Modell aussuchen
2. Kommt in die Böll
3. Model slicen 
4. Model drucken
5. Objekt abholen

Note:
**Zu 1. Modell aussuchen**
* Erstelle dein Modell ([Mehr als nur die Summe der Teile](#Mehr-als-nur-die-Summe-der-Teile)) oder Suche dir dein dein Modell aus ([Quellen für Modelle](#Quellen-f%C3%BCr-Modelle))

**Zu 2. Komm in die Böll**
* Schreibe eine Mail an makerspace.bib@ba-pankow.berlin.de um einen freien Slot beim Drucker zu bekommen
* Mach ein paar Terminvorschläge
* Wie lange ist die erwartete Dauer deines Drucks <small>(Die Info zeigt dir die Vorschau)</small>
* Welche Farbe(n) möchtest du nutzen
* Kommt in die Böll, ihr bekommt einen Laptop (**Mac**) ausgeliehen.
* Bringt euer Modell auf einem USB-Stick mit (FAT32 Formatiert, wenn ihr keinen Mac ntzt) oder sendet es euch per Mail/Cloud Speicher.

**Zu 3. Model slicen**
* Finalisiere dein Modell im Bambu Studio ([3D Modell in G-Code übersetzen](#3D-Modell-in-G-Code-%C3%BCbersetzen))
* Wenn ihr zu Hause sliced erstelle die 3mf-Datei und bringe sie mit (siehe 2)
* Optimiere den Druck direkt für den `Bambu Lab P1S`

**Zu 4. Model drucken**
* Wenn ihr euren Druck gestartet habt, könnt ihr je nachdem wie ihr es mit der Bibliothek abgesprochen habt, warten bis euer Modell fertig ist oder...

**Zu 5. Objekt abholen**
* Kommt wieder wenn euer Modell fertig ist.
* Wenn ihr lange Druckzeiten habt, kann es sein, dass euer Objekt vom Bibliothektspersonal aus dem Drucker genommen wird (es findet keine Nachberarbeitung statt) und ihr könnt es dann zu den [Servicezeiten](https://www.berlin.de/stadtbibliothek-pankow/bibliotheken/heinrich-boell-bibliothek/#headline_2_15) am Tresen des Kinderbereiches (1. OG) abholen.

---

### Selbstständige Nutzung des Lasercutters im Makerspaces 
<div class="text-left text-smaller">
    
:x: kein Kommerz
:exclamation: Bedienung nur nach Einweisung/mit Geräteführerschein
:family: >18J.; Kinder: Mindestalter 12 Jahre, nur im Beisein einer eingewiesenen erwachsenen Person (Aufsichtspflicht)
:+1: eigenes Material mitbringen erlaubt
:heart: Spenden für Materialnutzung
:recycle: Arbeitsplatz sauber hinterlassen
    
</div>

---

## 4. Der 3D Drucker

Etwas Theorie

----

### Unterscheidung 3D Drucker

![3d-drucker](https://hackmd.io/_uploads/SJrEwQ92Zg.png)

Note:
* Selektives Lasersintern (SLS) und Selektives Laserschmelzen (SLM) sind eher im kommerziellen Bereich zu finden
* Flüssogverfahren sind eher für Fortgeschrittene Anwender:innen zu empfehlen. Der Umgang mit den Chemikalien ist nicht ohne.
* Das Freiraumverfahren ist das was wir nutzen.
    * Meine Unterteilung ist in Drucker mit fester Druckplatte (Begetwich ggf. in der Z-Achse), Drucker mit beweglicher Druckplatte bewegen sich i.d.R. in der Y-Achse und benötigen entsprechend mehr Platz beim Aufstellen.
    * Es gibt Drucker, die sind für den Einsteg geeigneter als andere.

----

### Filament

* Filament ist das Material das beim 3D Drucken verwendet wird um Objekte Schicht für Schicht zu erzeugen.
* Filament wird auf langen Rollen in Form von dünnen Fäden verkauft.
* In der Regel  wird es auf 0,75 kg bis 1,0 kg Rollen mit einem Durchmesser von1,75 mm oder 2,85 mm verkauft
* **PLA (Polylactid)** - PLA ist eines der am häufigsten verwendeten Filamente. Es ist biologisch abbaubar, einfach zu drucken und hat eine niedrige Drucktemperatur.

Note:
Übersicht der gängigsten Filamentarten:
| Material | Eigenschaft | Verwendung |
| -------- | -------- | -------- |
| PLA :white_check_mark: (Polylactid) | PLA ist eines der am häufigsten verwendeten Filamente. Es ist **biologisch abbaubar**, einfach zu drucken und hat eine **niedrige Drucktemperatur**. | PLA eignet sich gut für dekorative Objekte, Prototypen und Modelle. **Es ist jedoch weniger hitzebeständig und eignet sich nicht für Anwendungen, bei denen hohe Temperaturen auftreten.** |
| ABS :triangular_flag_on_post: (Acrylnitril-Butadien-Styrol)| ABS ist robuster und widerstandsfähiger als PLA, hat jedoch eine **höhere Schmelztemperatur und kann unangenehme Dämpfe abgeben**. | Es wird häufig für funktionale Teile, Gehäuse und Bauteile verwendet, die eine **höhere Belastbarkeit und Hitzebeständigkeit erfordern.** |
| PETG :x: (Polyethylenterephthalatglykol) | PETG kombiniert die Vorteile von PLA und ABS. Es ist einfach zu drucken, hat aber eine höhere Festigkeit und Flexibilität als PLA. Es ist zudem **widerstandsfähig gegenüber Feuchtigkeit**. | PETG wird oft für Teile verwendet, die **Haltbarkeit und Flexibilität** erfordern, wie z.B. Behälter, mechanische Teile oder Lebensmittelverpackungen. |
| TPU :x: (Thermoplastisches Polyurethan) | TPU ist ein flexibles Filament, das Gummi-ähnliche Eigenschaften hat. Es ist zäh, **flexibel und abriebfest**. | TPU eignet sich für Anwendungen, die **elastische oder gummiartige Eigenschaften benötigen**, wie Dichtungen, Handyhüllen oder flexible Teile. |
| Nylon :x: | Nylon ist ein starkes, **flexibles und verschleißfestes Filament**, das eine hohe Zähigkeit und Beständigkeit gegen Abrieb bietet. | Nylon wird für funktionale Teile verwendet, die eine hohe Festigkeit und Haltbarkeit erfordern, wie Zahnräder, Lagerringe oder andere mechanische Komponenten. |
| HIPS :x: (High Impact Polystyrene) | HIPS ist ein weiteres Filament, das ähnlich wie ABS funktioniert, aber besonders für den **Einsatz in Supportstrukturen geeignet** ist, da es leicht löslich in Limonen ist. | HIPS wird oft als Supportmaterial in zweifarbigen Druckverfahren verwendet und kann nach dem Druckprozess in Limonen aufgelöst werden. |

:white_check_mark: In der Bibliothek verfügbar
:triangular_flag_on_post: Könnt ihr euch selbst beschaffen und mitbringen
:x: Kann in der Bibliothek nicht gedruckt werden

----

### Funktionsweise eines 3D Druckers

![grafik](https://hackmd.io/_uploads/Hy3Jkw53Wl.png "title" =405x600)
<small>Bild: [Quelle](https://www.hsd-services.de/post/mit-3d-druck-zum-prototypen-verfahren-und-vorteile-des-rapid-prototyping)</small>

Note:
1. Das Filament wird von der Spule abgewickelt und Extruder geführt
2. Das Filament wird in der Düse erhitzt bis es schmilzt (190 °C bis 220 °C)
3. Das flüssige Filament wird durch die Düse auf das Druckbett gedrückt.
	Dabei bewegt sich die Düse in der X-, Y- und Z-Achse (Je nach Modell)
4. Das flüssige Filament wird mit Lüftern abgekühlt und verfestigt sich wieder
	Das Filemant verschmilzt miteinander und verfestigt sich
5. Das Modell wird so Ebene für Ebene (auf der Z-Achse) nach oben gebaut
6. Das Druckbett wird dauerhaft beheizt (ca. 65°C) damit das 
     Filament darauf haftet

:warning: In dem Beispiel oben, gibt es einen Überhang, der so in der Realität nicht gedruckt werden kann.

---

## 5. Wie geht es weiter?

* Objekte bauen, Objekte aussuchen
* Termin vereinbaren
* Drucken

:::warning
:warning: 1-2x im Jahr wird in der Böll ein offener Termin für alle, die bereits an diesem Grundgurs teilgenommen haben. Dort wird es keine (neuen) Inhalte geben.
**Ziel ist es, dass ihr mit euren konkreten Fragen/Probleme kommt und gemeinsam nach einer möglichen Lösung geschaut werden kann.**
:::

---

# Mögliche Fehler und ihre Lösungen

----

# Objekthaftung

## Warping

**Problem**
![grafik](https://hackmd.io/_uploads/Sy3zXswnZe.png)

**Ursache**
Die Haftung auf dem Druckbett ist nicht stark genug und das Filament kühlt zu schnell aus und zieht sich zusammen.

**Mögliche Lösungen**
* Randohren (Mickey Mouse Ohren) im Slicer an den Stellen setzen, die sich ablösen.
![grafik](https://hackmd.io/_uploads/Bk86QP92Wx.png)

    
---

# Weiterführendes

Hier eine Auflistung mit möglicherweise auch interessanten und hilfreichen Links.

* [Bambulab Forum](https://forum.bambulab.com) Ein guter Ort für hilfe bei Problemen

---

# Glossar

AMS
  ~ Automatic Material System (Automatisches Materialsystem) und ist eine von Bambu Lab entwickelte Technologie. Es handelt sich um ein Zubehörteil, das auf den 3D-Drucker aufgesetzt wird, um den Druck mit mehreren Farben oder Materialien zu ermöglichen.
  
Slicer / Slicen
  ~ Ein Slicer ist im 3D-Druck eine Software, die ein 3D-Modell in viele horizontale 2D-Schichten zerlegt. Sie wandelt diese Daten in maschinenlesbaren G-Code um, der dem Drucker Anweisungen zu Geschwindigkeit, Temperatur und Materialfluss gibt. [vgl. 3D Modell in G-Code übersetzen](#3D-Modell-in-G-Code-%C3%BCbersetzen)
  
Homing
  ~ tbd
  
nivellierung
  ~ tbd

---

<a href="https://hackmd.io/@sethiele/3D-Druck-Einfuehrung-Boell">Einführung 3D Modellierung und Drucken</a> © 2026 by <a href="https://links.sethiele.de/">Sebastian Thiele</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">