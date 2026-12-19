# Web Server Attacks - 1

Enumerate and identify misconfigurations across Apache, Nginx, Node.js, and Python HTTP Server.

## Introduction

Reconnaissance and mis-configuration identification

### Learning Objectives

Identify web server software and versions using response headers and default error pages
Recognise the risks of Python's built-in HTTP server when accidentally exposed
Enumerate Apache directory listings, exposed status pages, and unlinked backup files
Identify debug endpoints, verbose error messages, and environment variable exposure in Node.js Express applications
Detect Nginx autoindex directory listings and exposed nginx_status metrics
Perform a security header audit across multiple servers using curl and nikto

## Identifying Web Servers

Default configurations cause web servers to "announce" themselves with verbose infomration  
Hardened servers respond with more limiated infomration

### The Server Header Response

most direct mehtod for fingerprinting  
different servers respond to requests with own response formats

`> curl -sI <ip address>`  

`-s` suppress the progress bar  
`-I` sends a request for only headers  

| Port | Server             | Default Server Header        |
| ---- | ------------------ | ---------------------------- |
| 80   | Apache2            | Apache/2.4.x (Ubuntu)        |
| 8000 | Python HTTP Server | SimpleHTTP/0.6 Python/3.xx.x |
| 3000 | Node.js Express    | None (set by application)    |
| 8080 | Nginx              | nginx/1.xx.x                 |

Note that Node.js Express relies on the application layer. Developers add the header. the absence of a header is a signal. The reliable identifier for Node.js Express is `X-Powered-By`, unless removed by the developer

### The X-Powered-By Header

Reveals the application layer behind the server.

Node.js header: `X-Powered-By: Express` and is separate from the `Server`. Check for `X-Powered-By` port where `Server` is missing or generic.

### Browser DevTools

Review `Netowork` tab  

Select the main / first request from the list.  
Reivew the `Response Headers`

### Default Error Pages

```bash
# HEAD request: headers only, no body
curl -sI http://MACHINE_IP:PORT/

# GET request: full response including body
curl -s http://MACHINE_IP:PORT/nonexistent-page-xyz
```

Requesting a non-existent path returns the default 404 error page.  

Python returns a plain text response  
Nginx returns its version in the HTML footer  
Apache includes its name in the page body

### Identifying Web Servers Questions

**What value does the Server header return for the Python HTTP Server running on port 8000? (Answer Format: SimpleHTTP/X.X Python/X.X.X)**

`curl -sI 10.67.189.16:8000`


**Which HTTP header reveals the application framework running on port 3000?**

`curl -sI 10.67.189.16:3000`


**What web server software is running on port 8080?**

`curl -sI 10.67.189.16:8080`

## Common Misconfigurations Across Servers

### Security Headers

protect against a range of client-side attacks  

- clickjacking
- MIM sniffing
- cross-site scripting

|Header|Protection Provided|Example Value|  
|-|-|-|  
|X-Frame-Options|Clickjacking (prevents the page from being embedded in an iframe on another domain) Note: superseded by `Content-Security-Policy: frame-ancestors` allowing finer-graned control|`DENY` or `SAMEORIGIN`|
|X-Content-Type-Options|MIME sniffing (prevents browser from guessing content type)|`nosniff`|
|Content-Security-Policy|Restricts locations from where scripts, stylesheets, and other resources may be loaded|`default-src 'self'`|
|Referrer-Policy|Controls content of `Referer` header when navigating to another page|`no-referrer` or `strict-origin`|
|Strict-Trnsport-Security|Forces HTTPS for subsequent requests (only meaninfulg on HTTPS servers)|`max-age=31536000`|  

### Audit with curl  

```bash
:> for port in 80 8000 3000 8080; do echo "=== Port $port ==="; curl -sI http://MACHINE_IP:$port/ | grep -iE "x-frame-options|x-content-type|content-security-policy|strict-transport|referrer-policy" || echo "(no security headers found)"; done

=== Port 80 ===
(no security headers found)
=== Port 8000 ===
(no security headers found)
=== Port 3000 ===
(no security headers found)
=== Port 8080 ===
(no security headers found)
```

