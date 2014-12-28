Welcome to the WCM-timetable wiki!

### Primärquelle für Modulbeschreibungen
Wir benutzen zur Zeit die PDFs von der ifi-Seite:  
http://www.informatik.uni-leipzig.de/ifi/studium/studiengnge/ba-inf/ba-inf-module.html  
http://www.informatik.uni-leipzig.de/ifi/studium/studiengnge/ma-inf/ma-inf-module.html

Es gibt die gleichen Dokumente auch in den amtlichen Bekanntmachungen:  
http://www.zv.uni-leipzig.de/universitaet/profil/entwicklungen/amtliche-bekanntmachungen.html?kat_id=272  
http://www.zv.uni-leipzig.de/universitaet/profil/entwicklungen/amtliche-bekanntmachungen.html?kat_id=273  
Um zu den Dokumenten zu kommen, muss man allerdings erst diesem XPath folgen:  
`//*[@id="dok1"]/table/tbody/tr[3]/td/p/a`

Keine Ahnung, ob es noch eine andere Schnittstelle gibt, um an diese amtlichen Bekanntmachungen zu kommen.
Die amtlichen Bekanntmachungen sind eine größere Datenquelle (falls der Stundenplan auf andere Studiengänge erweitert werden soll), allerdings ist man von der HTML-Struktur der Seite abhängig.

Optimal wäre natürlich ein Zugang zur Primärquelle der Daten in den PDFs (außer es sind MS-Word-Dokumente...).

### Zugang zu Stundenplandaten

öffentlicher Sparql-Zugang: http://pcai003.informatik.uni-leipzig.de:8892/sparql

Beispielanfrage:

    SELECT ?label ?lv ?modul ?kurs ?unit ?sgsemester ?start ?end ?location
    WHERE
    {
      ?lv rdf:type od:LV .
      ?kurs od:containsLV ?lv .
      ?unit od:containsKurs ?kurs .
      ?unit od:relatedModule ?modul .
      ?unit od:recommendedFor ?sgsemester .
      ?sgsemester od:toStudiengang <http://od.fmi.uni-leipzig.de/studium/Inf.Master> .
      ?lv rdfs:label ?label .
      ?lv od:beginsAt ?start .
      ?lv od:endsAt ?end .
      ?lv od:locatedAt ?location .
      FILTER regex(str(?lv), "http://od.fmi.uni-leipzig.de/s15/")
    }
Komischerweise ist das Präfix "ods:" nicht automatisch aktiv, deswegen ist die URI zu _Inf.Master_ noch ausgeschrieben.  
Diese Anfrage liefert einige Duplikate zurück (vermutlich wegen mehrerer Pfade über sgsemester). Keine Ahnung, ob man die noch in der Anfrage oder erst hinterher filtern kann.
Wir werden vermutlich sowieso einige Duplikate in unsere Datenbank aufnehmen, denn wir müssen manche Lehrveranstaltungen mehreren Modulen zuordnen. (In der LV-Tabelle wäre dann das Paar (Modulnummer, Lehrveranstaltung) unique.)