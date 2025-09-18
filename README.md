# Python Übung: Datenbereinigung mit Test-Driven Development

## Vorbereitung

Für diese Übung verwenden wir `pipenv` für die Verwaltung der Abhängigkeiten:

```bash
# Installieren von pipenv (falls noch nicht vorhanden)
pip install pipenv

# Neues Projekt erstellen
mkdir data_cleaner
cd data_cleaner

# Virtuelle Umgebung erstellen und Abhängigkeiten installieren
pipenv install pytest
```

## Übungsbeschreibung

In dieser Übung entwickeln wir einen Datenbereinigungsprozess mit Test-Driven Development (TDD). Es gibt einen CSV-Datensatz mit inkonsistenten Personendaten, der normalisiert und bereinigt werden soll. Die Übung fokussiert sich auf das Schreiben von Unittests mit pytest, bevor der eigentliche Code implementiert wird.

## Anforderungen

1. Schreibe zuerst die Tests, dann die Implementierung (Test-Driven Development)
2. Nutze pytest für Ihre Tests
3. Implementiere eine Funktion zur Bereinigung der Daten
4. Gebe die bereinigten Daten im Terminal aus

## Datensatz

Die Daten liegen im folgenden Format vor:

```
Name|Geburtstag|Kinder|Gehalt
```

Speicher diese Daten in einer Datei `raw_data.csv`:

```
Name|Geburtstag|Kinder|Gehalt
Anna Müller|15.03.1985|2|45000
Max Schmidt|27.11.1978|Keine|52.000 €
Julia Weber|02.05.1990|0|48500
Thomas Becker|30.07.1965|3|62.500€
Sarah Fischer|14.02.1982|Nein|55000 €
Michael Wagner|19.09.1973|5|60.000
Laura Hoffmann|22.12.1992|0|42000
Felix Schneider|08.06.1987|1|49.500 €
Sophie Koch|31.01.1970|Keine Kinder|58000
David Meyer|04.08.1995|-|38.750 €
```

## Spezifikation für bereinigte Daten

Die bereinigten Daten müssen folgende Anforderungen erfüllen:

1. **Name**: Unverändert übernehmen
2. **Geburtstag**: Als `datetime.date`-Objekt im Format YYYY-MM-DD
3. **Kinder**: Als Integer-Wert
   - Textwerte wie "Keine", "Nein", "Keine Kinder" sollen zu 0 werden
   - Negative Werte oder fehlende Angaben (`-`) sollen zu 0 werden
4. **Gehalt**: Als Integer-Wert ohne Währungssymbol und Tausendertrennzeichen
   - Währungssymbole (€) entfernen
   - Tausendertrennzeichen (.) entfernen
   - Nachkommastellen abrunden (z.B. 49.500 € → 49500)

## Ausgabeformat

Die bereinigte Ausgabe soll im Terminal so erscheinen:

```
NAME                GEBURTSTAG      KINDER    GEHALT
Anna Müller         1985-03-15      2         45000
Max Schmidt         1978-11-27      0         52000
...
```

## Übungsschritte

### Teil 1: Tests schreiben

1. Erstelle eine Datei `test_data_cleaner.py`
2. Implementiere Tests für folgende Funktionen:
   - `parse_date(date_str)`: Konvertiert einen Datumsstring in ein date-Objekt
   - `parse_children(children_str)`: Konvertiert einen Kinder-String in einen Integer
   - `parse_salary(salary_str)`: Konvertiert einen Gehalts-String in einen Integer
   - `clean_data_row(row)`: Bereinigt eine komplette Datenzeile
   - `clean_data(data)`: Bereinigt alle Datenzeilen

Beispiele für Tests:

```python
from datetime import date
import pytest
from data_cleaner import parse_date, parse_children, parse_salary, clean_data_row

def test_parse_date_german_format():
    assert parse_date("15.03.1985") == date(1985, 3, 15)

def test_parse_date_invalid():
    with pytest.raises(ValueError):
        parse_date("invalid")

def test_parse_children_number():
    assert parse_children("3") == 3

def test_parse_children_text():
    # ...

def test_parse_children_invalid():
    # ...

def test_parse_salary_simple():
    # ...

def test_parse_salary_with_euro():
    # ...

def test_parse_salary_with_separator():
    # ...

def test_clean_data_row():
    row = {
        "Name": "Max Schmidt",
        "Geburtstag": "27.11.1978",
        "Kinder": "Keine",
        "Gehalt": "52.000 €"
    }
    cleaned = clean_data_row(row)
    assert cleaned["Name"] == "Max Schmidt"
    assert cleaned["Geburtstag"] == date(1978, 11, 27)
    assert cleaned["Kinder"] == 0
    assert cleaned["Gehalt"] == 52000
```

### Teil 2: Implementierung

Erstelle eine Datei `data_cleaner.py` und implementiere die Funktionen, bis alle Tests bestanden werden:

```python
from datetime import datetime
import csv
import re

def parse_date(date_str):
    """Konvertiert einen deutschen Datumsstring (DD.MM.YYYY) in ein date-Objekt"""
    # Implementieren Sie diese Funktion
    pass

def parse_children(children_str):
    """Konvertiert einen Kinder-String in einen Integer"""
    # Implementieren Sie diese Funktion
    pass

def parse_salary(salary_str):
    """Konvertiert einen Gehalts-String in einen Integer"""
    # Implementieren Sie diese Funktion
    pass

def clean_data_row(row):
    """Bereinigt eine Datenzeile"""
    # Implementieren Sie diese Funktion
    pass

def clean_data(data):
    """Bereinigt alle Datenzeilen"""
    # Implementieren Sie diese Funktion
    pass

def read_csv(filename):
    """Liest CSV-Daten aus einer Datei"""
    # Implementieren Sie diese Funktion
    pass

def display_data(data):
    """Zeigt bereinigte Daten im Terminal an"""
    # Implementieren Sie diese Funktion
    pass

def main():
    raw_data = read_csv('raw_data.csv')
    cleaned_data = clean_data(raw_data)
    display_data(cleaned_data)

if __name__ == "__main__":
    main()
```

### Teil 3: Ausführung und Überprüfung

1. Führen Sie die Tests aus: `pipenv run pytest test_data_cleaner.py -v`
2. Führen Sie das Programm aus: `pipenv run python data_cleaner.py`
3. Überprüfen Sie die Ausgabe im Terminal

## Bonus Aufgaben

1. Fügen Sie Tests für Randfälle hinzu (z.B. fehlende Werte, ungültige Formate)
2. Implementieren Sie parametrisierte Tests mit `@pytest.mark.parametrize`
3. Messen Sie die Testabdeckung mit `pytest-cov` (installieren Sie es mit `pipenv install pytest-cov`)
4. Erweitern Sie das Programm um zusätzliche Felder oder Validierungsregeln
