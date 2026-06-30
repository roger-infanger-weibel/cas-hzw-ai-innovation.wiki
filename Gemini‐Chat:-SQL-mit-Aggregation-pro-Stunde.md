```sql
WITH StuendlicheDaten AS (
    -- Schritt 1: 15-Minuten-Werte auf Stunden-Ebene aggregieren
    SELECT 
        day AS datum,
        HOUR(fetch_ts) AS stunde,
        -- Berechnung der durchschnittlichen Belegung in Prozent pro Stunde
        AVG(((total - free) / total) * 100) AS avg_belegung_prozent
    FROM 
        pls_fetch_current
    WHERE 
        day >= '2026-01-01'
        AND total > 0 -- Verhindert Division durch 0, falls Datenfehler vorliegen
    GROUP BY 
        day, 
        HOUR(fetch_ts)
),
SymbolischeDaten AS (
    -- Schritt 2: Prozentwerte in SAX-Symbole übersetzen
    SELECT 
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
-- Schritt 3: Die Symbole pro Tag zu einer Zeichenkette zusammenfügen
SELECT 
    datum,
    GROUP_CONCAT(symbol ORDER BY stunde SEPARATOR '') AS sax_string
   ,LENGTH(GROUP_CONCAT(symbol ORDER BY stunde SEPARATOR '')) AS sax_string_len
FROM 
    SymbolischeDaten
GROUP BY 
    datum
ORDER BY 
    datum;
```