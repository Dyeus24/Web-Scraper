import sys
import time
import logging
from urllib.parse import urlparse
import urllib.robotparser

import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
from bs4 import BeautifulSoup


def is_allowed_by_robots(url: str, user_agent: str = "*") -> bool:
    parsed = urlparse(url)
    robots_url = f"{parsed.scheme}://{parsed.netloc}/robots.txt"
    rp = urllib.robotparser.RobotFileParser()
    try:
        rp.set_url(robots_url)
        rp.read()
        return rp.can_fetch(user_agent, url)
    except Exception:
        # Dacă nu putem citi robots.txt, se poate alege să blocăm
        # sau să permitem; aici returnăm False pentru precauție.
        return False


def scrape(url: str, *, timeout: int = 10, delay: float = 1.0) -> None:
    user_agent = "CalculatorInvestitiiBot/1.0 (+https://github.com/yourname)"
    headers = {"User-Agent": user_agent}

    if not is_allowed_by_robots(url, user_agent=user_agent):
        print("Accesul este restricționat de robots.txt; renunț.", file=sys.stderr)
        return

    session = requests.Session()
    retries = Retry(
        total=3,
        backoff_factor=1,
        status_forcelist=[429, 500, 502, 503, 504],
        allowed_methods=["GET", "HEAD"]
    )
    session.mount("http://", HTTPAdapter(max_retries=retries))
    session.mount("https://", HTTPAdapter(max_retries=retries))

    try:
        resp = session.get(url, headers=headers, timeout=timeout)
        resp.raise_for_status()
    except requests.RequestException as e:
        logging.error("Eroare la solicitare: %s", e)
        return

    soup = BeautifulSoup(resp.text, "html.parser")
    print("HTML length:", len(soup.text))

    # Respectăm un delay între cereri
    time.sleep(delay)


if __name__ == "__main__":
    scrape("https://example.com")# Web-Scraper
