#q1
#Get-Process
#Get-NetIPAddress -AddressFamily IPv4 | Where-Object ($_.InterfaceAlias -ilike "Ethernet0").IpAddress
#Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -ilike "Ethernet"} | Select-Object IPAddress

#q2
#(Get-NetIPAddress -AddressFamily IPv4 | Where-Object
#Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -ilike "Ethernet"} | Select-Object PrefixLength

#q3
#Get-WmiObject -List | Where-Object {$_.Name -ilike "win32_NetworkAdapter" }

#q4
#Get-WmiObject -List | Where-Object {$_.Name -ilike "win32_NetworkAdapter" } | Sort-Object

#q5
#Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled=$true" | Select-Object DHCPServer

#q6
#Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled=$true" | Select-Object DHCPServer | Format-Table -HideTableHeaders

#q7
#(Get-DnsClientServerAddress -AddressFamily Ipv4 | Where-Object {$_.InterfaceAlias -ilike "Ethernet" }).ServerAddresses[0]

#q8
#cd $PSScriptRoot

#$files = Get-ChildItem -File
#for ($j=0; $j -le $files.Count; $j++){
    #if ($files[$j].Extension -ilike "*ps1"){
      # Write-Host $files[$j].Name
    #   }
#}

#q9
#$folderpath="$PSScriptRoot\outfolder"
#if(Test-Path $folderpath){
   #Write-Host "Folder Already Exists"
#}
#else {
    #New-Item -ItemType Directory -Path $folderpath
#}

#q10
cd $PSScriptRoot
$files=Get-ChildItem -File

$folderpath = "$PSScriptRoot/outfolder/"
$filepath = Join-Path $folderpath "out.csv"

#list all the files that has the extention ".ps1" and
#save the results to out.csv file
$files | Where-Object { $_.Extention -eq ".ps1" }
Export-Csv -Path $filepath