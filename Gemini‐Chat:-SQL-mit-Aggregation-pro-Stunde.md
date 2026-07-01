
```sql
WITH StuendlicheDaten AS (
    -- Schritt 1: 15-Minuten-Werte pro Parkhaus und Stunde aggregieren
    SELECT 
        day AS datum,
        weekday(day) as wochentag,
        month(day) as monat,
        city,
        id,
        name,
        HOUR(fetch_ts) AS stunde,
        -- Berechnung der durchschnittlichen Belegung in Prozent pro Stunde
        AVG(((total - free) / total) * 100) AS avg_belegung_prozent
    FROM 
        pls_fetch_current
    WHERE 
        day >= '2026-06-01'
        AND total > 0 -- Verhindert Division durch 0, falls Datenfehler vorliegen
    GROUP BY 
        day, 
        weekday(day),
    	month(day),
        city,
        id,
        name,
        HOUR(fetch_ts)
),
SymbolischeDaten AS (
    -- Schritt 2: Prozentwerte in SAX-Symbole übersetzen
    SELECT 
        city,
        id,
        name,
        monat,
        wochentag,
        datum,
        stunde,
        CASE 
            WHEN avg_belegung_prozent BETWEEN 0 AND 20 THEN 'A'
            WHEN avg_belegung_prozent BETWEEN 21 AND 50 THEN 'B'
            WHEN avg_belegung_prozent BETWEEN 51 AND 80 THEN 'C'
            ELSE 'D' -- 81% bis 100% Belegung
        END AS symbol
    FROM 
        StuendlicheDaten
)
-- Schritt 3: Die Symbole pro Parkhaus und Tag zu einer Zeichenkette zusammenfügen
SELECT 
        city,
        id,
        name,
        monat,
        wochentag,
        datum,
	    name,
GROUP_CONCAT(symbol ORDER BY stunde SEPARATOR '') AS sax_string,
    LENGTH(GROUP_CONCAT(symbol ORDER BY stunde SEPARATOR '')) AS sax_string_len
FROM 
    SymbolischeDaten
GROUP BY 
    datum,
    city,
    id,
    name
-- Filtert unvollständige Tage heraus (nur Tage mit exakt 24 Stunden)
HAVING 
    sax_string_len = 24
ORDER BY 
    datum,
    city,
    name;
```

