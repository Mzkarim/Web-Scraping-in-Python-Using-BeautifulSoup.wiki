Welcome to the Web-Scraping-in-Python-Using-BeautifulSoup wiki!
## Introduction
The need and importance of extracting data from the web is becoming increasingly loud and clear. This is one of the problems / products, whose efficacy depends more on web scrapping and information extraction (data collection) than the techniques used to summarize the data.

### Ways to extract information from web
There are several ways to extract information from the web. Use of APIs being probably the best way to extract data from a website. Almost all large websites like Twitter, Facebook, Google, Twitter, StackOverflow provide APIs to access their data in a more structured manner. If we get what we need through an API, it is almost always preferred approach over web scrapping. 

Sadly, not all websites provide an API. Some do it because they do not want the readers to extract huge information in structured way, while others don’t provide APIs due to lack of technical knowledge. What we can do in these cases? Well, we need to scrape the website to fetch the information.
There might be a few other ways like RSS feeds, but they are limited in their use. 

### What is Web Scraping?
Web scraping is a computer software technique of extracting information from websites. This technique mostly focuses on the transformation of unstructured data (HTML format) on the web into structured data (database or spreadsheet).

Web scrapping can be performed in various ways, including use of Google Docs to almost every programming language. In this project ,Python is chosen  because of its ease and rich eocsystem. It has a library known as ‘BeautifulSoup’ which assists this task. 

### Libraries required for web scraping
Python is open source programming language. Therefore many libraries to perform one function. Hence, it is necessary to find the best to use library. Here BeautifulSoup (python library) is used, since it is easy and intuitive to work on. Precisely, two Python modules for scraping data are used :
* **Urllib2:** It is a Python module which can be used for fetching URLs. It defines functions and classes to help with URL actions (basic and digest authentication, redirections, cookies, etc). 
* **BeautifulSoup:** It is an incredible tool for pulling out information from a webpage. It can be used to extract tables, lists, paragraph and  also put filters to extract information from web pages. In this project, latest version of  BeautifulSoup 4 is used. 

BeautifulSoup does not fetch the web page for us. That’s why,  urllib2  library used in combination with the BeautifulSoup library.

Python has several other options for HTML scraping in addition to BeatifulSoup. Here are some others:
* mechanize
* scrapemark
* scrapy

### Scrapping a web Page using BeautifulSoup
Here, data is scraped from a Wikipedia page. The final goal is to extract list of state, union territory capitals in India. And some basic detail like establishment, former capital and others form this wikipedia page.  

The whole process of how to doing this documented within ipython note book code.

Let’s take a look  this project step wise step.
1. Import necessary libraries
2. Use function “prettify” to look at nested structure of HTML page
3. Work with HTML tags
4. Extract the information to Data frame
5. Finally, we have data in data frame

Similarly, various other types of web scraping using “BeautifulSoup“ can be performed. This will reduce manual efforts to collect data from web pages. Other attributes like .parent, .contents, .descendants and .next_sibling, .prev_sibling and various attributes to navigate using tag name  can also look at . These will help to scrap the web pages effectively.

Use of regular expressions might be another option for web scraping as it can do the same thing.  BeautifulSoup has some advantages over Regular expressions to do same thing :
	
* Code written in BeautifulSoup is usually more robust than the one written using regular expressions. Codes written with regular expressions need to be altered with any changes in pages. Even BeautifulSoup needs that in some cases, it is just that BeautifulSoup is relatively better.
* Regular expressions are much faster than BeautifulSoup, usually by a factor of 100 in giving the same outcome.

So, it boils down to speed vs. robustness of the code and there is no universal winner here. If the information looking for can be extracted with simple regex statements, one should go ahead and use them. For almost any complex work, it is usually recommend BeautifulSoup more than regex.

### Conclusion
In this project, web scraping methods using “BeautifulSoup” and “urllib2” in Python are described. The basics of HTML also covered and perform the web scraping step by step while solving a challenge.