Failure to return ouput means those headers are not present.  
Security headers require active configuration.  
They are never present by default.

### Automated Scanning with Nikto  

Checks for known misconfigurations, outdated software, exposed admin interfaces, and missing securiyt headers  
Noisy and easy to detect  
Not useful for stealthy testing  


`-nointeractive` flag suppresses prompts for human input.  

```bash
:> nikto -h http://MACHINE_IP:80 -nointeractive

- Nikto v2.1.5
---------------------------------------------------------------------------
+ Target IP:          MACHINE_IP
+ Target Hostname:    MACHINE_IP
+ Target Port:        80
+ Start Time:         2026-04-11 09:16:09 (GMT1)
---------------------------------------------------------------------------
+ Server: Apache/2.4.58 (Ubuntu)
+ Server leaks inodes via ETags, header found with file /, fields: 0x29af 0x64e9243796aa2 
+ The anti-clickjacking X-Frame-Options header is not present.
+ No CGI Directories found (use '-C all' to force check all possible dirs)
+ Allowed HTTP Methods: HEAD, GET, POST, OPTIONS 
+ OSVDB-561: /server-status: This reveals Apache information. Comment out appropriate line in httpd.conf or restrict access to allowed hosts.
+ OSVDB-3268: /files/: Directory indexing found.
+ OSVDB-3092: /files/: This might be interesting...
+ 6544 items checked: 0 error(s) and 6 item(s) reported on remote host
+ End Time:           2026-04-11 09:16:18 (GMT1) (9 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested
        
```

### Common Miconfigurations Questions

**What finding text does Nikto report when it detects directory indexing on the /files/ path?**
 
```bash  
for port in 80 8000 3000 8080; do echo "=== Port $port ==="; nikto -h http://10.67.189.16:$port/; done
```

## Python HTTP Server

```python

# default command
# starts python server in the current working directory
# uses port 8000
pyhthon3 -m http.server 8000
```

Benefits:  

- quickly share files
- test static pages
- transfer files between machines on the same network
- serves everything in the directory

Risks:

- inappropriatly monitored attack surface
- left to run
- running on public-facing servers, internal network shares, or cloud instances
- matching `allow` rules on a firewall
- no built-in access control, autehntnctions, logging, blocklist, configuration file
- requires no actual exploitation
- No vulnerability to trigger

### Python Directory Listing

Generates own `index.html` listing every available file
If no directory listing is shown developer has overriddent the default file
Must look for subdirectories or likely paths

```bash

# Browse the root of the python server
:> curl -s http://MACHINE_IP:8000
```

### Accessing DotFiles

Python does not hide Dotfiles  
`.env` files can be used to store environment-specific configuration, often including credentiasls  

```bash
:> curl -s http://MACHINE_IP:8000/.env

SECRET_KEY=dev-secret-key-do-not-use
DATABASE_URL=postgresql://webapp:S3cur3DBPass!@localhost/production
DEBUG=True
```

### Downloading and Inspecting Archives

may contain backups, source code, database dumps, or configuration files

```bash
:> curl -s http://MACHINE_IP:8000/backup.zip -o backup.zip
:> unzip backup.zip -d backup-contents/
:> cat backup-contents/db_dump.sql

Archive:  backup.zip
  inflating: backup-contents/db_dump.sql
-- Database dump for staging environment

CREATE TABLE users (id INTEGER PRIMARY KEY, username VARCHAR(50));
INSERT INTO users VALUES (1, 'admin', 'admin@company.com');
INSERT INTO users VALUES (2, 'jsmith', 'jsmith@company.com');

-- End of dump
```

### Python Server Questions

**What database password is stored in the .env file served by the Python HTTP Server?**

`:> curl -s 10.67.189.16:8000`  

**What is the flag found inside the backup archive served by the Python HTTP Server?**

`:> curl 10.67.189.16:8000/backup.zip --output /tmp/backup.zip`  
`grep -i flag /tmp/backup.zip`  



## Apache 2

Most commonly deployed web server  
Default configurations enable access to three specific targets  

- server-status module
- backup files in the document root
- directory listing of specific paths  

