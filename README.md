# Ariel’s Republic of Letters

**475 reading notes · 17 author collections · 55 illustrations**

A bilingual library of selected writings with Chinese translations. Browse by author below or use the [machine-readable catalogue](catalogue.jsonl) to work with the texts. Each Markdown file preserves one reading note, which may contain part of a longer work.

一座以作者為中心的私人文庫。從作者名進入作品目錄，即可按篇選讀。每份 Markdown 對應一則筆記，長篇著作可分為多則。

## [Genius](Genius/)

Lifetime achievement selections · 467 notes

### [Philosophers](Genius/Philosophers/)

| Collection | Died | Notes |
| :--- | ---: | ---: |
| [Adam Smith](Genius/Philosophers/Adam%20Smith/) | 1790 | 30 |
| [Alexis de Tocqueville](Genius/Philosophers/Alexis%20de%20Tocqueville/) | 1859 | 9 |
| [Baruch Spinoza](Genius/Philosophers/Baruch%20Spinoza/) | 1677 | 16 |
| [Francis Bacon](Genius/Philosophers/Francis%20Bacon/) | 1626 | 5 |
| [Jean le Rond d’Alembert](Genius/Philosophers/Jean%20le%20Rond%20d%E2%80%99Alembert/) | 1783 | 9 |
| [Joseph A. Schumpeter](Genius/Philosophers/Joseph%20A.%20Schumpeter/) | 1950 | 11 |
| [Karl Marx](Genius/Philosophers/Karl%20Marx/) | 1883 | 34 |
| [Oswald Spengler](Genius/Philosophers/Oswald%20Spengler/) | 1936 | 12 |
| [Søren Kierkegaard](Genius/Philosophers/S%C3%B8ren%20Kierkegaard/) | 1855 | 3 |
| [Walter Benjamin](Genius/Philosophers/Walter%20Benjamin/) | 1940 | 2 |

### [Belletrists](Genius/Belletrists/)

| Collection | Died | Notes |
| :--- | ---: | ---: |
| [Friedrich Nietzsche](Genius/Belletrists/Friedrich%20Nietzsche/) | 1900 | 96 |
| [Johann Wolfgang von Goethe](Genius/Belletrists/Goethe/) | 1832 | 7 |
| [Jean-Jacques Rousseau](Genius/Belletrists/Jean-Jacques%20Rousseau/) | 1778 | 14 |
| [Michel de Montaigne](Genius/Belletrists/Michel%20de%20Montaigne/) | 1592 | 43 |
| [Plutarch](Genius/Belletrists/Plutarch/) | c. 120 | 139 |
| [Theodore Roosevelt](Genius/Belletrists/Theodore%20Roosevelt/) | 1919 | 37 |

## [Talent](Talent/)

Intellectuals · 8 notes

### [Historical Interpreters](Talent/Historical%20Interpreters/)

| Collection | Died | Notes |
| :--- | ---: | ---: |
| [Carl L. Becker](Talent/Historical%20Interpreters/Carl%20L.%20Becker/) | 1945 | 8 |

## Reading the collection

This edition includes notes from author collections whose authors had been dead for at least 70 years on 25 December 2026. This is a selection criterion. The dates of translations and editions may differ from those of the original works. The corpus carries no blanket license for reuse.

The collection name locates a text. The byline records its attribution. The catalogue identifies Pseudo-Plutarch, contributions by Jean Baptiste de La Chapelle, joint work by Marx and Engels, and the provisional attribution of one chapter to Moses Hess.

## Working with the corpus

The UTF-8 [catalogue](catalogue.jsonl) has one JSON object per note. Filter on `tier`, `category`, `collection` or `attribution`. The `section` array gives the reading group, `position` numbers notes within that group in archive order, and `title` retains the full editorial title. Consult the headings and publication details in each text for the original title and edition.

The `path` and `images` fields are relative to the repository root. Image links inside each note are relative to that note. The `sha256` field identifies the exact bytes of the archived Markdown file.

Read the notes from a local checkout with Python 3.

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
