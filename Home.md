# Fachprojekt: Entwicklung einer Rust-Bibliothek am Beispiel von Wavelet Trees

_Johannes Köster, TU Dortmund, SS 2019_

 Die Programmiersprache Rust erfreut sich in den letzten Jahren wachsender Beliebtheit. Neben tausenden Open-Source-Projekten erfolgt die derzeit stattfindende schrittweise Reimplementierung des Firefox-Browsers durch die Mozilla-Foundation in Rust. Des weiteren wurde Rust drei Jahre in Folge zur "most loved programming language" auf Stack Overflow gewählt. Ein Grund für diese Beliebtheit ist der Compiler von Rust, der es erlaubt Thread- und Speichersicherheit zur Kompilierzeit zu garantieren ohne Geschwindigkeitseinbußen hinnehmen zu müssen. Dies ist realisiert indem Speicherallokationen und -zugriffe einem neuartigen Konzept von "Ownership" und "Borrowing" unterworfen werden.

Ziel des Fachprojekts ist, mittels Rust eine robuste und schnelle Implementierung von Wavelet Trees als Programmierbibliothek zu realisieren. Wavelet Trees sind eine Datenstruktur zur komprimierten Speicherung von Zeichenfolgen. Ursprünglich wurden Wavelet Trees bei der Volltextindizierung eingesetzt. Seitdem haben sich diverse andere Anwendungsgebiete ergeben. Sie können eingesetzt werden um u.a. Graphen, Permutationen, Mengen, binäre Relationen und numerische Sequenzen speichereffizient zu repräsentieren.

Die Aufgabe der Studenten ist, auf Basis von aktueller Literatur, eine allgemein verwendbare, effiziente Implementierung von Wavelet Trees in Rust zu erstellen. Zudem sollen Interfaces für verschiedene Anwendungsgebiete designt werden. Dabei wird zum einen ein Einblick in ein neues theoretisches Feld, zum anderen in eine vielversprechende neue Programmiersprache gewonnen. Des weiteren hat sich gezeigt, dass die Beschäftigung mit den Konzepten von Rust hilft, ein besseres Verständnis für wichtige technische Aspekte der Programmierung zu entwickeln. 

## Plan

Das Fachprojekt ist in vier Phasen gegliedert.

1. [**Erlernen von Rust.**](Phase-1:-Rust) Dies geschieht durch das Studium des offiziellen Buchs gepaart mit praktischen Übungen.
2. **Erarbeiten und Präsentation von Hintergrundwissen.** Dies geschieht in 3er-Gruppen.
3. **Implementierung von Wavelet Trees als Rust-Bibliothek.** Dies geschieht ebenfalls in 3er-Gruppen, wobei die Gruppenmitglieder zuvor in unterschiedlichen Gruppen gewesen sein müssen.
4. **Abschlusspräsentationen.** Vorstellen von Implementierungsdetails, Herausforderungen und Design-Entscheidungen.

| Tag | Thema |
|-----|-------|
| 5.04.2019 | Einführung, praktische Übungen |
| 12.04.2019 | Praktische Übungen |
| 26.04.2019 | Praktische Übungen |
| 03.05.2019 | Vorbereitung der Vorträge |
| 10.05.2019 | Vorbereitung der Vorträge |
| 17.05.2019 | Vorträge (je 30min) |
| 24.05.2019 | Implementierung der Rust-Bibliothek |
| 31.05.2019 | Implementierung der Rust-Bibliothek |
| 07.06.2019 | Implementierung der Rust-Bibliothek |
| 14.06.2019 | Implementierung der Rust-Bibliothek |
| 21.06.2019 | Implementierung der Rust-Bibliothek |
| 28.06.2019 | Implementierung der Rust-Bibliothek |
| 05.07.2019 | Vorbereitung der Abschlusspräsentationen |
| 12.07.2019 | Abschlusspräsentationen |