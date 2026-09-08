The brunt of the time spent waiting was on the bruteforce dirbust in line 17 of this md and annoying questions explained below:

Some walls in the exercise that had nothing to do with the technical nature of a SQL injection 

Very frustrating when it asks:
'What is the 2021 OWASP Top 10 classification for this vulnerability?'

And it's unclear what specifically it's referring to on the OWASP website. It was a massive waste of time. 

Same with this question:
'If user input is not handled carefully, it could be interpreted as a comment. Use a comment to login as admin without knowing the password. What is the first word on the webpage returned?'

> Congratulations

Wording for question was confusing. It was just asking for what message it displayed (without exclamation mark). Refer to screenshot in loot or screenshots directory.

For the sake of re-inacting an actual attempt at trying to enumerate the webpage, I also bruteforced the webpage directory using the seclist wordlist. See full dump of terminal history below: 

─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ sudo nmap -sV -sC 10.129.197.195
Starting Nmap 7.95 ( https://nmap.org ) at 2026-09-08 08:26 EDT
Nmap scan report for 10.129.197.195
Host is up (0.28s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Login

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 15.83 seconds
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ^C
bash: $'\003': command not found
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ git clone https://github.com/danielmiessler/SecLists.git
Cloning into 'SecLists'...
remote: Enumerating objects: 63526, done.
remote: Counting objects: 100% (55/55), done.
remote: Compressing objects: 100% (37/37), done.
remote: Total 63526 (delta 43), reused 18 (delta 18), pack-reused 63471 (from 4)
Receiving objects: 100% (63526/63526), 3.42 GiB | 22.46 MiB/s, done.
Resolving deltas: 100% (45588/45588), done.
Updating files: 100% (6272/6272), done.
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ `ls
> ^C
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ls
cacert.der  Documents  flag.txt  my_data   SecLists   Videos
Desktop     Downloads  Music     Pictures  Templates

─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ sudo nmap -sV -sC 10.129.197.195
Starting Nmap 7.95 ( https://nmap.org ) at 2026-09-08 08:26 EDT
Nmap scan report for 10.129.197.195
Host is up (0.28s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Login

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 15.83 seconds
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ^C
bash: $'\003': command not found
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ git clone https://github.com/danielmiessler/SecLists.git
Cloning into 'SecLists'...
remote: Enumerating objects: 63526, done.
remote: Counting objects: 100% (55/55), done.
remote: Compressing objects: 100% (37/37), done.
remote: Total 63526 (delta 43), reused 18 (delta 18), pack-reused 63471 (from 4)
Receiving objects: 100% (63526/63526), 3.42 GiB | 22.46 MiB/s, done.
Resolving deltas: 100% (45588/45588), done.
Updating files: 100% (6272/6272), done.
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ `ls
> ^C
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ls
cacert.der  Documents  flag.txt  my_data   SecLists   Videos
Desktop     Downloads  Music     Pictures  Templates

─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ sudo nmap -sV -sC 10.129.197.195
Starting Nmap 7.95 ( https://nmap.org ) at 2026-09-08 08:26 EDT
Nmap scan report for 10.129.197.195
Host is up (0.28s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Login

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 15.83 seconds
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ^C
bash: $'\003': command not found
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ git clone https://github.com/danielmiessler/SecLists.git
Cloning into 'SecLists'...
remote: Enumerating objects: 63526, done.
remote: Counting objects: 100% (55/55), done.
remote: Compressing objects: 100% (37/37), done.
remote: Total 63526 (delta 43), reused 18 (delta 18), pack-reused 63471 (from 4)
Receiving objects: 100% (63526/63526), 3.42 GiB | 22.46 MiB/s, done.
Resolving deltas: 100% (45588/45588), done.
Updating files: 100% (6272/6272), done.
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ `ls
> ^C
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ls
cacert.der  Documents  flag.txt  my_data   SecLists   Videos
Desktop     Downloads  Music     Pictures  Templates
─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ sudo nmap -sV -sC 10.129.197.195
Starting Nmap 7.95 ( https://nmap.org ) at 2026-09-08 08:26 EDT
Nmap scan report for 10.129.197.195
Host is up (0.28s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Login

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 15.83 seconds
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ^C
bash: $'\003': command not found
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ git clone https://github.com/danielmiessler/SecLists.git
Cloning into 'SecLists'...
remote: Enumerating objects: 63526, done.
remote: Counting objects: 100% (55/55), done.
remote: Compressing objects: 100% (37/37), done.
remote: Total 63526 (delta 43), reused 18 (delta 18), pack-reused 63471 (from 4)
Receiving objects: 100% (63526/63526), 3.42 GiB | 22.46 MiB/s, done.
Resolving deltas: 100% (45588/45588), done.
Updating files: 100% (6272/6272), done.
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ `ls
> ^C
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~]
└──╼ [★]$ ls
cacert.der  Documents  flag.txt  my_data   SecLists   Videos
Desktop     Downloads  Music     Pictures  Templates
graphql.txt
hashicorp-consul-api.txt
hashicorp-vault.txt
JavaScript-Miners.txt
JavaServlets-Common.fuzz.txt
LEGACY-SERVICES
LinuxFileList.txt
Logins.fuzz.txt
mcp-server.txt
Microsoft-Frontpage.txt
netware.txt
ntlm-directories.txt
oauth-oidc-scopes.txt
Oracle9i.fuzz.txt
OracleAppServer.fuzz.txt
Passwords.fuzz.txt
Programming-Language-Specific
Proxy-Auto-Configuration-Files.txt
Public-Source-Repo-Issues.json
quickhits.txt
raft-large-directories-lowercase.txt
raft-large-directories.txt
raft-large-extensions-lowercase.txt
raft-large-extensions.txt
raft-large-files-lowercase.txt
raft-large-files.txt
raft-large-words-lowercase.txt
raft-large-words.txt
raft-medium-directories-lowercase.txt
raft-medium-directories.txt
raft-medium-extensions-lowercase.txt
raft-medium-extensions.txt
raft-medium-files-lowercase.txt
raft-medium-files.txt
raft-medium-words-lowercase.txt
raft-medium-words.txt
raft-small-directories-lowercase.txt
raft-small-directories.txt
raft-small-extensions-lowercase.txt
raft-small-extensions.txt
raft-small-files-lowercase.txt
raft-small-files.txt
raft-small-words-lowercase.txt
raft-small-words.txt
README.md
reverse-proxy-inconsistencies.txt
Roundcube-123.txt
rssfeed-files.txt
sap-analytics-cloud.txt
SAP-NetWeaver.txt
Service-Specific
SOAP-functions.txt
tftp.fuzz.txt
trickest-robots-disallowed-wordlists
UnixDotfiles.fuzz.txt
uri-from-top-55-most-popular-apps.txt
url-params_from-top-55-most-popular-apps.txt
URLs
versioning_metafiles.txt
vulnerability-scan_j2ee-websites_WEB-INF.txt
web-all-content-types.txt
web-extensions-big.txt
web-extensions.txt
web-mutations.txt
Web-Servers
wso2-enterprise-integrator.txt
[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~/SecLists/Discovery/Web-Content]
└──╼ [★]$ ls | grep 'directory-list-2.3-small.txt
> ^C
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~/SecLists/Discovery/Web-Content]
└──╼ [★]$ ls | grep 'directory-list-2.3-small.txt'
DirBuster-2007_directory-list-2.3-small.txt
┌─[eu-starting-point-1-dhcp]─[10.10.14.144]─[senoshibe@htb-jyhsih7c7c]─[~/SecLists/Discovery/Web-Content]
└──╼ [★]$ gobuster dir --url http://10.129.197.195/ --wordlist ./DirBuster-2007_directory-list-2.3-small.txt 
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.129.197.195/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                ./DirBuster-2007_directory-list-2.3-small.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/images               (Status: 301) [Size: 317] [--> http://10.129.197.195/images/]
/css                  (Status: 301) [Size: 314] [--> http://10.129.197.195/css/]
/js                   (Status: 301) [Size: 313] [--> http://10.129.197.195/js/]
/vendor               (Status: 301) [Size: 317] [--> http://10.129.197.195/vendor/]
/fonts                (Status: 301) [Size: 316] [--> http://10.129.197.195/fonts/]
Progress: 7306 / 87665 (8.33%)[ERROR] Get "http://10.129.197.195/SubmitFiles": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
Progress: 15183 / 87665 (17.32%)[ERROR] Get "http://10.129.197.195/greenpeace": context deadline exceeded (Client.Timeout exceeded while awaiting headers)

Gave up at 75% because bruteforce dirbust was taking too long...

Exercise was complete either way. 

Refer to screenshots directory or loot directory to see screenshot of successful SQL injection