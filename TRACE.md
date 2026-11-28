## Part A: Trace a URL
URL Used: `https://www.dorsu.edu.ph`

Command Used: `nslookup www.dorsu.edu.ph`


Output:
```text
Server:  192.168.1.
Address:  192.168.1.1#53

Non-authoritative answer:
Name:   www.dorsu.edu.ph
Address: 104.21.30.104
```

## The journey of a URL

There are six stages:

1. The URL – For my example, I chose [https://www.dorsu.edu.ph/](https://www.dorsu.edu.ph/). In this address, https:// is the protocol that tells the browser to connect securely, www.dorsu.edu.ph is the domain name identifying the website, and / is the path pointing to the homepage.

2. DNS Lookup – Because servers locate each other using numeric IP addresses rather than words, the browser has to translate the domain name first. It sends a DNS query to a DNS server, which looks up www.dorsu.edu.ph and sends back its matching IP address, just like the result I got using nslookup.

3. Connection – Once the browser has the server's IP address, it opens a network connection using TCP. Since the URL uses HTTPS, the browser also performs a TLS handshake to encrypt all traffic between my device and the server, protecting the data from being intercepted or altered.

4. HTTP Request – With a secure connection ready, the browser sends an HTTP request asking the server for the webpage. It uses the GET method along with the / path and request headers so the server knows exactly which page to retrieve.

5. HTTP Response – The web server processes the request and replies with an HTTP response. This reply includes a status code (such as 200 OK), response headers with details about the data, and the actual HTML code that structures the page.

6. Rendering – Finally, the browser turns that code into a visible webpage on screen. It builds the DOM from the HTML and the CSSOM from the styles, calculates each element's position during layout, and paints the pixels—while also sending extra requests to load external CSS, JavaScript, and image files.

# URL Trace Diagram
![My URL Trace Diagram](images/trace-diagram.png)

## Follow-up Questions

1. In your trace, which computer is the client and which is the server?

Here, my laptop running Google Chrome is the client sending out the request for the webpage, while the server is the host machine serving the DOrSU site that processes the request and sends the page back to my browser.

2. If the DNS lookup fails, what does the user see in the browser?

Without a successful DNS lookup, the browser can't find the IP address needed to reach the server, so it shows an error screen like "This site can't be reached" or DNS_PROBE_FINISHED_NXDOMAIN instead of the page.

3. What is the difference between status codes 200, 301 and 404? Give a real-life situation for each.

200 status code means the request succeeded and the server sent back what was asked for—such as loading the DOrSU homepage normally. A 301 status code means the page has moved permanently to a new URL and automatically redirects you there, like when an old link or http:// address forwards you to the updated page. A 404 status code means the server responded, but couldn't find the specific page requested—for instance, opening a broken link or typing a path that doesn't exist on the site.
