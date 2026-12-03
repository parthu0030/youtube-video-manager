# YouTube Video Manager (Python CLI)

A command-line app to keep a personal list of YouTube videos with their durations, saved to a local JSON file.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-learning%20project-lightgrey?style=flat)

## Overview

A small Python practice project covering file I/O, JSON serialisation and a menu loop built with
`match`/`case`. It uses only the standard library.

## Features

- List, add, update and delete videos (name and duration)
- Data is saved to `youtube.txt` (JSON) after every change and loaded on start
- Starts with an empty list if the data file does not exist yet

## Run locally

Requires Python 3.10 or newer (the menu uses structural pattern matching).

```bash
git clone https://github.com/parthu0030/youtube-video-manager.git
cd youtube-video-manager
python3 youtube_manager.py
```

```text
 Youtube Manager | choose an option
1. List all youtube videos
2. Add a youtube video
3. Update a youtube video details
4. Delete a youtube video
5. Exit the app
Enter your choice: 2
Enter video name: Intro to Python
Enter video time: 12:30
```

Saved data (`youtube.txt`):

```json
[{"name": "Intro to Python", "time": "12:30"}]
```

## Known limitations

- Entering a non-number when asked for a video number raises a `ValueError`.
- The data file is written to the current working directory.

## Roadmap

- Validate numeric input and durations
- Store data in SQLite instead of a text file

## What I learned

- Reading and writing JSON files safely (`FileNotFoundError` handling)
- Structuring a CLI into small functions
- Python 3.10 `match`/`case` statements

---

Built by **Parth Panchal** · [GitHub](https://github.com/parthu0030) · [LinkedIn](https://www.linkedin.com/in/panchal-parth-5414b6320)
