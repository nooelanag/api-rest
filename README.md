# REST Web Services

An interactive Python notebook that explores how to consume REST web services using the `requests` library, with practical exercises on the GitHub, openFDA, and Harvard Art Museums APIs.

---

## Description

This project is part of the **Telematic Application Design** course within the Master's in Telecommunication Engineering programme at Universidad Carlos III de Madrid (UC3M). Its goal is to familiarize students with making REST web service calls from Python, using Google Colaboratory as the runtime environment.

The notebook guides the user progressively: it starts with the fundamentals of the `requests` library (GET requests, status codes, JSON parsing), continues with a complete example that includes pagination over real-world data, and concludes with two self-contained exercises that require consulting an external API's documentation, handling key-based authentication, and applying cultural filtering to the data.

### Problem it solves

It provides a practical, self-contained environment for learning how to interact with REST APIs, covering the most common patterns (query parameters, pagination, filtering, error handling) and working with real data from public services.

---

## Features

- **Guided introduction to `requests`**: GET requests, HTTP response inspection (`status_code`, `ok`, `json()`, `headers`), and query parameter handling.
- **Complete openFDA example**: consuming the FDA food recall enforcement service, with automatic pagination via the `skip` parameter to retrieve all records for an entire year.
- **Exercise 1 — British culture persons**: accessing the Harvard Art Museums API `/person` endpoint, filtering by cultural criteria (`culture=British`) with `page`/`size`-based pagination.
- **Exercise 2 — Spanish culture artworks**: accessing the `/object` endpoint, extracting titles, centuries, and artist names. Correct handling of the `people` field (a list of dictionaries) for works with zero, one, or multiple artists.
- **Robustness**: use of `dict.get()`, `response.ok` checks on every call, and informative error messages for authentication or network failures.

---

## Technologies used

| Component | Technology |
|---|---|
| Language | Python 3 |
| HTTP library | [requests](https://requests.readthedocs.io/) |
| Runtime environment | [Google Colaboratory](https://colab.research.google.com/) / Jupyter Notebook |
| APIs consumed | [GitHub REST API v3](https://docs.github.com/en/rest), [openFDA API](https://open.fda.gov/apis/), [Harvard Art Museums API](https://github.com/harvardartmuseums/api-docs) |
| Data format | JSON |

---

## Installation

### Prerequisites

- A Google account (for Google Colab) **or** a local environment with Python 3.7+ and Jupyter Notebook.
- A Harvard Art Museums API key, which can be requested for free at:
  [https://harvardartmuseums.org/collections/api](https://harvardartmuseums.org/collections/api). The key will be sent to the email address provided.

### Option A — Google Colaboratory (recommended)

1. Download the `Servicios_web_REST.ipynb` file.
2. Go to [Google Colab](https://colab.research.google.com/).
3. Navigate to **File → Upload notebook** and select the `.ipynb` file.
4. The `requests` library is already pre-installed in Colab; no additional installation is needed.

### Option B — Local environment

```bash
# Clone or download the project
git clone <repository-url>
cd <repository-name>

# (Optional) Create a virtual environment
python3 -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows

# Install dependencies
pip install requests jupyter

# Launch Jupyter
jupyter notebook Servicios_web_REST.ipynb
```

---

## Usage

Once the notebook is open, run it cell by cell from top to bottom. Each section contains explanatory text followed by code cells.

### API key setup

Before running the Harvard Museum exercises (cells towards the end), locate the `API_KEY` variable and replace the value with your personal key:

```python
API_KEY = 'your_key_here'
```

### Sample output — Exercise 2 (Spanish artworks)

```
First 20 works belonging to Spanish culture:

 - El Greco Painting                      Artist(s): El Greco                            |  Century: 16th century
 - Collaborative Tapestry                  Artist(s): Goya, Juan de la Cruz Cano          |  Century: 18th century
 - Anonymous Sculpture                     Artist(s): (no known artist)                    |  Century: 12th century

Out of 1842 works from Spanish culture:
  - 1203 have at least one identified artist
  - 639 have no known artist
  - 47 have more than one artist
```

---

## Project structure

```
.
├── Servicios_web_REST.ipynb   # Main notebook with all content
└── README.md                  # This file
```

### Internal notebook organization

| Cells | Section | Content |
|---|---|---|
| 0 – 13 | Introduction to `requests` | Fundamentals: GET request to the GitHub API, response inspection, JSON access. |
| 14 – 19 | openFDA example | Food recall service: simple request, data processing, and full pagination with `skip`/`limit`. |
| 20 – 22 | Exercise 1 — Harvard (persons) | Retrieving names and birthplaces of all persons of British culture (`/person`, `culture=British`). |
| 23 – 25 | Exercise 2 — Harvard (artworks) | Retrieving titles, artists, and centuries of all artworks of Spanish culture (`/object`, `culture:Spanish`). |

---

## Configuration

| Variable | Location | Description |
|---|---|---|
| `API_KEY` | Cells 21 and 24 | Harvard Art Museums API access key. Must be replaced with a valid key before running. |
| `CULTURE` | Cells 21 and 24 | Culture used as a filter (`British` in exercise 1, `Spanish` in exercise 2). Can be changed to explore other cultures. |
| `size` | Cells 21 and 24 | Number of records per page (maximum 100). |

## Authors

[Noel Andolz Aguado](https://github.com/nooelanag) and [Daniel Lozano Uceda](https://github.com/dalouc)
