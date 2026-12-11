---
title: So funktioniert Match Arena – Spielablauf und Engine erklärt
description: Ein Blick unter die Haube des Match-3-Duells – wie Treffer erkannt werden, wie Bonbons fallen, wie Kaskaden entstehen und wie der Computer seinen Zug wählt.
bild: ablauf-flussdiagramm.png
schema:
  "@context": https://schema.org
  "@type": TechArticle
  headline: So funktioniert Match Arena – Spielablauf und Engine
  inLanguage: de-DE
  dateModified: "2026-12-11"
  image: https://match-arena.readthedocs.io/assets/bilder/ablauf-flussdiagramm.png
---

# So funktioniert das Spiel

Das Handbuch-Duell ist eine kleine, offene Match-3-Engine in reinem JavaScript, ohne Frameworks und ohne Bilddateien für die Bonbons. Diese Seite erklärt, was nach jedem Wisch im Hintergrund passiert.

## Der Kreislauf eines Zugs

![Flussdiagramm: Tauschen, Prüfen, Räumen, Fallen, Auffüllen, Kaskade prüfen](assets/bilder/ablauf-flussdiagramm.png){ width="1200" height="560" loading="lazy" }

1. **Tauschen:** Zwei Nachbarfelder werden vertauscht, mit einer kurzen Animation.
2. **Prüfen:** Das Spiel sucht in allen Zeilen und Spalten nach drei oder mehr gleichen Bonbons.
3. **Räumen:** Gefundene Bonbons schrumpfen und verschwinden. Bei vier oder fünf in einer Reihe entsteht stattdessen ein Spezial-Bonbon.
4. **Fallen:** Jede Spalte wird von unten nach oben durchlaufen. Bonbons rutschen in Lücken nach. Das Spiel merkt sich, wie viele Felder jedes Bonbon fällt.
5. **Auffüllen:** Oben entstehen neue, zufällige Bonbons und fallen weich ins Brett.
6. **Kaskade prüfen:** Ergeben die nachgefallenen Bonbons neue Reihen, beginnt der Kreislauf ab Schritt 3 erneut.

## Das Datenmodell

Das Brett ist intern ein einfaches Feld mit 64 Zahlen von 0 bis 5, eine pro Bonbon-Sorte. Ein zweites Feld speichert, ob ein Feld ein Spezial-Bonbon trägt:

```js
var N = 8, TYPES = 6, MOVES = 12;
var b  = [];   // Bonbon-Sorte je Feld (0–5)
var sp = [];   // 0 = normal, 1/2 = Zuckerstange, 3 = Christbaumkugel
```

Die Bonbons selbst sind SVG-Symbole, die einmal im Dokument stehen und für jedes Feld per `<use>` wiederverwendet werden. Das hält die Seite klein und gestochen scharf auf jedem Bildschirm.

## Weiches Fallen

Für flüssige Animationen wird nicht jedes Bild einzeln berechnet. Stattdessen bekommt jedes fallende Bonbon eine CSS-Variable `--d` mit der Fallhöhe in Feldern. Eine CSS-Animation verschiebt es von oben an seinen Platz. Die Dauer wächst mit der Fallhöhe, damit weite Wege nicht hektisch wirken.

## Wie der Computer spielt

Der Computer probiert jeden möglichen Tausch auf dem Brett aus, rechnet die direkt geräumten Bonbons zusammen und bewertet Spezial-Bonbons höher. Er wählt den Zug mit der besten Bewertung. Kaskaden sieht er nicht voraus, was ihn schlagbar macht: Wer gezielt Kettenreaktionen vorbereitet, ist ihm einen Schritt voraus.

!!! info "Keine Daten, kein Tracking"
    Die Engine läuft vollständig in deinem Browser. Es werden weder Spielstände gespeichert noch Daten an einen Server gesendet.

Weitere Fachbegriffe erklärt das [Glossar](glossar.md).
