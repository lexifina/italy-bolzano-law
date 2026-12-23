# Provincia autonoma di Bolzano: law in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Provincia autonoma di Bolzano, Italy, which global-law lists at `italy/bolzano/acts/` (code `IT-BZ`).

The text is in Italian, exactly as the source prints it.

## What this repository holds

- 1,590 text files in 78 folders (19.1 MB); `corpus.json` records 1,590 acts.
- Kinds of act (front matter `kind`): DECRETO DEL PRESIDENTE DELLA PROVINCIA 901, LEGGE PROVINCIALE 520, DECRETO DEL PRESIDENTE DELLA GIUNTA PROVINCIALE 80, DECRETO DEL PRESIDENTE DELLA GIUNTA REGIONALE 52, LEGGE REGIONALE 35, DECRETO DEL PRESIDENTE DELLA REGIONE 2.
- Dates of the acts (front matter `date`): 1987-09-07 to 2025-12-22.
- Version held: as enacted, as republished in Gazzetta Ufficiale 3a Serie Speciale - Regioni; not consolidated; non-authentic electronic copy.

## Source

- Publisher: Istituto Poligrafico e Zecca dello Stato S.p.A., Gazzetta Ufficiale della Repubblica Italiana, 3a Serie Speciale - Regioni.
- Address read: https://www.gazzettaufficiale.it/ricercaArchivioCompleto/regioni/
- Hosts the files link to (`official_url`): www.gazzettaufficiale.it (1,590).
- Checks made before reading and the legal basis: [SOURCES.md](SOURCES.md).

## Dates

- Each act is one commit, in date order, dated (noon, local time) by the date its own heading gives; the `In-force` and `Enacted` trailers hold that day.
- Every act's heading gives its day.
- The text is each act as enacted, as the source republishes it.
- Rebuilt on 2026-12-23 from the single commit "as collected 2026-12-14"; the earlier history is kept at `refs/backup/main-pre-rebuild-20261223`.

## Files

- Top level: `LICENSE`, `acts/`, `corpus.json`.
- Example of a text file: `acts/decreto-del-presidente-della-giunta-provinciale/1987/25.md`.
- Each text file starts with front matter (between `---` lines) that gives at least the title, the date and the official address of the act; the text follows as the source prints it.
- `corpus.json` describes the collection (publisher, language, number of acts, version held).

## How it is checked

- 1,590 of 1,590 text files start with front matter; 1,590 carry all of `title`, `date`, `kind`, `official_url`, `level`, `jurisdiction`, `unit`, `language`, `status`.
- The number of text files (1,590) equals the number of acts in `corpus.json`.
- The checks are mechanical: counts and the presence of keys. The wording of each act was not compared with the source a second time.

## What "author" means

The author and committer of the commits are the identity of this collection, not a legislator and not the publisher. Who made each act is stated in the act itself.

## Licence and reuse

- Visibility decided for this repository: **public**.
- Basis: statute: l. 633/1941 art. 5.
- Reason: texts of official acts of the State and public administrations are not protected.
- The statement in full, with the words of the statute or of the publisher: [LICENSE](LICENSE).

## Limits

This is not an official publication. The binding text is the one published by Istituto Poligrafico e Zecca dello Stato S.p.A., Gazzetta Ufficiale della Repubblica Italiana, 3a Serie Speciale - Regioni. Only the acts in this folder are included; notes on coverage are in `corpus.json`.
