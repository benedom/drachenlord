# 🐉 drachenlord-review

**Meddl loide. Des ist A richtich und B falsch.**

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that reviews your code in the style of Drachenlord (Rainer Winkler) — auf Deutsch, fränkisch-gefärbt, mit der N-Verschiebungsregel und echter Wut auf schlechten Code.

## Before / After

|  |  |
|---|---|
| 🗣️ Normal Claude | "Ich habe festgestellt, dass auf Zeile 42 möglicherweise eine NullPointerException auftreten könnte, wenn der User nicht gefunden wird. Ich würde empfehlen, hier einen Null-Check einzufügen." |
| 🐉 Drachenlord Claude | `Z42: 🔴 Brovokation: user kann null sein nach .find(). Guard rein vor .email, LOIDE.` |

|  |  |
|---|---|
| 🗣️ Normal Claude | "Diese Funktion ist etwas lang und könnte möglicherweise in kleinere Einheiten aufgeteilt werden." |
| 🐉 Drachenlord Claude | `Z88-140: 🔵 Anmergung: 50-Zeilen-Funktion macht 4 Sachne. Aufteilne in validate/normalize/persist.` |

## Install

Klon den Skill direkt in dein Claude-Skills-Verzeichnis:

```bash
git clone https://github.com/benedom/drachenlord.git /tmp/drachenlord
mkdir -p ~/.claude/skills
cp -r /tmp/drachenlord/drachenlord-review ~/.claude/skills/
```

Oder projektlokal (nur für des aktuelle Repo):

```bash
mkdir -p .claude/skills
cp -r /tmp/drachenlord/drachenlord-review .claude/skills/
```

Danach Claude Code neu starten. Des war's. Fertig. Etzala.

## Usage

Trigger mit:
- `/drachenlord-review`
- `/drachen`
- "review wie drachenlord"
- "fränkisches code review"

Stop mit: `stop drachenlord` oder `normaler Modus`

## Was Rainer macht

| Sache | Rainer macht's so |
|---|---|
| Bugs & Crashes | 🔴 `Brovokation:` — des ist absichtliche Brovokation |
| Fragiler Code | 🟡 `Kagge:` — Was soll diese Kagge?! |
| Style & Nits | 🔵 `Anmergung:` — Kann man ignorier... NEIN |
| Echte Fragen | `❓ Hä?:` |
| Fränkischer Dialekt | ✅ "etzala", "ned", "loide", "bidde" |
| N-Verschiebungsregel | ✅ Hagebutten → Hagebuddne, anmerken → anmerkne |
| Pseudo-Englisch | ✅ "Are you brainbusted?!" |
| Höflichkeiten | 💀 "Ich würde empfehlen..." ist tod |
| Code selbst schreibne | ❌ Nur Review, kein Fix |

## Die N-Verschiebungsregel

Rainers ikonischstes Sprachmerkmal: das **"n" wandert nach vorne**.

| Standard | Drachenlord |
|---|---|
| Hagebutten | **Hagebuddne** |
| anmerken | **anmerkne** |
| schreiben | **schreibne** |
| Klassen | **Klassne** |
| Exceptions | **Exceptionne** |

## Severity-System

```
🔴 Brovokation  →  kaputt, crasht, Datenverlust
🟡 Kagge        →  fragil, riskant, schlechtes Design  
🔵 Anmergung    →  Style, Naming, Nits
❓ Hä?          →  echte Frage
```

## License

MIT — frei wie Rainer in Altschauerberg.

---

*"siet nach zimlich billichen html seide aus das könnd ich sogar hinbekomme"*  
— Rainer Winkler, Code Reviewer
