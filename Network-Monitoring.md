Network Monitoring-

```bash
#!/bin/bash
myIP=$(bash myIP.bash)
function showHelp(){
	echo ""
	echo "HELP MENU"
	echo "---------------"
	echo "-n: nmap"
	echo " -n external: External NMAP scan"
	echo " -n internal: Internal NMAP scan"
	echo "-s: ss"
	echo " -s external: External ss scan"
	echo " -s internal: Internal ss scan"
	echo ""
	echo "Usage: bash networkchecker.bash -n/-s external/internal"
	echo "---------------"
	echo ""
}
function ExternalNmap(){
  rex=$(nmap "${myIP}" | awk -F"[/[:space:]]+" '/open/ {print $1,$4}' )
  echo "$rex"
}
function InternalNmap(){
  rin=$(nmap localhost | awk -F"[/[:space:]]+" '/open/ {print $1,$4}' )
  echo "$rin"
}
function ExternalListeningPorts(){
elpo=$(ss -ltpn | awk -F"[[:space:]:(),]+" '!/127\.0\.0\./ && !/\[::/ {print $5,$9}' | tr -d "\"")
echo "$elpo"
}
function InternalListeningPorts(){
ilpo=$(ss -ltpn | awk  -F"[[:space:]:(),]+" '/127.0.0./ {print $5,$9}' | tr -d "\"")
echo "$ilpo"
}
if [[ $# -ne 2 ]]; then
	showHelp
	exit 1
fi
while getopts ":n:s:" opt; do
	case $opt in
		n)
			if [[ "$2" == "external" ]]; then ExternalNmap
			elif [[ "$2" == "internal" ]]; then InternalNmap
			else
				showHelp
				exit 1
			fi
			;;
		s)
			if [[ "$2" == "external" ]]; then ExternalListeningPorts
			elif [[ "$2" == "internal" ]]; then InternalListeningPorts
			else
				showHelp
				exit 1
			fi
			;;
		*)
			showHelp
			exit 1
			;;
	esac
done

~~~bash