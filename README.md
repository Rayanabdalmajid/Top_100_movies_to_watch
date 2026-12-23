# Top 100 Movies to Watch

A Python script that scrapes a list of the top 100 movies of all time from [Empire](https://www.empireonline.com) and saves it to a text file.

## How it works

Running `main.py` fetches the movie list from Empire's website and creates a file named `movies.txt` containing the top 100 movies.

## Built with

- Python
- `requests` to download the web page
- `beautifulsoup4` to extract the movie titles from it

## How to run

1. Download or clone this repository.
2. Install the required libraries with pip: `requests` and `beautifulsoup4`.
3. Run `main.py`. A `movies.txt` file will appear in the project folder.

## Credits

The movie list comes from [Empire](https://www.empireonline.com).
