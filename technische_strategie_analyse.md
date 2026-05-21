# Technische Strategie-Analyse: Momentum-Velocity Gold EA

## Quelle
Reddit-Post von u/Prabuddha-Peramuna (r/algotrading, 19.03.2026)
Instrument: Gold (XAUUSD), 30-Minuten-Chart

---

## Strategie-Philosophie

Der Ansatz verwirft klassische Support/Resistance-Zonen und ersetzt diese durch reine **Momentum-Messung**. Solange Momentum vorhanden ist, werden Entries gesucht – unabhängig davon, ob der Preis bereits "hoch" oder "tief" erscheint. Menschliche Konzepte wie "überkauft/überverkauft" werden bewusst ignoriert.

---

## Kernparameter (technische Spezifikation)

### 1. Zeitrahmen
- **Einziger Chart**: 30-Minuten (M30)
- Kein Multi-Timeframe-Analyse – alles wird auf M30 ausgeführt

### 2. Momentum-Velocity-Filter

**Aufgabe**: Misst Geschwindigkeit und Richtung der Preisbewegung.
**Logik**: Solange Momentum nicht "verfällt" (decay), werden weitere Entries zugelassen.

**Mögliche Implementierungen (wahrscheinlichste zuerst):**

| Indikator | Verwendung |
|-----------|-----------|
| **ADX** (Average Directional Index) | Trendstärke-Messung; z.B. ADX > 20–25 = Trend aktiv |
| **Rate of Change (ROC)** | Direkter Velocity-Wert; misst prozentuale Preisänderung |
| **Momentum-Indikator** | Differenz zwischen aktuellem und vergangenem Close |
| **MACD** | Histogram-Stärke als Momentum-Proxy |

**Empfehlung für MT5-Implementierung:**
```
// ADX-basierte Momentum-Erkennung
ADX Periode: 14
Schwellwert: ADX > 20 → Trend aktiv, Entries erlaubt
DI+ und DI- → Richtungsbestimmung (Long/Short)
```

### 3. Volatilitäts-Filter (Sideways-Erkennung)

**Aufgabe**: Verhindert Trades in seitwärts laufenden Märkten ("dead sideways phases").
**Bedingung**: System wartet, bis der Markt "wirklich anfängt zu bewegen", bevor ein Signal gesucht wird.

**Mögliche Implementierungen:**

| Indikator | Logik |
|-----------|-------|
| **ATR** (Average True Range) | ATR > X % des Preises → Markt bewegt sich ausreichend |
| **Bollinger Band Width** | Breite der Bänder als Volatilitäts-Proxy |
| **ADX** | Doppelfunktion: ADX < 20 = Seitwärts → kein Trade |

**Empfehlung für MT5-Implementierung:**
```
// ATR-basierter Volatilitäts-Filter
ATR Periode: 14
Mindest-ATR: z.B. ATR > 5 Pips (für XAUUSD anpassen, typisch > 3–5 USD)
Bei ATR < Schwellwert: Kein Entry
```

**Hinweis aus Community**: u/AlpsSad9849 bestätigte einen ähnlichen Ansatz mit `ATR + ADX` kombiniert:
- ATR = Volatilitätsfilter
- ADX = Momentumfilter

### 4. Entry-Logik

**Short-Entries** (Beispiel aus dem Post – Goldfall):
1. Volatilitäts-Filter ist "grün" (ATR > Schwellwert)
2. Momentum-Filter zeigt aktives Momentum in Short-Richtung (ADX > Schwellwert, DI- > DI+)
3. Entry: **Market Order** oder **Limit bei nächster Kerze**

**Stacking-Verhalten**: Der Algo öffnet **mehrere Positionen** im Verlauf eines Trends, solange Momentum nicht verfällt. Keine Begrenzung auf einen einzelnen Trade pro Bewegung.

### 5. Stop Loss

- **Short-Trades**: Stop Loss = **Letztes lokales Hoch** (recent local high)
- **Long-Trades**: Stop Loss = Letztes lokales Tief (recent local low)

**Berechnung des lokalen Hochs/Tiefs:**
```
// Lookback-Methode für lokale Extrema (aus Community-Hinweis):
Lookback-Periode: X Kerzen links
Lokales Hoch = höchster High der letzten X Kerzen
// Wird nach jeder neuen Kerze neu berechnet
```

**Empfehlung**: 10–20 Kerzen Lookback auf M30.

### 6. Take Profit / Risk-Reward

- **Festes RR-Verhältnis: 1:3**
- Take Profit = Entry + (Stop Loss Distanz × 3) in Trendrichtung
- Kein Trailing Stop, keine Partial Exits – festes Ziel

**Berechnung:**
```
SL_Distanz = |Entry_Preis - Stop_Loss_Preis|
TP_Preis = Entry_Preis + (SL_Distanz * 3)  // für Long
TP_Preis = Entry_Preis - (SL_Distanz * 3)  // für Short
```

### 7. Exit bei Momentum-Verfall

Aus Kommentar des Autors:
> "The volatility filter helps me stay flat once the move loses its velocity."

