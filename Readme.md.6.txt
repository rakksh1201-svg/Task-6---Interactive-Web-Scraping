# Task 6 - Interactive Web Scraping

## Cognifyz Technologies Python Programming Internship

### Project Overview

This project demonstrates an interactive web scraping application developed using Python. The program extracts book information from a website, organizes the data into a structured format, and stores it in a CSV file for future use.

### Objective

To fetch data from a website and present it in a user-friendly format using Python web scraping libraries.

### Features

- Connects to a website using the Requests library.
- Parses HTML content using BeautifulSoup.
- Extracts book titles, prices, and ratings.
- Stores the extracted information in a Pandas DataFrame.
- Displays the scraped data in a tabular format.
- Saves the extracted data into a CSV file.
- Implements exception handling for network and runtime errors.

### Technologies Used

- Python 3
- Google Colab
- Requests
- BeautifulSoup4
- Pandas

### Project Structure

```
Task_6_Interactive_Web_Scraping/
│── Task_6_Interactive_Web_Scraping.ipynb
│── Books_Data.csv
│── README.md
│── screenshots/
```

### Installation

Install the required libraries:

```python
!pip install requests beautifulsoup4 pandas
```

### How to Run

1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Import the necessary modules.
4. Run the web scraping program.
5. View the extracted book information.
6. Download the generated `Books_Data.csv` file.

### Sample Output

```
============================================================
INTERACTIVE WEB SCRAPING PROJECT
============================================================

Top 10 Books

Book Name                     Price      Rating
------------------------------------------------
A Light in the Attic          £51.77        3
Tipping the Velvet            £53.74        1
Soumission                    £50.10        1
Sharp Objects                 £47.82        4
Sapiens                       £54.23        5

Data successfully saved into Books_Data.csv
```

### Learning Outcomes

- Web scraping using Python
- HTML parsing with BeautifulSoup
- Sending HTTP requests using Requests
- Data handling with Pandas
- CSV file generation
- Exception handling
- Working with Google Colab
- GitHub project management

### Outcome

The application successfully extracts book details from the website, displays the information in a structured format, and exports the data into a CSV file for further analysis.