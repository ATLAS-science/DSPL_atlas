# DSPL Authors Atlas

**Open the atlas: https://atlas-science.github.io/DSPL_atlas/**

A map of the people of **the International Workshop on Dynamic Software Product Lines (DSPL)**: a workshop on families of programs that change their own set of features while they run.

- Every circle is a person who wrote a paper or gave a talk at DSPL.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's DSPL papers and co-authors.
Type a name or a word of a title in the search box.

## Where it met

It met with the software product line conference SPLC from 2007 to 2014 and in 2017, and with SASO in Augsburg in 2016. It has its own organizers and programme committee.

| Host | Conference | Years |
|---|---|---|
| SPLC | International Systems and Software Product Line Conference | 2007-2014, 2017 |
| SASO | IEEE International Conference on Self-Adaptive and Self-Organizing Systems | 2016 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the DSPL galaxy
lies partly inside the galaxy of SASO, as much as its share of the editions held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own, from the publishers' records in Crossref,
  and from the programme pages of the workshop.
- **Talks** (keynotes, tutorials, panels) come from the programme pages.
  They are shown with a label and counted apart from the papers.
- **Not complete yet**: the papers of 2007-2010, and most keynotes, sessions and session chairs.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
