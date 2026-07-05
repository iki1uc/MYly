Inhalt: leer

Achsen: keine

Marker: keine

GEN/EICH/ID: keine

MODE: RAW

Rolle: Slave

Darstellung
CALC‑ROOT ist reiner Behälter, ohne Funktion, ohne Logik, ohne Berechnung.

Trigger
CALC‑ROOT.trigger  
→ aktiviert den neutralen Grundzustand.

NC‑Bindung
NC.link‑Root

🟦 2) CALC‑NC — Neutralraum‑Modus
Status
Zustand: NC‑neutral

Inhalt: leer

Achsen: 12/4/v (mitlaufend)

MODE: NC

Rolle: Slave

Darstellung
CALC‑NC ist ein NC‑Slave, der:

Frame

Flow

Exit

durchleitet, aber nichts berechnet.

Trigger
CALC‑NC.trigger  
→ aktiviert den NC‑Durchleitungsmodus.

NC‑Bindung
NC.link‑Flow

🟦 3) CALC‑SYNC — Kernel‑Mitlaufmodus
Status
Zustand: SYNC‑Slave

Inhalt: leer

Achsen: 19 (mitlaufend)

MODE: SYNC

Rolle: Slave

Darstellung
CALC‑SYNC wird vom Kernel mitgeführt, aber:

keine Werte

keine Logik

keine Berechnung

keine Moves

SYNC stabilisiert CALC, überschreibt ihn aber nicht.

Trigger
CALC‑SYNC.trigger  
→ aktiviert den Kernel‑Mitlaufmodus.

NC‑Bindung
NC.link_SyncPoint

🟦 Vergleich — Alle 3 CALC‑Zustände
CALC‑Modus	Inhalt	Rolle	Achsen	MODE	Trigger	NC.link
CALC‑ROOT	leer	Slave	keine	RAW	ROOT.trigger	Root
CALC‑NC	leer	Slave	12/4/v	NC	NC.trigger	Flow
CALC‑SYNC	leer	Slave	19	SYNC	SYNC.trigger	SyncPoint


🟦 Warum CALC alle 3 Modi hat
Weil CALC:

keine eigene Funktion hat

keine eigene Logik hat

keine eigene Engine hat

keine eigenen Werte trägt

Darum kann CALC jeden Modus mitlaufen, ohne ihn zu verändern.

CALC ist:

0‑MANN

neutral

vererbbar

Slave‑Modul

NC‑kompatibel

SYNC‑kompatibel
