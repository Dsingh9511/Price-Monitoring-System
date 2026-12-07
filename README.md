# Price Monitoring System beta
Using the following website: https://books.toscrape.com/index.html, extract multiple fields of information from every book in every category including the book image and generate the info into one CSV per category.

## Data to be extracted which covers 1,000 books in 50 categories.
- product_page_url
- universal_product_code
- book_title
- price_including_tax
- price_excluding_tax
- quantity_available
- product_description
- category
- review_rating
- image_url

## Requirements: 
Python 3.13, and Git.

## Setup: 
1. Clone the repo using the git clone command: git clone https://github.com/Dsingh9511/Price-Monitoring-System.git
2. Move into the folder using: cd Price-Monitoring-System
3. Create the virtual environment using: python -m venv env
4. Activate it using: env\Scripts\activate
5. Install the packages from requirements.txt (BeautifulSoup4, requests, etc.) 
using: pip install -r requirements.txt

## How to Run: 
Input the command to start the script: python scrape_book.py
You should see it print a line such as "Scraping travel_2..." for each of the 50 categories, which takes several minutes.

## Output: 
The script creates a data folder with two folders inside it.

- data/csv holds one CSV file per category (50 files), for example data/csv/travel_2.csv
- data/images holds one folder per category, with one cover image per book (1,000 images), for example data/images/travel_2/a22124811bfa8350.jpg

Each image is named after the book's UPC (universal product code). The UPC is unique for every book and is also a column in the CSV, so you can match any row to its image. Using the UPC instead of the book title also avoids characters Windows does not allow in file names (such as : or ?).

The data folder is not stored in this repository. Run the script to generate it.