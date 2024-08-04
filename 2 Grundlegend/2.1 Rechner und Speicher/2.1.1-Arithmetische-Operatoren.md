# Arithmetik


Python funktioniert wie ein normaler Rechner und kann alle Arithmetik berechnen:
- Addition
- Subtraktion
- Multiplikation
- Division

Python kann viel mehr! Beginnen Sie hier mit [Arithmetische Operatoren Beispiele](https://github.com/p-spohr/HTW-Berlin-Pytorium/blob/main/2-Grundlegend/2.1-Rechner-und-Speicher/2.1.1-Arithmetische-Operatoren/beispiele.py). 

Üben Sie verschieden Operatoren und sichten Sie mehr Beispiele auf die [Python Documentation](https://docs.python.org/3/tutorial/introduction.html#using-python-as-a-calculator).

Nachdem Sie alles geübt haben, lösen Sie die Aufgaben für Ihre Lernzielkontrolle.


# Lernzielkontrolle


## 1. Aufgabe

Was ist die Ausgabe?
```Python
4 + 3 * 2
```
<details>
<summary>Lösung</summary>

<br>

> 10

Multiplikation kommt vor Addition
</details>


## 2. Aufgabe

Was ist die Ausgabe?
```Python
2 * (1 == 1) + 1
```
<details>
<summary>Lösung</summary>

<br>

> 3

True ist 1, False ist 0
<br>
2 * 1 + 1 ist 3
</details>


## 3. Aufgabe

Was ist die Ausgabe?
```Python
'X' * (194 % 10)
```
<details>
<summary>Lösung</summary>

<br>

> XXXX

% heißt Modus und 194 % 10 hat 4 Rest
<br>
'X' * 4 dupliziert X viermal
</details>


## 4. Aufgabe

Erzeugen Sie diese Ausgabe in nur einer Zeile (manuell schreiben vermeiden).
> 'Ich habe 4590459045904590459045904590459045904590 Erdbeeren!?!?!?!?!?!?!?!?!?!?'

<details>
<summary>Lösung</summary>

<br>

```Python
'Ich habe ' + '4590' * 10 + ' Erdbeeren' + '!?' * 10
```

</details>


## 5. Frage

Ergibt der Code True oder False? Warum?
```Python
'45390'[3] == 9
```

<details>
<summary>Lösung</summary>

<br>

> False

Zur Erinnerung: Index beginnt auf 0!

Obwohl '45390'[3] '9' ist, die ist ein **str** und nicht ein **int** wie 9
<br>
Wir besprechen Datentypen als Nächstes
</details>

<br>



