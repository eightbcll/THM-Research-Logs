
![[Pasted image 20261129231147.png]]

src: https://tryhackme.com/room/contentdiscoveryx
# Connection

I used openvpn to connect to this room
	╰─❯ sudo openvpn ap-south-1-eightbcll-regular.ovpn 

Pinged lab machine to see if i was connected

```
╰─❯ ping 10.48.130.21
PING 10.48.130.21 (10.48.130.21) 56(84) bytes of data.
64 bytes from 10.48.130.21: icmp_seq=1 ttl=62 time=255 ms
64 bytes from 10.48.130.21: icmp_seq=2 ttl=62 time=257 ms
64 bytes from 10.48.130.21: icmp_seq=3 ttl=62 time=258 ms
64 bytes from 10.48.130.21: icmp_seq=4 ttl=62 time=253 ms
^C
--- 10.48.130.21 ping statistics ---
5 packets transmitted, 4 received, 20% packet loss, time 4006ms
rtt min/avg/max/mdev = 252.527/255.541/257.764/2.056 ms
```

## Learning Objectives

By the end of this room, you'll be able to:

- Manually discover hidden content using robots.txt, sitemap. xml, favicons, headers, and framework analysis
- Use OSINT tools, including Google dorking, Wappalyzer, the Wayback Machine, GitHub, and bucket enumeration.
- Use Gobuster to brute-force directories, subdomains, and virtual hosts
- Apply a structured content discovery methodology in a penetration test

## Prerequisites

You should have an understanding of the following rooms before starting:

