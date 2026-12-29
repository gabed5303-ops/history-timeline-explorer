# History Timeline Explorer

A Flask web app that lists major Cold War and nearby historical events and filters them with a search box.

## About

This is a learning project. The app keeps nine events in `app.py` and serves one page. A search matches the query against each event's title, category, summary, or year, then shows the matches in year order.

## Features

- Search by keyword, year, category, or words from a summary.
- Empty search shows every event, sorted by year.
- A short message when nothing matches.
- One-page layout with basic CSS.

Events in the app:

- 1945 End of World War II
- 1947 Truman Doctrine
- 1948 Berlin Blockade and Airlift
- 1955 Vietnam War Begins
- 1961 Berlin Wall Built
- 1969 Apollo 11 Moon Landing
- 1979 Soviet-Afghan War
- 1989 Fall of the Berlin Wall
- 1991 Dissolution of the Soviet Union

## How to run

```bash
pip install -r requirements.txt
python3 app.py
```

Then open http://127.0.0.1:5000. To search, use the form or open http://127.0.0.1:5000/?search=berlin.

## Screenshot

Search for `berlin`:

![History Timeline Explorer search results for berlin](docs/screenshot.png)

## Built with

- Python 3
- Flask

---

[gabed5303-ops](https://github.com/gabed5303-ops)