### Apache Version Disclousure

use information to identify version-specific vulnerabilities  

```bash
:> curl -SI http://MACHINE_IP:80 | grep -i server

  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0 10671    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
Server: Apache/2.4.58 (Ubuntu)
```

### Apache Directory Listing

`Options +Indexes` causes server to display file listing when a directory does not have an `index.html` or similar default.

- Might be enabled intentionally for internal file sharing.
- Might be left on accidently, allowing access to sensitive data

Find directories and visit directories in the browser
Threat actors will read every file in a directory, regardless of file type  

### The mod_status Page

`mod_status` powers the built-in status page.
`Require all granted` incorrectly configures mod_status to be accessible from any IP  
correct configuration makes mod_status available only from  localhost  

- shows active connections and paths  
- shows total number of requests served since server startup
- shows worder states (idle, writing, reading, closing)  
- shows server version
- shows start time

```bash
# access mod_status
:>  http://MACHINE_IP:80/server-status
```

### Finding Unlinked Files with Gobuster

can discover unlinked paths using wordlists

- backup files
- old configuration copies
- forgetten test files

```bash
# -u is the target URL
# -w is the wordlist path
# -x tells gobuster to also append these extensions to each word
gobuster dir -u http://TARGET_IP:80 -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -x bak,txt,html -t 20
```

Key files include:

- .bak files frequently contain configuraiton, credentials, or source code
- .htpasswd stores usernames and hashed passwords  

### Apache Questions

**What Apache module exposes real-time server statistics at /server-status?**

in the text  

**What is the flag found in the /files/ directory on Apache?**

In the browser

## Node.js (Express)

runs application code rather than static files from a document root  
the code determines every response to a request

threat: developers leave developmente-mode features enabled when pushed to production

- debug endpoints
- verbose error responses
- exposed environment variables

### Framework Fingerprinting

Looking for `X-Powered-By: Express`

```bash

# default port: 3000
:> curl -sI http://MACHINE_IP:3000
```

```http
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 56
ETag: W/"38-K8iCfm09rMr0MV0NsgqdAb94DAk"
Date: Sat, 11 Apr 2026 07:27:28 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

### Reading the Application Version

Root path of Express applications often return JSON status response  
Used to identify version-specific vulnerabilities

```bash
:> curl -s http://MACHINE_IP:3000

{"status":"ok","app":"company-portal","version":"1.2.0"}
```

### Triggering Verbose Errors  

Built-in error handling shows stack traces in developer mode (`NODE_ENV` set to development)  
Built-in error handling suppresses stack traces in production mode (`NODE_ENV` set to production)  
Developer-created error handling exposes stack trace in both development and production environment, unless specifically hardened.  

`:> curl -s http://MACHINE_IP:3000/api/users | python3 -m json.tool`  

```json
{
    "error": "connect ECONNREFUSED 127.0.0.1:5432",
    "stack": "Error: connect ECONNREFUSED 127.0.0.1:5432\n    at /opt/nodeapp/app.js:16:15\n    at Layer.handle [as handle_request] (/opt/nodeapp/node_modules/express/lib/router/layer.js:95:5)\n    at next (/opt/nodeapp/node_modules/express/lib/router/route.js:149:13)\n    at Route.dispatch (/opt/nodeapp/node_modules/express/lib/router/route.js:119:3)\n    at Layer.handle [as handle_request] (/opt/nodeapp/node_modules/express/lib/router/layer.js:95:5)\n    at /opt/nodeapp/node_modules/express/lib/router/index.js:284:15\n    at Function.process_params (/opt/nodeapp/node_modules/express/lib/router/index.js:346:12)\n    at next (/opt/nodeapp/node_modules/express/lib/router/index.js:280:10)\n    at expressInit (/opt/nodeapp/node_modules/express/lib/middleware/init.js:40:5)\n    at Layer.handle [as handle_request] (/opt/nodeapp/node_modules/express/lib/router/layer.js:95:5)",
    "query": "SELECT * FROM users"
}
```

contains error message, stack trrace, and context for the error  
shows internal file paths, module names, and database query  

### Enumerating routes via Debug Endpoints

