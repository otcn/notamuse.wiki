## Writing Issues

Schönere Issues schreiben:

https://upthemes.com/blog/2014/02/writing-useful-github-issues/

## Inspecting Code Bugs

Code Probleme selbst nachvollziehen:

https://www.lifewire.com/get-inspect-element-tool-for-browser-756549

## Interview Answers

Scheinbar hat Kirby mit der Kombination "Doppelpunkt-Leerzeichen" Probleme. Versucht es stattdessen mal mit dem html Ausdruck "`&nbsp;`" für "non-breaking space":	

`AH:&nbsp;Hallo, ich bin Amelie …`

Oder möglicherweise hilft es, den Doppelpunkt durch seine html-Entsprechung zu ersetzen:

`AH&#58; Hallo, i bims …`


## Links

Interner link zu einem interview:

`<a href="../interviews/anna-haas">Anna Hass' Interview</a>`

Interner link zu einem bestimmten abschnitt in einem interview:

`<a href="../interviews/anna-haas#id123">Anna Hass' Antwort</a>`

Externer link:

`<a href="www.google.de">Hier geht's zu Google</a>`

Oben seht ihr die html-Schreibweise für Links. Kirby scheint aber auch seinen eigenen Syntax diesbezüglich zu haben. Alternativ zu obigem funktioniert wahrscheinlich diese Schreibweise:

`(link: https://www.google.de/ text: Klick hier um zu Google zu gelangen!)`


## Bedingte Trennstriche:

Bedingte Trennstriche können mit `&shy;` eingegeben werden. Das ist bei uns hauptsächlich in den question-titles (im Panel "Questions" und "Alternative Questions") sinnvoll. `&shy;` wird im Panel einfach an die entsprechenden Stellen im Text geschrieben.