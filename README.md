# 🛡️ Argon2
## Memory-Hard Password Hashing Function

---

- ***Problem:*** *PBKDF2 & bcrypt schützen nur suboptimal gegen GPUs & ASICs*
- ***Ansatz:*** *Ein Schutz-Mechanismus sollte viel mehr RAM beanspruchen*
- ***Zweck:*** *Parallelität bei Brute-Force Attacken ineffizienter machen*
- ***Award:*** *Argon2 gilt seit 2015 als die wohl sicherste Möglichkeit*

---

<h3><details><summary>&nbsp;<b>📺 Videos</b></summary><h6>

- &nbsp; (22:58) [Argon2 Code Explain in Detail (NodeJs)](https://www.youtube.com/watch?v=RjHwocJNwtM)
- &nbsp; (04:29) [Recap: Hashing, Salt & Pepper](https://www.youtube.com/watch?v=--tnZMuoK3E)
- &nbsp; (03:56) [Argon2 in Python (Basics)](https://www.youtube.com/watch?v=gZw5UKXna1Q)
- &nbsp; (12:50) [Argon2 im Backend (Python)](https://www.youtube.com/watch?v=0l0ygSCT_q8)
- &nbsp; (08:45) [Password Derivation Functions compared](https://www.youtube.com/watch?v=qgpsIBLvrGY)
- &nbsp; (11:09) [Best Algorithm for Password Protection?](https://www.youtube.com/watch?v=qQAhprPM5lw)
- &nbsp; (06:23) [Argon2 in NodeJs (Tutorial)](https://www.youtube.com/watch?v=xQa6lmu4QDc)
- &nbsp; (17:22) [Argon2 in Python (Tutorial)](https://www.youtube.com/watch?v=0rHGnpH2_h8)


</h6></details></h3>
<h3><details><summary>&nbsp;<b>🖼️ Abbildungen</b></summary><h6>

- **KONZEPT**
<img width="784" height="370" alt="argon2_img2" src="assets/f96005b0-3c17-4eff-92f4-df8cbe93ba1b.png" />

---

- **OFFIZIELLES DIAGRAMM**
- Eingaben (links) laufen über Hashfunktion (H=Blake2b) und befüllen Matrix aus (p=Lanes) und 4 Slices (Abschnitte)
- Abhängigkeiten der parallelen Speicherblöcke (p=Lanes) (untereinander)
- Finales Zusammenführen (XOR) zum Krypto-Tag (unten rechts)
<img width="3269" height="1397" alt="argon2_img1" src="assets/746be88a-d41f-4437-a9fc-537bfa7e768a.png" />

---

- **KOMPRESSIONSFUNKTION**
- Interne Kompressionsfunktion (G) nimmt zwei 1024-Byte-Blöcke (X) und (Y), führt sie zusammen und schickt die Zeilen (R) und Spalten (Q) durch die Rounds (P) des Blake2b-Algorithmus
- Z = Interne Zwischenmatrix am Ende jeder Berechnungsrunde
- Nach finalem XOR (unten rechts) wird der endgültige 1024-Byte-Block im RAM abgelegt

<img width="749" height="387" alt="argon2_img3" src="assets/fb961489-d3a3-4b96-9d8e-176559cf4405.webp" />

</h6></details></h3>
<h3><details><summary>&nbsp;<b>📒 Weitere Quellen</b></summary><h6>

- [Argon2 Spezifikation (Original Paper)](https://www.password-hashing.net/argon2-specs.pdf)
- [RFC 9106 (IETF Standard)](https://www.rfc-editor.org/rfc/rfc9106)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [Password Hashing Competition (PHC)](https://www.password-hashing.net/)
- [Wikipedia (DE)](https://de.wikipedia.org/wiki/Argon2)
- [Argon2 Online Tool](https://argon2.online/)

</h6></details></h3>

---


<h3><details><summary>&nbsp;<b>⚙️ Input & Output</b></summary><h6>

```
┌─────────────────────────────────────────────────────────┐─────────────────────────────┐
│ Parameter Name   │ Beschreibung                         │ Python: argon2.low_level    │
│                  │                                      │ hash_secret_raw(...)        │
├──────────────────┬──────────────────────────────────────┤─────────────────────────────┤
│ Passwort (P)     │ Das Geheimnis des Nutzers:           │  secret: bytes              │
│                  │ z.B. Login-Passwort oder Seed Phrase │                             │
├──────────────────┼──────────────────────────────────────┤─────────────────────────────┤
│ Salt (S)         │ Zufällige Bytes (mind. 128 Bit):     │ salt: bytes                 │
│                  │ Verhindert gleiche Hashes für        │                             │
│                  │ gleiche Passwörter (Rainbow Tables)  │                             │
├──────────────────┼──────────────────────────────────────┤─────────────────────────────┤
│ Speicher (m)     │ RAM-Verbrauch in Kibibytes:          │ memory_cost: int            │
│                  │ OWASP 2024: mind. 19 MiB (19.456)    │                             │
├──────────────────┼──────────────────────────────────────┤─────────────────────────────┤
│ Iterationen (t)  │ Anzahl der Durchläufe über den RAM:  │ time_cost: int              │
│                  │ OWASP 2024: mind. 2                  │                             │
├──────────────────┼────────────────────────────────────-─┤─────────────────────────────┤
│ Parallelität (p) │ Anzahl Threads (Lanes):              │ parallelism: int            │
│                  │ OWASP 2024: 1 (typisch)              │                             │
├──────────────────┼──────────────────────────────────────┤─────────────────────────────┤
│ Ziellänge        │ Gewünschte Ausgabelänge in Bytes:    │ hash_len: int               │
│                  │ Typisch: 32 Bytes (256 Bit)          │                             │
└──────────────────┴──────────────────────────────────────┘─────────────────────────────┘
   │
   ▼
Hash (Output): Langer, starker Schlüssel, z.B:
$argon2id$v=19$m=19456,t=2,p=1$c29tZXNhbHQ$RdescudvJCsgt3ub+b+dWRWJTmaaJObG

→ Das Ergebnis enthält alle Parameter kodiert (PHC String Format)
→ Selbst gespeicherter Hash verrät nichts über das Passwort
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🔄 Die Funktion</b></summary><h6>

***Vereinfachte Darstellung***

```
SCHRITT 1 – Initialisierung:
────────────────────────────────────────────────────────────────────────
H₀  = Blake2b( Passwort || Salt || m || t || p || ... )
→ Basis-Hash aus allen Eingaben, dient als Startwert
→ Blake2b weil: schnell, sicher, keine Length-Extension

SCHRITT 2 – Speicher-Matrix befüllen:
────────────────────────────────────────────────────────────────────────
Memory[0..m] = m × 1 KiB Blöcke (= m Kibibytes RAM)
→ Jede Lane (Thread) füllt ihren eigenen Speicherbereich
→ Blocks[i] = Compress( Blocks[ref1] XOR Blocks[ref2] )
→ ref1, ref2 = pseudozufällige Referenzen auf frühere Blöcke
→ Reihenfolge ist datenabhängig → kein paralleles Vorberechnen

SCHRITT 3 – Mehrfach-Durchläufe (Iterationen):
────────────────────────────────────────────────────────────────────────
→ Gleiche Matrix wird t-mal neu überschrieben
→ Jeder Durchlauf liest und schreibt alle m Blöcke
→ Kein Abkürzen möglich: gesamter RAM muss t-mal durchlaufen werden

SCHRITT 4 – Finalisierung:
────────────────────────────────────────────────────────────────────────
→ Alle Lanes werden XOR-kombiniert (synchronisiert)
→ Blake2b( letzter Block ) → finaler Hash
→ Ausgabe in gewünschter Länge
```

> **Warum RAM-abhängige Referenzen?**  
> Der Zugriffspfad durch den Speicher hängt von den Daten selbst ab.  
> Kein Angreifer kann Blöcke weglassen oder überspringen –  
> die Korrektheit des Ergebnisses erfordert den vollständigen Speicher.

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🔷 Varianten</b></summary><h6>

| Variante | Speicherzugriff         | Gegen GPU        | Gegen Side-Channel    | Einsatzbereiche                   |
|:-------- |:----------------------- |:---------------- |:--------------------- |:--------------------------------- |
| Argon2d  | Datenabhängig           | Maximum          | Schwach               | Krypto/PoW (kein Side-Channel)    |
| Argon2i  | Datenunabhängig         | Geringer         | Sicher                | Ableitungen in sicherer Umgebung  |
| Argon2id | Hybrid (i → d)          | Stark            | Ausreichend           | Vielen Szenarien (universal)      |

```
Argon2id: oft beste Wahl in der Praxis:
────────────────────────────────────────────────────────────────────────
Erste Hälfte des 1. Passes → Argon2i (datenunabhängig)
→ Schützt gegen Side-Channel in der Aufwärmphase
Rest aller Passes → Argon2d (datenabhängig)
→ Maximiert Resistenz gegen GPU-Angriffe
────────────────────────────────────────────────────────────────────────
→ RFC 9106 empfiehlt Argon2id für alle neuen Systeme
→ OWASP empfiehlt Argon2id als erste Wahl seit 2023
```

</h6></details></h3>

---

> **Merksatz:** Argon2 macht Passwort-Hashing absichtlich teuer in Zeit & RAM.  
> Wer angreift, muss bei jedem Versuch Speicher verwenden. Das skaliert nicht.

---

<h3><details><summary>&nbsp;<b>📋 Use Cases</b></summary><h6>

| Anwendung        | Zweck                                                 |
| ---------------- | ----------------------------------------------------- |
| Passwort-Hashing | Nutzerdaten in Datenbanken sicher speichern           |
| Passwort-Manager | Master-Passwort → Verschlüsselungsschlüssel ableiten  |
| Key Derivation   | Passwort → kryptografischer Schlüssel (wie PBKDF2)    |
| Cryptocurrencies | Memory-Hard PoW in Datenschutz-Coins (z.B. Monero)    |
| Betriebssysteme  | Linux (libpam), macOS, Windows (Credential Guard)     |
| Web-Frameworks   | Django, Laravel, Spring Security                      |

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🟰 Vergleich</b></summary><h6>

```
Parameter           Zeit/Versuch    GPU-Vorteil     Attacks/Sec (A100 GPU)
──────────────────  ──────────────  ──────────────  ───────────────────────
PBKDF2 (600k)       ~0,6 ms         ~10.000×        ~1.700 / Sek
bcrypt (cost 12)    ~250 ms         ~30×            ~4 / Sek
Argon2id (64 MiB)   ~100 ms         ~2-3×           ~10 / Sek
Argon2id (256 MiB)  ~400 ms         ~1×             ~2 / Sek
──────────────────  ──────────────  ──────────────  ───────────────────────
→ Ab ~256 MiB: GPU hat keinen Vorteil mehr (Speicher ist der Engpass)
→ ASIC-Bau für Argon2 wirtschaftlich nicht lohnend
→ Legitimer Login: 1 Versuch, akzeptable Wartezeit
→ Angreifer: Millionen Versuche × viel RAM = astronomische Kosten
```

```
OWASP-Empfehlung 2024 (Argon2id):
  m = 19.456 KiB   (19 MiB)
  t = 2            (Iterationen)
  p = 1            (Parallelität)
────────────────────────────────────────────────────────────────────────
→ Sicher genug für meiste Web-Apps
→ Für hohe Sicherheitsanforderungen: 
→ m = 64 MiB oder mehr
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🕰️ History</b></summary><h6>

| Kriterium              | PBKDF2             | bcrypt      | scrypt            | Argon2id               |
| ---------------------- | ------------------ | ----------- | ----------------- | ---------------------- |
| Jahr                   | 📆 1999           | 📆 1999     | 📆 2009           | 📆 2015 (PHC-Sieger)  |
| Memory-Hard            | ❌ Nein           | ❌ Nein      | ✅ Ja            | ✅ Ja (besser)        |
| GPU-Resistenz          | ⚠️ Gering         | ⚠️ Mittel    | ✅ Gut           | ✅ Sehr gut           |
| Parallelität steuerbar | ❌ Nein           | ❌ Nein      | ⚠️ Eingeschränkt | ✅ Ja (p-Parameter)   |
| Side-Channel-Schutz    | ✅ (je nach Hash) | ⚠️ Mittel    | ⚠️ Mittel        | ✅ (Argon2id/i)       |
| Standardisierung       | ✔️ RFC 2898       | ✖️ kein RFC  | ✔️ RFC 7914      | ✔️ RFC 9106           |
| OWASP 2024 Rang        | 🔴 3. Wahl        | 🟡 2. Wahl   | 🟡 2. Wahl       |🟢 1. Wahl             |
| Quantum-Resistenz      | ⚠️ Teilweise      | ⚠️ Teilweise | ⚠️ Teilweise     | ⚠️ Teilweise          |

```
Wann noch bcrypt/PBKDF2 ?
────────────────────────────────────────────────────────────────────────
→ Legacy-Systeme, die keine Argon2-Bibliothek unterstützen
→ Eingebettete Systeme mit wenig RAM (bcrypt: nur 4 KiB)
→ Strikte FIPS-Compliance (PBKDF2 ist FIPS-zertifiziert)
────────────────────────────────────────────────────────────────────────
→ Neues System? Möglichst Argon2id wählen
```

</h6></details></h3>

---

<h3><details><summary>&nbsp;<b>⚖️ Stärken vs. Schwächen</b></summary><h6>

```
✅ Stärken                                 ⚠️ Schwächen
──────────────────────────────             ──────────────────────────────────────────
Memory-Hard: GPU-Angriffe teuer            Hoher RAM-Bedarf kann Server belasten
Alle Parameter frei einstellbar            Falsche Parameter → false Security
PHC-Sieger: peer-reviewed                  Noch nicht FIPS-zertifiziert (Stand 2024)
RFC 9106 standardisiert                    Weniger Legacy-Support als bcrypt/PBKDF2
Side-Channel-Schutz (Argon2id/i)           Implementierungsqualität variiert je Library
ASIC-Resistenz durch Speicher-Engpass      DoS-Risiko: hohe Parameter = langsamer Server
Drei Varianten für versch. Szenarien       Quantum-Resistenz: noch nicht vollständig klar
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>⛔ Falsche Implementierung</b></summary><h6>

```
❌ Fehler 1: Zu geringe Parameter
────────────────────────────────────────────────────────────────────────
→ argon2id(m=1024, t=1, p=1)  →  kaum besser als bcrypt
→ Immer OWASP-Mindestwerte einhalten oder übertreffen

❌ Fehler 2: Salt nicht zufällig
────────────────────────────────────────────────────────────────────────
→ Statischer oder vorhersehbarer Salt → Rainbow-Table-Angriff möglich
→ Salt muss kryptografisch zufällig sein (CSPRNG), mind. 128 Bit

❌ Fehler 3: Hash ohne Parameter speichern
────────────────────────────────────────────────────────────────────────
→ Beim Migrieren zu stärkeren Parametern kein Re-Hash möglich
→ Immer PHC String Format speichern: 
→ $argon2id$v=19$m=...,t=...,p=...$salt$hash

❌ Fehler 4: Falsche Variante wählen
────────────────────────────────────────────────────────────────────────
→ Argon2d für Web-Login → anfällig für Side-Channel-Angriffe
→ Argon2id für alles, was im Browser/Server läuft

❌ Fehler 5: Passwort vor dem Hashing kürzen
────────────────────────────────────────────────────────────────────────
→ Manche Implementierungen kürzen auf 72 Byte (bcrypt-Erbe)
→ Argon2 hat kein Limit, volles Passwort immer verwenden
```

</h6></details></h3>

---
