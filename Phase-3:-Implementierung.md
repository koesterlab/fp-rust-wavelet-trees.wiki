In dieser Phase wird gruppenweise eine Rust-Bibliothek für Wavelet-Trees implementiert.


# Gruppen

| Gruppe | Mitglieder |
| ------ | ---------- |
| 1      | Alwin, Florian, Josef, Mirco |
| 2      | Achref, Kyle, Max, Alex M. |
| 3      | Leonhard, Jan, Andreas |
| 4      | Maximilian, Alex, Emmanuel |
| 5      | Henri, Ingo, Niklas |

# Funktionen

Folgende Funktionen sind zu implementieren. Über die Reihenfolge kann jede Gruppe selbst entscheiden.

* Implementierung von Pointer-basierten Wavelet-Trees, mit Unterstützung für ACCESS, RANK, SELECT, sowie (de-)serialisierung.
* Implementierung von Pointer-freien Wavelet-Trees, mit Unterstützung für ACCESS, RANK, SELECT, sowie (de-)serialisierung.
* Testfälle für alle Funktionen und Methoden.
* Repräsentation von Sequenzen mit Wavelet-Trees (aus gegebenem Iterator).
* Implementierung einer Graph-Bibliothek auf Basis von Wavelet-Trees.
* Optional: Implementierung von weiteren Anwendungsfällen (Binäre Relationen, Permutation, Point Grids, Anfragen auf numerischen Sequenzen)
* Optional: Implementierung von weiterführenden Strategien zur Reduzierung des Speicherverbrauchs und der Anfragegeschwindigkeit.

Die Rank/Select-Datenstruktur für Bitvektoren muss nicht selbst implementiert werden. Stattdessen kann die Implementierung aus [Rust-Bio](https://docs.rs/bio/0.20.3/bio/data_structures/rank_select/index.html) verwendet werden.

# Doc comments

Hier ist ein gutes [Beispiel](https://doc.rust-lang.org/rust-by-example/meta/doc.html) für doc comments.

# Nützliche Crates

Alle Crates aus den Vorträgen. Weitere Vorschläge können hier während der Implementierungsphase gesammelt werden.