**Implizit**: Wenn der Volatilitäts-Filter "rot" wird (ATR unter Schwellwert) oder ADX fällt, werden **keine weiteren Entries** eröffnet. Bestehende Positionen laufen bis TP oder SL.

---

## Technischer Stack (MT5 EA-Struktur)

### Eingabe-Parameter (Inputs)
```mq5
input int    ADX_Period      = 14;      // ADX Periode
input double ADX_Threshold   = 20.0;   // Min. ADX-Wert für Trend
input int    ATR_Period      = 14;      // ATR Periode
input double ATR_Threshold   = 3.0;    // Min. ATR in USD (XAUUSD)
input int    SL_Lookback     = 15;     // Kerzen für lokales Hoch/Tief
input double RR_Ratio        = 3.0;    // Risk-Reward-Verhältnis
input double Risk_Percent    = 1.0;    // Risiko pro Trade in % des Kontos
input bool   Allow_Stacking  = true;   // Mehrere Positionen erlaubt
input int    Max_Positions   = 3;      // Max. gleichzeitige Positionen
```

### Logik-Fluss (OnTick / OnBar)

```
1. Neue M30-Kerze geschlossen?
   └─ NEIN → skip
   └─ JA → weiter

2. Volatilitäts-Check:
   └─ ATR(14) > ATR_Threshold?
      └─ NEIN → kein Trade, filter aktiv
      └─ JA → weiter

3. Momentum-Check:
   └─ ADX(14) > ADX_Threshold?
      └─ NEIN → kein Trade, Seitwärtsmarkt
      └─ JA → weiter

4. Richtungsbestimmung:
   └─ DI+ > DI- → Long-Signal
   └─ DI- > DI+ → Short-Signal

5. Positions-Check (wenn Allow_Stacking=false oder Max erreicht):
   └─ Offene Positionen >= Max_Positions → kein neuer Entry

6. Lokales Extrem berechnen:
   └─ Short: SL = Höchstes High der letzten SL_Lookback Kerzen
   └─ Long:  SL = Niedrigstes Low der letzten SL_Lookback Kerzen

7. Lot-Größe berechnen:
   └─ Basierend auf Risk_Percent und SL-Distanz

8. TP berechnen:
   └─ TP = Entry ± (SL_Distanz * RR_Ratio)

9. Order platzieren:
   └─ Market Order mit SL und TP
```

### Positionsgrößen-Berechnung
```mq5
double SL_Distanz = MathAbs(EntryPreis - SL_Preis);
double Risiko_USD = AccountBalance() * (Risk_Percent / 100.0);
double LotSize = Risiko_USD / (SL_Distanz * TickValue / TickSize);
// Normalisieren auf Broker-Mindestschritte
LotSize = NormalizeDouble(LotSize, 2);
```

---

## Offene Fragen / Annahmen

| Parameter | Status | Annahme |
|-----------|--------|---------|
| Genaue Momentum-Velocity-Definition | Unbekannt | ADX + DI |
| Genaue Volatilitäts-Filter-Definition | Unbekannt | ATR |
| Stacking-Logik (wie viele Positionen?) | Unbekannt | Max 3, konfigurierbar |
| Entry-Timing (bei Kerzenschluss oder Tick?) | Unbekannt | Kerzenschluss M30 |
| Position-Sizing-Methode | Unbekannt | % Konto-Risiko |
| Heikin-Ashi-Variation | Optional | Nur falls S/R-Glättung gewünscht |

---

## Community-Hinweise (relevante Kommentare)

1. **u/AlpsSad9849**: Bestätigt ähnlichen Ansatz mit `ATR + ADX`:
   - Erster Short-Entry der Woche bei ca. 4950 (Gold)
   - Volatility = ATR, Momentum = ADX

2. **u/Equivalent-Ticket-67**: Warnung vor Snapback-Risiko beim Stacking –
   Shorts in einem Downturn sind effektiv, bis zur Gegenbewegung.

3. **u/melbkiwi**: Wichtigste Schwierigkeit: "Was passiert, wenn Momentum nachlässt aber Volatilität noch hoch ist?" → Exits sind schwieriger als Entries.

4. **Autor (u/Prabuddha-Peramuna)**: 1:3 RR-Struktur dient als primärer Exit-Mechanismus, auch wenn Momentum zu verfallen beginnt.

---

## Entwicklungsreihenfolge (empfohlen)

1. **Phase 1**: Basis-EA mit festem ADX + ATR Filter + 1:3 RR (ein Trade at a time)
2. **Phase 2**: Stacking-Logik hinzufügen (max. N simultane Positionen)
3. **Phase 3**: Backtesting auf XAUUSD M30 (mind. 2–3 Jahre Daten)
4. **Phase 4**: Parameter-Optimierung (ADX-Schwellwert, ATR-Schwellwert, Lookback)
5. **Phase 5**: Forward-Test auf Demo-Konto (min. 3 Monate)

---

*Erstellt: 2026-03-22 | Basis: Reddit-Post r/algotrading + Kommentar-Analyse*
