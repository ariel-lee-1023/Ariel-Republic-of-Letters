# Ariel Republic of Letters

**273 texts · 518 source notes · 17 author collections · 55 illustrations**

A bilingual library of selected writings with Chinese translations. Browse by author below or use the [machine-readable catalogue](catalogue.jsonl) to work with the texts. Each chapter or independent piece has its own Markdown file. Where several notes cover one chapter, the text runs in source order with the notes collected at the end. Individual excerpts remain selections.

一座以作者為中心的私人文庫。從作者名進入作品目錄，即可按篇選讀。每章或每篇作品各存為一份 Markdown 檔。原先分作數則筆記的章節，依原書次序合為一篇，註釋集中於篇末。原為節選者，仍保留節選範圍。

## [Genius](Genius/)

Lifetime achievement selections · 269 texts · 510 source notes

### [Philosophers](Genius/Philosophers/)

| Collection | Died | Texts |
| :--- | ---: | ---: |
| [Adam Smith](Genius/Philosophers/Adam%20Smith/) | 1790 | 11 |
| [Alexis de Tocqueville](Genius/Philosophers/Alexis%20de%20Tocqueville/) | 1859 | 6 |
| [Baruch Spinoza](Genius/Philosophers/Baruch%20Spinoza/) | 1677 | 7 |
| [Francis Bacon](Genius/Philosophers/Francis%20Bacon/) | 1626 | 1 |
| [Jean le Rond d’Alembert](Genius/Philosophers/Jean%20le%20Rond%20d%E2%80%99Alembert/) | 1783 | 4 |
| [Joseph A. Schumpeter](Genius/Philosophers/Joseph%20A.%20Schumpeter/) | 1950 | 7 |
| [Karl Marx](Genius/Philosophers/Karl%20Marx/) | 1883 | 23 |
| [Oswald Spengler](Genius/Philosophers/Oswald%20Spengler/) | 1936 | 5 |
| [Søren Kierkegaard](Genius/Philosophers/S%C3%B8ren%20Kierkegaard/) | 1855 | 1 |
| [Walter Benjamin](Genius/Philosophers/Walter%20Benjamin/) | 1940 | 1 |

### [Belletrists](Genius/Belletrists/)

| Collection | Died | Texts |
| :--- | ---: | ---: |
| [Friedrich Nietzsche](Genius/Belletrists/Friedrich%20Nietzsche/) | 1900 | 30 |
| [Johann Wolfgang von Goethe](Genius/Belletrists/Goethe/) | 1832 | 49 |
| [Jean-Jacques Rousseau](Genius/Belletrists/Jean-Jacques%20Rousseau/) | 1778 | 12 |
| [Michel de Montaigne](Genius/Belletrists/Michel%20de%20Montaigne/) | 1592 | 30 |
| [Plutarch](Genius/Belletrists/Plutarch/) | c. 120 | 60 |
| [Theodore Roosevelt](Genius/Belletrists/Theodore%20Roosevelt/) | 1919 | 22 |

## [Talent](Talent/)

Intellectuals · 4 texts · 8 source notes

### [Historical Interpreters](Talent/Historical%20Interpreters/)

| Collection | Died | Texts |
| :--- | ---: | ---: |
| [Carl L. Becker](Talent/Historical%20Interpreters/Carl%20L.%20Becker/) | 1945 | 4 |

## Reading the collection

This edition includes notes from author collections whose authors had been dead for at least 70 years on 25 December 2026. This is a selection criterion. The dates of translations and editions may differ from those of the original works. The corpus carries no blanket license for reuse.

The collection name locates a text. The byline records its attribution. The catalogue identifies Pseudo-Plutarch, contributions by Jean Baptiste de La Chapelle, joint work by Marx and Engels, and the provisional attribution of one chapter to Moses Hess.

## Working with the corpus

The UTF-8 [catalogue](catalogue.jsonl) has one JSON object per published text. Filter on `tier`, `category`, `collection` or `attribution`. The `section` array gives the reading group, `position` numbers texts within that group, and `title` names the published text. The `source_notes` array preserves the original editorial titles, attributions and Markdown checksums in reading order. Consult the headings and publication details in each text for the original title and edition.

The `path` and `images` fields are relative to the repository root. Image links inside each text are relative to its file. The `sha256` field identifies the exact bytes of the archived Markdown file.

Read the texts from a local checkout with Python 3.

```python
import json
from pathlib import Path

with Path("catalogue.jsonl").open(encoding="utf-8") as catalogue:
    for line in catalogue:
        note = json.loads(line)
        if note["collection"] == "Friedrich Nietzsche":
            text = Path(note["path"]).read_text(encoding="utf-8")
            print(note["title"], len(text))
```
