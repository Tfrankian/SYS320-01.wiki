ioc.txt - 
sql

union

select

drop

script

alert

../

passwd

admin

shell

cmd

exec

eval
____
apachelogmenu-1.bash -
```bash
#! /bin/bash

logFile="/var/log/apache2/access.log.1"

function displayAllLogs(){
	cat "$logFile"
}

function displayOnlyIPs(){
        cat "$logFile" | cut -d ' ' -f 1 | sort -n | uniq -c
}

function displayOnlyPages(){
	cat "$logFile" | cut -d '"' -f 2 | cut -d ' ' -f 2 | sort | uniq -c
}

function histogram(){
	local visitsPerDay=$(cat "$logFile" | cut -d " " -f 4,1 | tr -d '['  | sort \
                              | uniq)

        :> newtemp.txt
	echo "$visitsPerDay" | while read -r line;
	do
		local withoutHours=$(echo "$line" | cut -d " " -f 2 \
                                     | cut -d ":" -f 1)
		local IP=$(echo "$line" | cut -d  " " -f 1)
          
		local newLine="$IP $withoutHours"
		echo "$IP $withoutHours" >> newtemp.txt
	done 
	cat "newtemp.txt" | sort -n | uniq -c
}

function frequentVisitors(){
	local visitsPerDay=$(cat "$logFile" | cut -d " " -f 4,1 | tr -d '['  | sort \
                              | uniq)
	
        :> newtemp.txt
	echo "$visitsPerDay" | while read -r line;
	do
		local withoutHours=$(echo "$line" | cut -d " " -f 2 \
                                     | cut -d ":" -f 1)
		local IP=$(echo "$line" | cut -d  " " -f 1)
          
		echo "$IP $withoutHours" >> newtemp.txt
	done 
	
	cat "newtemp.txt" | sort -n | uniq -c | while read -r count ip date;
	do
		if [[ "$count" -gt 10 ]]; then
			echo "$count $ip $date"
		fi
	done
}

function suspiciousVisitors(){
	if [[ ! -f "ioc.txt" ]]; then
		echo "Error: ioc.txt file not found. Please create it with indicators of compromise."
		return
	fi
	
	cat "ioc.txt" | while read -r indicator;
	do
		if [[ -n "$indicator" ]]; then
			grep "$indicator" "$logFile" >> temp_suspicious.txt 2>/dev/null
		fi
	done
	
	if [[ -f "temp_suspicious.txt" ]]; then
		cat "temp_suspicious.txt" | cut -d ' ' -f 1 | sort -n | uniq -c
		rm temp_suspicious.txt
	else
		echo "No suspicious visitors found."
	fi
}

while :
do
	echo "Please select an option:"
	echo "[1] Display all Logs"
	echo "[2] Display only IPS"
	echo "[3] Display only Pages"
	echo "[4] Histogram"
	echo "[5] Frequent Visitors"
	echo "[6] Suspicious Visitors"
	echo "[7] Quit"

	read userInput
	echo ""

	if [[ "$userInput" == "7" ]]; then
		echo "Goodbye"		
		break

	elif [[ "$userInput" == "1" ]]; then
		echo "Displaying all logs:"
		displayAllLogs

	elif [[ "$userInput" == "2" ]]; then
		echo "Displaying only IPS:"
		displayOnlyIPs

	elif [[ "$userInput" == "3" ]]; then
		echo "Displaying only Pages:"
		displayOnlyPages

	elif [[ "$userInput" == "4" ]]; then
		echo "Histogram:"
		histogram

	elif [[ "$userInput" == "5" ]]; then
		echo "Frequent Visitors:"
		frequentVisitors

	elif [[ "$userInput" == "6" ]]; then
		echo "Suspicious Visitors:"
		suspiciousVisitors

	else
		echo "Invalid option. Please select a number from 1-7."
	fi
	
	echo ""
done

```bash