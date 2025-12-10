Reading Tables-

~~~bash
import requests
from bs4 import BeautifulSoup

url = "http://10.0.17.47/Assignment.html"

response = requests.get(url)
soup = BeautifulSoup(response.text, 'html.parser')

tables = soup.find_all('table')

temp_table = tables[0]
temp_rows = temp_table.find_all('tr')[1:]

temp_data = {}
for row in temp_rows:
    cols = row.find_all('td')
    temp = cols[0].text.strip()
    date_time = cols[1].text.strip()
    temp_data[date_time] = temp

pressure_table = tables[1]
pressure_rows = pressure_table.find_all('tr')[1:]

pressure_data = {}
for row in pressure_rows:
    cols = row.find_all('td')
    pressure = cols[0].text.strip()
    date_time = cols[1].text.strip()
    pressure_data[date_time] = pressure

all_timestamps = sorted(set(temp_data.keys()) | set(pressure_data.keys()))

for timestamp in all_timestamps:
    temp = temp_data[timestamp]
    pressure = pressure_data[timestamp]
    print(temp, pressure, timestamp)
~~~bash