# Ariel Republic of Letters

**395 texts · 785 source notes · 26 author collections · 56 illustrations**

A bilingual library of selected writings with Chinese translations. Browse by author below or use the [machine-readable catalogue](catalogue.jsonl) to work with the texts. Each chapter or independent piece has its own Markdown file. Where several notes cover one chapter, the text runs in source order with the notes collected at the end. Individual excerpts remain selections.

一座以作者為中心的私人文庫。從作者名進入作品目錄，即可按篇選讀。每章或每篇作品各存為一份 Markdown 檔。原先分作數則筆記的章節，依原書次序合為一篇，註釋集中於篇末。原為節選者，仍保留節選範圍。

## [Genius](Genius/)

Lifetime achievement selections · 390 texts · 775 source notes

### [Philosophers](Genius/Philosophers/)

| Collection | Born | Died | Texts |
| :--- | ---: | ---: | ---: |
| [Francis Bacon](Genius/Philosophers/Francis%20Bacon/) | 1561-01-22 | 1626-04-09 | 1 |
| [Baruch Spinoza](Genius/Philosophers/Baruch%20Spinoza/) | 1632-11-24 | 1677-02-21 | 7 |
| [Jean le Rond d’Alembert](Genius/Philosophers/Jean%20le%20Rond%20d%E2%80%99Alembert/) | 1717-11-16 | 1783-10-29 | 4 |
| [Adam Smith](Genius/Philosophers/Adam%20Smith/) | 1723[^smith] | 1790-07-17 | 11 |
| [Edmund Burke](Genius/Philosophers/Edmund%20Burke/) | 1730-01-12[^burke] | 1797-07-09 | 20 |
| [Alexis de Tocqueville](Genius/Philosophers/Alexis%20de%20Tocqueville/) | 1805-07-29 | 1859-04-16 | 26 |
| [Søren Kierkegaard](Genius/Philosophers/S%C3%B8ren%20Kierkegaard/) | 1813-05-05 | 1855-11-11 | 7 |
| [Karl Marx](Genius/Philosophers/Karl%20Marx/) | 1818-05-05 | 1883-03-14 | 23 |
| [Jacob Burckhardt](Genius/Philosophers/Jacob%20Burckhardt/) | 1818-05-25 | 1897-08-08 | 12 |
| [Woodrow Wilson](Genius/Philosophers/Woodrow%20Wilson/) | 1856-12-28 | 1924-02-03 | 12 |
| [Oswald Spengler](Genius/Philosophers/Oswald%20Spengler/) | 1880-05-29 | 1936-05-08 | 5 |
| [Joseph A. Schumpeter](Genius/Philosophers/Joseph%20A.%20Schumpeter/) | 1883-02-08 | 1950-01-08 | 7 |
| [Walter Benjamin](Genius/Philosophers/Walter%20Benjamin/) | 1892-07-15 | 1940-09-26 | 3 |

### [Belletrists](Genius/Belletrists/)

| Collection | Born | Died | Texts |
| :--- | ---: | ---: | ---: |
| [Plutarch](Genius/Belletrists/Plutarch/) | c. 45 CE | c. 120 CE | 60 |
| [Michel de Montaigne](Genius/Belletrists/Michel%20de%20Montaigne/) | 1533-02-28 | 1592-09-13 | 30 |
| [Joseph Addison](Genius/Belletrists/Joseph%20Addison/) | 1672-05-01 | 1719-06-17 | 2 |
| [Jean-Jacques Rousseau](Genius/Belletrists/Jean-Jacques%20Rousseau/) | 1712-06-28 | 1778-07-02 | 12 |
| [Johann Wolfgang von Goethe](Genius/Belletrists/Goethe/) | 1749-08-28 | 1832-03-22 | 51 |
| [Charles Lamb](Genius/Belletrists/Charles%20Lamb/) | 1775-02-10 | 1834-12-27 | 2 |
| [Thomas Babington Macaulay](Genius/Belletrists/Thomas%20Babington%20Macaulay/) | 1800-10-25 | 1859-12-28 | 16 |
| [Friedrich Nietzsche](Genius/Belletrists/Friedrich%20Nietzsche/) | 1844-10-15 | 1900-08-25 | 30 |
| [Theodore Roosevelt](Genius/Belletrists/Theodore%20Roosevelt/) | 1858-10-27 | 1919-01-06 | 25 |
| [Irving Babbitt](Genius/Belletrists/Irving%20Babbitt/) | 1865-08-02 | 1933-07-15 | 12 |
| [Ze’ev Jabotinsky](Genius/Belletrists/Ze%E2%80%99ev%20Jabotinsky/) | 1880-10-17[^jabotinsky] | 1940-08-04 | 12 |

## [Talent](Talent/)

Intellectuals · 5 texts · 10 source notes

### [Historical Interpreters](Talent/Historical%20Interpreters/)

| Collection | Born | Died | Texts |
| :--- | ---: | ---: | ---: |
| [Carl L. Becker](Talent/Historical%20Interpreters/Carl%20L.%20Becker/) | 1873-09-07 | 1945-04-10 | 4 |

### [Imaginative Narrators](Talent/Imaginative%20Narrators/)

| Collection | Born | Died | Texts |
| :--- | ---: | ---: | ---: |
| [George Orwell](Talent/Imaginative%20Narrators/George%20Orwell/) | 1903-06-25 | 1950-01-21 | 1 |

## Reading the collection

Each category lists authors by birth date. Each author’s reading list follows the order of first publication, with chapters in the order of the source edition.

各類作者依出生日期先後排列。每位作者的作品依首次發表時間排序，同一本書的章節則依原書目次排列。

The dates of translations and editions may differ from those of the original works. The corpus carries no blanket license for reuse.

The collection name locates a text. The byline records its attribution. Johann Peter Eckermann’s account of his conversation with Goethe appears in the Goethe collection under Eckermann’s name. The catalogue identifies Pseudo-Plutarch, contributions by Jean Baptiste de La Chapelle, joint work by Marx and Engels, and the provisional attribution of one chapter to Moses Hess.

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

[^smith]: Adam Smith’s exact birth date is unknown. His [recorded baptism](https://www.gla.ac.uk/explore/adamsmith300/explorelearn/life/biography/) on 5 June 1723 (Old Style) corresponds to [16 June 1723](https://archives.collections.ed.ac.uk/agents/people/1298) in the Gregorian calendar.

[^burke]: The [Dictionary of Irish Biography](https://www.dib.ie/index.php/biography/burke-edmund-a1155) and the [Cambridge chronology](https://assets.cambridge.org/97811070/05594/frontmatter/9781107005594_frontmatter.pdf#page=23) give 12 January 1730 (1 January, Old Style). The [Oxford Dictionary of National Biography](https://academic.oup.com/oxford-dictionary-of-national-biography/reference/63486/reference-article-abstract/579708503) also records the traditional birth year of 1729.

[^jabotinsky]: The [Jabotinsky Institute](https://en.jabotinsky.org/zeev-jabotinsky/biography/) gives 17 October 1880. The [Knesset](https://main.knesset.gov.il/About/Lexicon/pages/jabotinsky.aspx) gives 18 October.
