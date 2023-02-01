
# Documentation

  - > *Main documentation*: this document which references the main
    
      - > JIRA [<span class="underline">\[SGS-63\] 132-4
        > \[Weiterentwicklung NGDI\] Erstellung eines Geodienste
        > Harvesters - JIRA
        > swisstopo</span>](https://jira.swisstopo.ch/browse/SGS-63)
    
      - > ACTA NOVA [<span class="underline">Acta Nova VBS PRD CH
        > 4.7.10001.10002 Neon (Release) - Dossier "132-4
        > \[Weiterentwicklung NGDI\] Erstellung eines Geodienste Harve…
        > (swisstopo-542.1-1/5/12)"
        > anzeigen</span>](https://www.vbs.gever.admin.ch/web/Main.wxe?ObjectToOpenID=%24File%7cA294CE5E-54CD-4096-AE99-912E7FCFE188&UserInteractionNumberToUse=22)

  - > *Initial spec (Tender)*:
    
      - > [<span class="underline">https://github.com/GeoUnconference/discussions/discussions/38</span>](https://github.com/GeoUnconference/discussions/discussions/38)

  - > *Offer ACTA NOVA*:
    
      - > [<span class="underline">https://object.gever.admin.ch:443/web/?ObjectToOpenID=%24ActaNovaDocument%7C5DCA7669-3051-4A58-9FF0-B372E4D18273\&TenantID=195\&OpenContentOfProperty=UnifiedIDocument</span>](https://object.gever.admin.ch:443/web/?ObjectToOpenID=%24ActaNovaDocument%7C5DCA7669-3051-4A58-9FF0-B372E4D18273&TenantID=195&OpenContentOfProperty=UnifiedIDocument)

  - > *Vertrag*:
    
      - > [<span class="underline">https://object.gever.admin.ch:443/web/?ObjectToOpenID=%24ActaNovaDocument%7CB3DADB68-2B9B-4B55-8279-9679825691A8\&TenantID=195\&OpenContentOfProperty=UnifiedIDocument</span>](https://object.gever.admin.ch:443/web/?ObjectToOpenID=%24ActaNovaDocument%7CB3DADB68-2B9B-4B55-8279-9679825691A8&TenantID=195&OpenContentOfProperty=UnifiedIDocument)

# Project Canvas 

  - > *Vision*:

<table>
<thead>
<tr class="header">
<th><p><em><strong>Vision:</strong></em></p>
<p>Im Rahmen der GeoUnconference Veranstaltung vom 13.10.2022, wurde verdeutlicht, dass ein "Portal" fehlt, welches als Single Point of Entry die Daten in den öffentlichen Geodiensten in einem Katalog zusammengefasst (aggregiert und harmonisiert) und den Nutzenden den Swiss Geo Data Lake aufzeigt. Ein Harvester, welcher kontinuierlich die öffentlichen Geodienste (OGC Services) der</p>
<p>Schweiz automatisiert auf- und nachführt, ist ein erster Schritt in die Richtung eines solchen Online Portals, welches die verfügbaren öffentlichen Geodienste als Katalog bündelt und zur Verfügung stellt. Erster POC <a href="https://github.com/davidoesch/geoservice_harvester_poc"><span class="underline">https://github.com/davidoesch/geoservice_harvester_poc</span></a></p></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>Stakeholders</strong></p>
<ul>
<li><p>DatenNutzer</p></li>
<li><p>Developer</p></li>
<li><p>Datenbereitsteller</p></li>
<li><p>Map.geo.admin.ch Betreiber</p></li>
<li><p>Metadatenportal Betreiber</p></li>
</ul></td>
<td><p><strong>Need</strong></p>
<p>- Welche Daten sind via Dienste in der Schweiz PHYSISCH AKTUELL verfügbar ,</p>
<p>- Vorhalten der Information</p>
<p>- Data Provisioning (Download/API)</p></td>
<td><p><strong>Product</strong></p>
<p>- Backend for (C)RUD</p>
<p>- Front End h2m/ API/ Documentation</p>
<p>-</p></td>
<td><p><strong>Value</strong></p>
<p>- Datennutzer findet Daten basierend auf Metadaten der Dienste via H2M interface und API</p>
<p>- Datenbereitsteller wird motiviert, fehlende Metadaten zu ergänzen</p>
<p>- estimate CAPEX/OPEX für Betrieb in BGDI</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

  - > Goals
    
      - > *<span class="underline">Aufbau und Betrieb Prototoyp im
        > Zeitraum 12 Monate</span>*
    
      - > *Ziel des vorliegenden Auftrags ist die Erstellung eines
        > Prototyps, welcher die öffentlich verfügbaren Geodienste
        > indiziert, sowie ihre Verfügbarkeit überprüft. Dieser wird für
        > die Zielgruppe von Nutzenden, welche nicht mit dem Aufbau der
        > NDGI vertraut sind, die Suche nach Daten in Geodiensten
        > erleichtern, wie auch Entwicklern von weiteren Diensten, die
        > auf Geodiensten basieren einen einfachen Zugang über eine
        > Schnittstelle bieten.*
    
      - > *Der Prototyp ermöglicht bessere Ressourcenschätzung für
        > Umsetzung und allfälligen Betrieb in der BGDI*

<table>
<thead>
<tr class="header">
<th><p><em><strong>Deliverable</strong></em></p>
<p><em><strong>Die Lieferantin konzipiert einen Geodienst Harvester für die öffentlich verfügbaren Geodienste der Schweiz, erstellt einen entsprechenden Prototypen für die Erfassung von Diensten, deren Harvesting und Darstellung der Daten und testet die Integration des Prototyp Geodienst Harvester in die Infrastruktur von geo.admin.ch über eine standardisierte API/Schnittstelle. Die Leistungen werden im Rahmen von 4 Arbeitspaketen definiert</strong></em></p></th>
<th><em><strong>Ticket</strong></em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><em>Arbeitspaket 1: Konzeption des Geoservice Harvesters</em></p>
<p><em>Das Arbeitspaket 1 beinhaltet die Konzeption des Aufbaus und Funktionalitäten des Geoservice Harvesters für die öffentlich verfügbaren Geodienste der Schweiz. Dies umfasst Recherchen zu Aufbau und Umsetzung, die Planung der Architektur und Modellierung des Geoservice Harvesters, den Geoservice Harvester und dessen Funktionalitäten, sowie die Schnittstellendefinitionen (API).</em></p>
<p><em>Die Resultate des Arbeitspaketes Konzeption werden im Konzeptdokument im gleichen Repository, wie die Implementation der Software verwaltet wird, zur Verfügung gestellt. Das Dokument in DE oder EN Sprache umfasst nebst der Architektur, der Schnittstellendefinition, Datenmodell, den Funktionsumfang. Im Funktionsumfang wird zwischen notwendigen und erweiterten Funktionen unterschieden, wobei im Rahmen des Projekts bei der Implementierung des Prototyps der Fokus auf der Umsetzung der notwendigen Funktionen gelegt wird und die Umsetzung erweiterter Funktionen im Rahmen des Projektstandes tiefer priorisiert und optional behandelt werden.</em></p>
<p><em><strong>D1 Dokument:</strong></em></p>
<p><em>Konzept Architektur Geoservice Harvester mit Schnittstellendefinition, in einer geeigneten Dokumentation als Grundlage für die weitere Projektbearbeitung</em></p></td>
<td></td>
</tr>
<tr class="even">
<td><p><em>Arbeitspaket 2: Umsetzung Geoservice Harvester Prototyp</em></p>
<p><em>Das Arbeitspaket 2 umfasst die Implementierung des Prototypen Geoservice Harvesters. Dies beinhaltet den Aufbau und die Implementierung der Architektur mit Umsetzung in einem öffentlich zugänglichen Repository (Änderungen im Verlaufe des Projekts durch Projektpartner vorbehalten), auf Basis der Konzeption im Arbeitspaket 1 definierten Architektur, Datenmodell und notwendigen und erweiterten Funktionsumfang.</em></p>
<p><em>Deliverable:</em></p>
<p><em><strong>D2 Prototyp</strong></em></p>
<p><em>Geoservice Harvester für die öffentlich verfügbaren Geodienste der Schweiz</em></p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><em>Arbeitspaket 3: Testen und Schnittstellenintegration des Geoservice Harvester</em></p>
<p><em>Das Arbeitspaket 3 umfasst das Testen und Fehlerbehebung des Funktionsumfangs des Geoservice Harvester, sowie die Implementation und Testen der Schnittstelle zu geo.admin.ch. Der Prototyp Geoservice Harvester ist öffentlich verfügbar und kann für Testzwecke genutzt werden.</em></p>
<p><em>Deliverable:</em></p>
<p><em><strong>D3 Prototyp</strong></em></p>
<p><em>Geoservice Harvester mit aktualisierter Dokumentation</em></p></td>
<td></td>
</tr>
<tr class="even">
<td><p><em>Arbeitspaket 4: Wartung des Geoservice Harvester</em></p>
<p><em>Das Arbeitspaket 4 umfasst die Wartung des Geoservice Harvesters während der definierten Projektdauer, dies umfasst die Sicherstellung der Funktion der für die Lauffähigkeit notwendigen Kernfunktionalitäten.</em></p>
<p><em>Deliverable:</em></p>
<p><em><strong>D4 Dokumentation Wartung</strong> (Issues) im Code Repository</em></p></td>
<td></td>
</tr>
</tbody>
</table>

  - > Milestones

![image](https://user-images.githubusercontent.com/4577727/213127143-65c88e96-0174-49ce-a2b3-fa76d7b988fa.png)

  - > Team:
    
      - > FHNW
        
          - > Pia Bereuther PL

          - > Fiona Tiefenbacher

          - > Elia Ferrari
        
          - > Friedrich Striewski
        
    
      - > Swisstopo
        
          - > David Oesch Projektleiter
        
          - > Pasquale Di Donato Technischer Projektleiter

*<span class="underline">Mitwirkungsobliegenheiten des
Auftraggebers</span>*

> *- Cloud Infrastruktur der BGDI ( Computing und Storage) falls nötig*
> 
> *- Technische Anleitung zur Nutzung der Geodateninfrastruktur /
> Guidelines - doc*

*<span class="underline">Abnahme der Leistungen der
Auftragnehmerin</span>*

![image](https://user-images.githubusercontent.com/4577727/213127290-10acad04-b3f3-44f1-b8e8-5b2ffeaf982c.png)
> 
> *<span class="underline">-\> Abnahmeprotokoll via Tickets:</span>*

  - >

  - > Time : Tracking hours *Spreadsheets:*
    
      - > *EPICS: monthly: ticket / hours/ employee/*
    
      - > *Admin hours : date, hours , employee ; description*
    
      - > *FHNW: Github*
    
      - > *Summary accounting: to be done by swisstopo*
    
      - > *Acceptance Protocol: PR/ closed Tickets*

  - > *Ressources*
    
      - > *Technical: swisstopo AWS cloud if needed*
    
      - > *Github: provided by FHNW*

  - > *Stakeholders Organigramm Geoharvester*
    
      - > *To be done*
        
          - > *Steuerung*
        
          - > *Führung*
        
          - > *Ausführung*

  - > *Quality*
    
      - > *Acceptance criteria defined in tickets,*
    
      - > *Operations: Best effort*
    
      - > *Dev environment only (no Int / Prod / Deploy needed)*

  - > *Risks*

<table>
<thead>
<tr class="header">
<th><em>Description</em></th>
<th><em>likelihood of occurrence [1-3]</em></th>
<th><p><em>Impact degree</em></p>
<p><em>[1-3]</em></p></th>
<th><em>Risk</em></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><em>Agile Adaption of the plan. Check early for alternative if we have resistance</em></td>
<td><em>3</em></td>
<td><em>3</em></td>
<td><em>9</em></td>
</tr>
<tr class="even">
<td><em>Maturity existing components -&gt; try out different solution don’t stick the first option</em></td>
<td><em>3</em></td>
<td><em>2</em></td>
<td><em>6</em></td>
</tr>
<tr class="odd">
<td><em>Timeline / Budget: monthly decision is to late -&gt; give up to date numbers weekly .Small steps will increase reliability ( PM Limits) -&gt; Timebox approach ( give us a decision point )</em></td>
<td><em>2</em></td>
<td><em>3</em></td>
<td><em>6</em></td>
</tr>
</tbody>
</table>

  - > *Chances*
    
      - > *Estimate operational costs*
    
      - > *Techn exploration.*

  - > *Collaboration*
    
      - > *Telco : MS TEAMS*
        
          - >

<!-- end list -->

  - > *Notification: Teams:*

<!-- end list -->

  - 
  - > *Meetings:*
    
      - > *Sprints: 2 Weeks -weekly meetings one hour*
    
      - > *Monday  1400-1430 invite*
        
          - > *Plan do review based meeting*

<!-- end list -->

  - > *Absences*
    
      - > *Vacation/ Part time:
        > [<span class="underline">https://docs.google.com/spreadsheets/d/1NbxX66SkRSnbT0EYixfS5kWlgupG17-Al7ep0rfLhDE/edit\#gid=0</span>](https://docs.google.com/spreadsheets/d/1NbxX66SkRSnbT0EYixfS5kWlgupG17-Al7ep0rfLhDE/edit#gid=0)*

## To Dos

  - 
## Backlog

  - 