- [HTTP in Detail](https://tryhackme.com/room/httpindetail)
- [How Websites Work](https://tryhackme.com/room/howwebsiteswork)

# Content Discovery
---

- Content refers to anything hosted on a web server such as pages , files , directories , admin portals , configuration files and back up files.
- Content discovery is the process of finding content that wasnt meant to be accessible.
	- Content could be exposes backup files or admin panels and finding i is the core part of web app pentest



# Manual Discovery - Common Files


Files that web servers expose by convention expose more than intended
Checking these manually is the first step in content discovery

#### Robots.txt

The robots.txt file tells search engine crawlers which pages they may index.
Site owners often list sensitive directories to prevent them from appearing in search results.
	Making it a ready madelist of interesting locations for a penetration tester.



```
View the robots.txt file on the Acme IT Support website by opening Firefox on the AttackBox and navigating to `http://10.48.130.21/robots.txt`
```

```
User-agent: *
Allow: /
Disallow: /staff-portal
```


This robots.txt file tells web crawlers (like search engines) how to interact with the site. It allows all bots to access most of the site (`Allow: /`) but asks them not to visit `/staff-portal`. Keep in mind, this is only a guideline for bots, not a security control, so restricted paths may still be accessible if visited directly.

#### Sitemap.xml


Unlike robots.txt ,  sitemap.xml tells search engines which pages the owner wants listed. 

```
\These files sometimes include staging pages, old content, or URLs that are hard to reach via the normal site. Check it at `http://10.48.130.21/sitemap.xml`.
```


```
<urlset>
<url>
<loc>http://10.48.130.21/</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>1.00</priority>
</url>
<url>
<loc>http://10.48.130.21/news</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
<url>
<loc>http://10.48.130.21/news/article?id=1</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
<url>
<loc>http://10.48.130.21/news/article?id=2</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
<url>
<loc>http://10.48.130.21/news/article?id=3</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
<url>
<loc>http://10.48.130.21/contact</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
<url>
<loc>http://10.48.130.21/customers/login</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
<url>
<loc>http://10.48.130.21/s3cr3t-area</loc>
<lastmod>2021-07-19T13:07:32+00:00</lastmod>
<priority>0.80</priority>
</url>
</urlset>
```


This sitemap lists specific endpoints available on the target application, including standard pages like `/news`, `/contact`, and multiple article IDs (`/news/article?id=1,2,3`). 

More importantly, it reveals sensitive or interesting paths such as `/customers/login` and `/s3cr3t-area`, which may not be easily discoverable through normal browsing.

The presence of parameters like `id=` also hints at potential input points worth testing. This makes the sitemap a valuable source during reconnaissance for mapping the attack surface.

# Manual Discovery - Headers and Frameworks stack 
---

#### Https headers

When a web server responds to a request it includes https headers that reveal useful technical details.

Headers like `Server` and `X-Powered-By` often expose the web server software and the language or framework the application runs on.

```
Run the following command against the Acme IT Support web server. The `-v` flag enables verbose output, which includes the response headers:

╰─❯ curl http://10.48.130.21 -v
*   Trying 10.48.130.21:80...
* Established connection to 10.48.130.21 (10.48.130.21 port 80) from 192.168.174.1 port 58954 
* using HTTP/1.x
> GET / HTTP/1.1
> Host: 10.48.130.21
> User-Agent: curl/8.21.0
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 200 OK
< Server: nginx/1.18.0 (Ubuntu)
< Date: Sun, 29 Nov 2026 21:40:09 GMT
< Content-Type: text/html; charset=UTF-8
< Transfer-Encoding: chunked
< Connection: keep-alive
==🟡< X-FLAG: THM{HEADER_FLAG}==
==🟡< X-FLAG: THM{HEADER_FLAG}==

==🔵< X-Powered-By: THM-Framework==
< 
<!--
This page is temporary while we work on the new homepage @ /new-home-beta
-->
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Acme IT Support - Home</title>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="https://pro.fontawesome.com/releases/v5.12.0/css/all.css" integrity="sha384-ekOryaXPbeCpWQNxMwSWVvQ0+1VrStoPJq54shlYhR8HzQgig1v5fas6YgOqLoKz" crossorigin="anonymous">
        <link rel="stylesheet" href="/assets/bootstrap.min.css">
    <link rel="stylesheet" href="/assets/style.css">
</head>
<body>
    <nav class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar">
                    <span class="sr-only">Toggle navigation</span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="#">Acme IT Support</a>
            </div>
            <div id="navbar" class="collapse navbar-collapse">
                <ul class="nav navbar-nav">
                    <li class="active"><a href="/">Home</a></li>
                    <li><a href="/news">News</a></li>
                    <li><a href="/contact">Contact</a></li>
                    <li><a href="/customers">Customers</a></li>
                </ul>
            </div><!--/.nav-collapse -->
        </div>
    </nav><div class="container" style="padding-top:60px">
    <h1 class="text-center">Acme IT Support</h1>
    <div class="row">
        <div class="col-md-8 col-md-offset-2 text-center">
            <img src="/assets/staff.png">
            <p class="welcome-msg">Our dedicated staff are ready <a href="/secret-page">to</a> assist you with your IT problems.</p>
        </div>
    </div>
</div>
<script src="/assets/jquery.min.js"></script>
<script src="/assets/bootstrap.min.js"></script>
<script src="/assets/site.js"></script>
</body>
</html>
<!--
Page Generated in 0.03905 Seconds using the THM Framework v1.2 ( https://static-labs.tryhackme.cloud/sites/thm-web-framework )
* Connection #0 to host 10.48.130.21:80 left intact
-->%                                        
```


#### Framework stack

Once youve identified the framework (from header , inspecting page src for comments) , visit the frameworks own website to learn more.
	Documentation pages often descibe default directory structures , admin panel paths and default credentials

```
https://static-labs.tryhackme.cloud/sites/thm-web-framework/
```

![[Pasted image 20261130003350.png]]



View the Acme IT Support page source at `http://10.49.163.149`, there's a comment at the bottom of every page with a link to the framework's website. Follow that link and check the documentation to find the administration portal path. Access that path on the Acme IT Support site and log in with the default  `admin` / `admin` credentials to retrieve the flag.

```
<!--
This page is temporary while we work on the new homepage @ /new-home-beta
-->
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Acme IT Support - Home</title>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="https://pro.fontawesome.com/releases/v5.12.0/css/all.css" integrity="sha384-ekOryaXPbeCpWQNxMwSWVvQ0+1VrStoPJq54shlYhR8HzQgig1v5fas6YgOqLoKz" crossorigin="anonymous">
        <link rel="stylesheet" href="/assets/bootstrap.min.css">
    <link rel="stylesheet" href="/assets/style.css">
</head>
<body>
    <nav class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar">
                    <span class="sr-only">Toggle navigation</span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="#">Acme IT Support</a>
            </div>
            <div id="navbar" class="collapse navbar-collapse">
                <ul class="nav navbar-nav">
                    <li class="active"><a href="/">Home</a></li>
                    <li><a href="/news">News</a></li>
                    <li><a href="/contact">Contact</a></li>
                    <li><a href="/customers">Customers</a></li>
                </ul>
            </div><!--/.nav-collapse -->
        </div>
    </nav><div class="container" style="padding-top:60px">
    <h1 class="text-center">Acme IT Support</h1>
    <div class="row">
        <div class="col-md-8 col-md-offset-2 text-center">
            <img src="/assets/staff.png">
            <p class="welcome-msg">Our dedicated staff are ready <a href="/secret-page">to</a> assist you with your IT problems.</p>
        </div>
    </div>
</div>
<script src="/assets/jquery.min.js"></script>
<script src="/assets/bootstrap.min.js"></script>
<script src="/assets/site.js"></script>
</body>
</html>
<!--
Page Generated in 0.04210 Seconds using the THM Framework v1.2 ( ==🟡https://static-labs.tryhackme.cloud/sites/thm-web-framework )==
-->
```

```
https://static-labs.tryhackme.cloud/sites/thm-web-framework/documentation
```

```

Documentation

The documentation for the framework is pre-installed on your websites administration portal.

Once you've installed the framework navigate to the /thm-framework-login path on your website.

You can login with the username admin and password admin ( make sure you change this password 

```


```
http://10.49.163.149/thm-framework-login
```

```
THM{CHANGE_DEFAULT_CREDENTIALS}
```

# OSINT -Search Engines and Web Technologies
---

There are external resources available that help in discovering information about your target website.
Resources are referred to as Open - Source Intelligence.

#### Google Hacking / Dorking

Googles advanced search operations let you filter results in ways that can surface sensitive information indexed from your target.
	- By combining operators we canfind exposed admin panels , leaked documents and login pages that site owner never wanted public.


| Filter   | Example             | Description                                      |
| -------- | ------------------- | ------------------------------------------------ |
|          |                     |                                                  |
| site     | site:tryhackme.com  | returns results only from the specified domain   |
| inurl    | inurl:admin         | return results with specified word in url        |
| filetype | filetype:pdf        | returns results of a specific file type          |
| intitle  | intitle:admin       | return results with specified word in page title |
| intext   | intext:password     | Returns results containing specified word        |
| cache    | cache:tryhackme.com | Shows Googles cahched version of the page        |


#### Wappalyzer

[Wappalyzer](https://www.wappalyzer.com/) is a browser extension and online tool that identifies the technologies a website uses, frameworks platforms, CDNs, analytics tools, payment processors, and more. It can often detect version numbers, which helps when searching for known vulnerabilities.

# Osint - Repositories and Archives
---

#### Wayback machine

The [Wayback Machine](https://web.archive.org/) is an archive of the Internet dating back to the late 1990s. Search for a domain, and you'll see every snapshot captured over time. This is useful for finding pages that have been removed from the live site but may still be accessible: old login forms, forgotten API endpoints, or content that was published briefly before being taken down.
#### Github

[Git](https://git-scm.com/)is a **version control system** that tracks changes to files over time. GitHub is the most widely used cloud-hosted platform for Git repositories. Developers sometimes accidentally commit sensitive data: API keys, credentials, configuration files, and `.env` files, before realising the repository is public.

#### S3 Buckets

[Amazon S3](https://aws.amazon.com/pm/serv-s3/) (Simple Storage Service) is a cloud storage platform that many organisations use to host files and static website content.

The URL format for an S3 bucket is ==🟡`https://{name}.s3.amazonaws.com`.== Bucket owners set permissions, but misconfigurations are common: a publicly accessible bucket can expose files that were never meant to be seen.

Common naming patterns include `{company}-assets`, `{company}-backup`, `{company}-www`, and `{company}-dev`.

# Automated Discovery - Gobuster Fundamentals
---

Automated discovery uses tools to rapidly send hundreds or thousands of request to a webserver.
	To check whether directories, files and resources exist.

This process relies on wordlists
	text files containing commonly used directory names, file names and paths

#### Gobuster

[Gobuster](https://github.com/OJ/gobuster) is an open-source enumeration tool written in Go. It supports multiple modes: directory/file enumeration (`dir`), DNS subdomain enumeration (`dns`), and virtual host enumeration (`vhost`).

| flag                | Description                                                          |
| ------------------- | -------------------------------------------------------------------- |
|                     |                                                                      |
| `-t` / `--threads`  | Number of concurrent threads (default: 10). Increase for faster scan |
| `-w` / `--wordlist` | Path to the wordlists file. Required for all modes.                  |
| `-o` / `--output`   | Write results to a file instead of stdout                            |
| `--delay`           | Wait time between requests: useful against rate-limited servers      |

###### Word lists
A good wordlist is critical. [SecLists](https://github.com/danielmiessler/SecLists) is the most widely used collection. For directory enumeration, `Discovery/Web-Content/common.txt` and `Discovery/Web-Content/directory-list-2.3-medium.txt` cover most scenarios.

###### dir Mode
The `dir` mode brute-forces directories and files on a web server. The basic syntax is:

```bash
gobuster dir -u "http://10.49.163.149" -w /path/to/wordlist
```

- The `-u` flag specifies the target URL that Gobuster will run its discovery against. 
- The `-w` flag specifies the wordlist file; a list of directory and file names Gobuster will try against the target one by one. 
- Both `-u` and `-w` are required for Gobuster to run; omitting either will result in an error.

| Flag                     | Description                                                |
| ------------------------ | ---------------------------------------------------------- |
|                          |                                                            |
| -x / --extensions        | File extensions to search for (e.g., -x .php,.txt,.js)     |
| -r / --followredirect    | Follow HTTP redirects                                      |
| -k / --no-tls-validation | Skip certificate verification (useful in lab environments) |
| -s / --status-codes      | Only show specific status codes (e.g., -s 200,301)<br>     |

```
╰─❯ gobuster dir -u http://10.49.163.149/ -w /usr/share/wordlists/seclists/Discovery/Web-Content/common.txt
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.49.163.149/
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/seclists/Discovery/Web-Content/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/assets               (Status: 301) [Size: 178] [--> http://10.49.163.149/assets/]
/contact              (Status: 200) [Size: 3108]
/customers            (Status: 302) [Size: 0] [--> /customers/login]
/development.log      (Status: 200) [Size: 27]
/monthly              (Status: 200) [Size: 28]
/news                 (Status: 200) [Size: 2538]
/private              (Status: 301) [Size: 178] [--> http://10.49.163.149/private/]
/robots.txt           (Status: 200) [Size: 46]
/sitemap.xml          (Status: 200) [Size: 1391]
Progress: 4751 / 4751 (100.00%)
===============================================================
Finished
===============================================================
```


# Automated Discovery - Subdomains and Virtual hosts
---

The next mode we’ll focus on is the dns and vhost mode. The dns mode allows Gobuster to brute-force subdomains. 

During a penetration test,  checking the subdomains of your target’s top domain is essential. 

Just because something is patched in the regular domain, it doesn't mean it is also patched in the subdomain. An opportunity to exploit a vulnerability in one of these subdomains may exist.

```
For example, if TryHackMe owns tryhackme.thm and mobile.tryhackme.thm, there may be a vulnerability in mobile.tryhackme.thm that is not present in tryhackme.thm.

That is why it is important to search for subdomains as well!
```

#### Subdomains vs Virtual Hosts

A subdomain is resolved through dns
	e.g blog.example.thm is a dns record that points to an IP address

A virtual host (vhost) is resolver by the web server .
	Multiple sites can run on the same IP address with same server via HOST:

#### Preparing the Environment

Preparing the Environment

We are going to work in a local network with a DNS server on the web server. To ensure we can resolve the domains used throughout this room, you need to change the /etc/resolv-dnsmasq file:

Open up a terminal on the AttackBox and enter the command: sudo nano /etc/resolv-dnsmasq.
    
Insert nameserver 10.49.163.149 as the first line.
Save the file by pressing CTRL+O, followed by pressing ENTER, and then exit the editor by pressing CTRL+X.

Enter the command /etc/init.d/dnsmasq restart to restart the Dnsmasq service.

```
my resovfile was at 
─❯ cat /etc/resolv.conf
───────┬────────────────────────────────────────────────
       │ File: /etc/resolv.conf
───────┼────────────────────────────────────────────────
   1   │ # Generated by NetworkManager
   2   │ nameserver 10.49.163.149
   3   │ nameserver <ip >

```


#### Updating host files

To ensure the domain in this room resolves correctly
	We manually ,map it to the target IP using /etc/host


```

- Open a terminal on the AttackBox and run: sudo nano /etc/hosts.
- Add the following line at the end of the file: 10.49.163.149 example.thm.
- Save the file by pressing CTRL+O, then ENTER, and exit using CTRL+X.
- You can verify the change by running: ping example.thm.

The file should look something like this:
AttackBox Terminal

           
root@ip-10-82-108-230:~# cat /etc/hosts
127.0.0.1	localhost
127.0.0.1   vnc.tryhackme.tech
127.0.1.1	tryhackme.lan	tryhackme

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
10.49.163.149 example.thm

```

╰─❯ ping example.thm
PING example.thm (10.49.163.149) 56(84) bytes of data.
64 bytes from example.thm (10.49.163.149): icmp_seq=1 ttl=62 time=263 ms
64 bytes from example.thm (10.49.163.149): icmp_seq=2 ttl=62 time=256 ms
64 bytes from example.thm (10.49.163.149): icmp_seq=3 ttl=62 time=254 ms
64 bytes from example.thm (10.49.163.149): icmp_seq=4 ttl=62 time=251 ms
^C
--- example.thm ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 250.843/255.969/263.066/4.516 ms


#### DNS mode

The Dns mode performs dns lookups using wordlist enties such as subdomain candidates.
	The required flags are -d and -w (--wildcard) options in gobuster to force enumeration

Some useful flags for dns mode are:

- -d / --domain   ==>	The target domain to enumerate
- -i / --show-ips 	==> Show the IP addresses that subdomains resolve to
- -r / --resolver 	==> Use a custom DNS server for lookups

```
╰─❯ gobuster dns -d example.thm -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt --wildcard
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:            example.thm
[+] Threads:           10
[+] Wildcard forced:   true
[+] Timeout:           1s
[+] Wordlist:          /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: shop.example.thm

Found: academy.example.thm

Found: www.shop.example.thm

Found: primary.example.thm

Progress: 5000 / 5001 (99.98%)
===============================================================
Finished
===============================================================
```


#### Vhost mode

The vhost mode doesnt use dns. Instead it sends http request to the target IP. It cycles through wordlist entries.

Run the vhost scan with the following commands. The --append-domain flag tells Gobuster to combine each wordlist entry with the domain, and --exclude-length filters out false positives that share a common response size:

```
           root@tryhackme:~# gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --wildcard
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:            example.thm
[+] Threads:           10
[+] Wildcard forced:   true
[+] Timeout:           1s
[+] Wordlist:          /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: shop.example.thm

Found: www.shop.example.thm

Found: webdisk.shop.example.thm

Found: autodiscover.shop.example.thm

Found: autoconfig.shop.example.thm

Found: academy.example.thm

Found: primary.example.thm

Progress: 4997 / 4998 (99.98%)
===============================================================
Finished
===============================================================
        
```


How many virtual hosts on acmeitsupport.thm respond with status code 200?

```
3
```

```
╰─❯ gobuster vhost -u "http://10.49.163.149" --domain acmeitsupport.thm -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:              http://10.49.163.149
[+] Method:           GET
[+] Threads:          10
[+] Wordlist:         /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt
[+] User Agent:       gobuster/3.6
[+] Timeout:          10s
[+] Append Domain:    true
[+] Exclude Length:   257,262,276,298,301,309,310,312,261,299,308,252,263,280,302,311,314,268,271,279,303,258,260,278,286,287,317,319,256,282,288,292,307,250,253,265,269,300,304,270,283,305,306,272,284,254,277,291,296,313,315,318,259,266,267,320,251,255,264,273,275,289,290,293,285,294,295,316,274,281,297
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
==🟡Found: admin.acmeitsupport.thm Status: 200 [Size: 66]==
==🟡Found: blog.acmeitsupport.thm Status: 200 [Size: 58]==
==🟡Found: shop.acmeitsupport.thm Status: 200 [Size: 58]==
Progress: 5000 / 5001 (99.98%)
===============================================================
Finished
===============================================================
```
