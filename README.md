# WAX Authors Atlas

**Open the atlas: https://atlas-science.github.io/WAX_atlas/**

A map of the people of **WAX, the Workshop on Approximate Computing Across the Stack**: a workshop on approximate computing: a computer that may be a little wrong and saves much energy for it.

- Every circle is a person who took part in WAX.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at WAX.
Type a name or a word of a title in the search box.

## Where it was held

WAX has its own organizers. It met with PLDI in 2015 and 2019 and with ASPLOS in 2016.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2015, 2019 |
| ASPLOS | The ACM International Conference on Architectural Support for Programming Languages and Operating Systems | 2016 |

## Where the data come from

- The programme comes from the pages of the workshop (https://sampa.cs.washington.edu/wax2015/program.html, https://approximate.computer/wax2016/program/, https://pldi19.sigplan.org/home/WAX-2019). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the meetings held with ASPLOS in other years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