Developers sometimes build a debug endpoint that lists every registered route for convenience during development, then forget to remove it before going live.  

```bash
:> curl -s http://MACHINE_IP:3000/api/routes
[
    {"method":"GET","path":"/"},
    {"method":"GET","path":"/api/users"},
    {"method":"GET","path":"/api/routes"},
    {"method":"GET","path":"/api/debug/env"}
]        
```

`api/routes` endpoint reads Express's internal `app._router.stack` property

- common misconfguration pattern
- internal property that might vary between Express versions
- Changed between Express 4 and Express 5  
  
Saves enumeration time  
reveals existing endpoints  

### Exposed Environment Variables

```bash
:> curl -s http://MACHINE_IP:3000/api/debug/env

{"NODE_ENV":"development","DB_PASSWORD":"NodeDBPass2024!","PORT":"3000","DB_HOST":"localhost:5432","APP_NAME":"company-portal"}r     
```

reveals credentails, API keys, and/or configuration flags  

### Static File Serving  

Express applications commonly use the express.static() middleware to serve front-end assets like JavaScript files, stylesheets, and configuration.  

Client-side JavaScript files might contain API endpoint URLs, internal hostnames, or debug flags embedded as constants.

```bash
:> curl -s http://MACHINE_IP:3000/static/config.js

// Client-side configuration
const API_BASE = 'http://internal-api.company.local:8080';
const DEBUG = true;
const VERSION = '1.2.0';    
```

Configuration files served as static assets are easy to overlook because they are technically meant to be public (the browser needs them).  
But "meant to be public" is different from "contains only public information.

`express.static()` silently returns a 404 for dotfiles by default.  
Requires shell access or a different route to reach the dotfile.  

### NODE.js Questions

**What value does the NODE_ENV variable have in the debug endpoint response?**

`:> curl -s http://10.67.131.190:3000/api/debug/env`


**What is the flag found in the static files served by the Node.js application?**

`:> curl -s http://10.67.131.190:3000/static/config.js`


## NGINX

configuration files live in /etc/nginx/ on Ubuntu  
reading the site configuration in /etc/nginx/sites-available/ will show you exactly what directories are exposed and what modules are enabled  

most common uses:

- reverse proxy
- load balancer
- high-performance static file server  
  
Often sits in front of an application server and handles the public-facing traffic.  
Misconfigured Nginx instance can expose internal structure, reveal operational data, or make files accessible that should not be.  

### NGINX Version Disclosure

```bash
:> curl -sI http://MACHINE_IP:8080 | grep -i server

Server: nginx/1.24.0 (Ubuntu)  
```

`server_tokens` directove controls both `Server` header and version string  
`server_tokens off` suppresses version from both header and version string  

Request non-existent path to confirm if `server_tokens` is truly off or only partially configured  

```bash
:> curl -s http://MACHINE_IP:8080/nonexistent-path
```

```html
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.24.0 (Ubuntu)</center>
</body>
</html>        
```

### Directory Listing with Autoindex

directory listing not enabled by default  
directory listing requires `autoindex` in a location block:

```nginx
location /files/ {
    autoindex on;
    root /var/www/nginx/;
}
```

Risks

- using this legitimate configuration on any path with sensitive data  
- using legitimate configuration on production server with no access control

### nginx_status Endpoint  

the `stub_status` modlue exposes real-time connection metrics at a configurable URL  
secure confugraiton restricts acess to localhost  
confirms internal monitoring setup  
may indicate similarly exposed endpoints

```nginx
location /nginx_status {
    stub_status;
    allow all;  # Should be: allow 127.0.0.1; deny all;
}
```

```bash
:> curl -s http://MACHINE_IP:8080/nginx_status

Active connections: 1 
server accepts handled requests
 15 16 17 
Reading: 0 Writing: 1 Waiting: 0         
```  

Output is shorthand, uses unlabeled data

- total accepted connections: 15
- total handled connections: 16
- total requests since server started: 17  

### NGINX Questions

**What Nginx directive enables directory listing in a location block?**

**What URL path exposes Nginx connection statistics?**

**What is the flag found in the directory listing on port 8080?**