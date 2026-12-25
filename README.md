# Taiwan Stock & Calendar Data Ingestion Scripts

Python web-scraping and Microsoft SQL Server (`pymssql`) ingestion scripts using Requests, BeautifulSoup, Selenium (Edge), and APScheduler to collect Taiwan stock lists, daily price records, and trading calendars.

> **中文摘要**：使用 Python（Requests、BeautifulSoup、Selenium、APScheduler）抓取臺灣股票清單、每日股價與交易行事曆，並寫入 Microsoft SQL Server（`pymssql`）的資料擷取腳本集。

## Scripts

| File | Purpose |
|---|---|
| `StockList_Crawler_Practice.py` | Scrapes listed stock codes and names into SQL Server |
| `StockData_Crawler_Practice.py` | Scheduled daily stock data ingestion via APScheduler |
| `StockData_easyPractice.py` | Lightweight JSON API stock fetch example |
| `Calendar_Crawler_Practice.py` | Builds and stores trading calendar dates |
| `bs4_crawler_ex.py`, `selenium_crawler_ex.py` | HTML parsing and browser automation utilities |

## Setup

Install Python dependencies (`requests`, `beautifulsoup4`, `selenium`, `pymssql`, `apscheduler`, `fake-useragent`) and configure local SQL Server connection parameters via environment variables before running.
