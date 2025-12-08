1.
# curl -s http://10.0.17.47/IOC.html | grep -oP '(?<=<td>)(etc/passwd|cmd=|/bin/bash|/bin/sh|1=1#|1=1--)(?=</td>)' > ioc.txt

2.
 #!/bin/bash
#
# {
#     echo "<html>"
#     echo "<body>"
#     echo "<h1>Access logs with IOC indicators:</h1>"
#     echo "<table border='1'>"
#     
#     while read line; do
#         echo "<tr>"
#         for field in $line; do
#             echo "<td>$field</td>"
#         done
#         echo "</tr>"
#     done < report.txt
#     
#     echo "</table>"
#     echo "</body>"
#     echo "</html>"
# } > /var/www/html/report.html

3.
 #!/bin/bash
#
# LOG_FILE=$1
# IOC_FILE=$2
#
# while read ioc; do
#     grep "$ioc" "$LOG_FILE" | awk '{print $1, $4, $5, $7}' | sed 's/\[//g' | sed 's/\]//g'
# done < "$IOC_FILE" > report.txt
