### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### DATE: 01-12-2026
### NAME: Sujitha S
### REGISTER NO: 212225040436
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```

import requests
from bs4 import BeautifulSoup

url = "https://www.amazon.in/s?k=laptop"

headers = {
    "User-Agent": "Mozilla/5.0"
}

response = requests.get(url, headers=headers)

soup = BeautifulSoup(response.content, "html.parser")

products = soup.find_all("div", {"data-component-type": "s-search-result"})

print("AMAZON PRODUCT DETAILS")
print("----------------------")

for product in products[:10]:

    name = product.find("h2")

    price = product.find("span", class_="a-price-whole")

    rating = product.find("span", class_="a-icon-alt")

    if name:
        print("\nProduct Name:", name.get_text(strip=True))

    if price:
        print("Price: Rs.", price.get_text(strip=True))

    if rating:
        print("Rating:", rating.get_text(strip=True))
```

### Output:

<img width="815" height="580" alt="image" src="https://github.com/user-attachments/assets/f03d73ae-7f39-4d86-8406-54451c2f069f" />

<img width="745" height="495" alt="image" src="https://github.com/user-attachments/assets/dc024f76-b9cf-4322-930f-6b0bc98ad60f" />

### Result:

Thus, the web scraping experiment was successfully performed on the Amazon e-commerce platform using Python's BeautifulSoup library. Product details such as product names, prices, and ratings were extracted from the webpage and displayed successfully.
