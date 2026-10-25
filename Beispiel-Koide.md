# Ein durchgerechnetes Beispiel: Symmetrie und Koide

[Zurück zu Station 4](https://github.com/Moriarty1982/QuantumSphere-Unfold/wiki/Dokumentfuehrer#4-vom-symmetriemuster-zur-zahl-das-koide-beispiel) · [English](https://github.com/Moriarty1982/QuantumSphere-Unfold/wiki/Worked-example-Koide)

Dieses Beispiel zeigt an einer kurzen Rechnung, wie der Companion eine zusätzliche Voraussetzung sichtbar macht. Quelle: [Koide and Local Kernel Construction](https://github.com/Moriarty1982/QuantumSphere-Unfold/blob/64973efe8409cfd2ae985fbbd17b4ebc95845780/sources/research/parts/koide-and-kernel.tex), `v480:koide-equal-norm`. Die Zahlen unten sind Lehrbeispiele, keine gemessenen Teilchenmassen.

## Schritt 1: Die untersuchte Größe

Wir betrachten drei nichtnegative Zahlen x₀, x₁, x₂, nicht alle null. In der Massenlesart wären das √m₀, √m₁, √m₂. Definiere:

K = (x₀² + x₁² + x₂²) / (x₀ + x₁ + x₂)².

Die Frage lautet: Welche zusätzliche Struktur erzwingt K = 2/3?

## Schritt 2: In Mittelwert und Abweichung zerlegen

Für x = (1,2,3) ist der Mittelwert A = 2. Der gemeinsame Anteil ist u = (2,2,2); die Abweichung d = (−1,0,1). Es gilt x = u + d. Weil die Einträge von d zusammen null ergeben, stehen u und d senkrecht aufeinander.

Daher gilt ‖x‖² = ‖u‖² + ‖d‖² = 12 + 2 = 14. Die Summe der Einträge ist 6, also K = 14/36 = 7/18.

## Schritt 3: Was erhält die Symmetrie?

Zyklisches Vertauschen ergibt (2,3,1) oder (3,1,2). Quadratsumme und Summe bleiben gleich, damit auch K. Die Symmetrie erklärt hier eine Erhaltung, aber keinen bestimmten Wert. Auch (1,1,1) ist zyklisch symmetrisch und hat K = 1/3.

## Schritt 4: Die fehlende Bedingung bestimmen

Allgemein ist u = A(1,1,1), also ‖u‖² = 3A² und (Σxᵢ)² = 9A². Daraus folgt:

K = 1/3 + ‖d‖²/(9A²).

Damit ist K genau dann 2/3, wenn ‖d‖² = 3A² = ‖u‖². Gemeinsamer Anteil und Abweichung müssen dieselbe quadrierte Norm haben.

## Schritt 5: Prüfen und einordnen

Ein exaktes Lehrbeispiel ist x = (1,1,4 + 3√2). Für x = (1,1,t) reduziert K = 2/3 sich auf t² − 8t − 2 = 0; der positive Wert t = 4 + 3√2 erfüllt das.

Das konstruiert einen zulässigen Dreiervektor. Es erklärt noch nicht, warum native Operatoren gerade die realen Leptonmassen und diese Normbedingung liefern. Der Gewinn der Rechnung ist präziser: Sie benennt, was ein weitergehendes Modell zusätzlich begründen muss.

**Selbstkontrolle:** Kannst du erklären, warum „zyklisch invariant“ und „gleich 2/3“ unterschiedliche Aussagen sind?

[Weiter zu Station 5](https://github.com/Moriarty1982/QuantumSphere-Unfold/wiki/Dokumentfuehrer#5-wie-würden-aus-der-struktur-massen-entstehen)
