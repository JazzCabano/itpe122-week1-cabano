## Part B - DevTools Investigation
# Elements Panel
When I right-clicked the DOrSU logo and selected Inspect, Chrome opened the Elements panel and highlighted the element along with attributes like its src, alt, width, and height.

![Elements panel screenshot](screenshots/b1-elements.png)

After double-clicking the attribute text in DevTools, I typed in my full name and then reloaded the page to see what would happen.

 My change vanished upon reload because edits made in Chrome DevTools only alter my local browser's temporary copy of the page and never change the actual files on the web server.
 # Styles Panel
With the h2#start-title heading ("Start your DOrSU journey") selected, I checked its active styling in DevTools:

1. **Color:** rgb(255, 255, 255)

2. **Font-family:** Poppins, sans-serif

3. **Font-size:** 32px

In the Styles tab, I noticed several inherited properties—such as font-family, color, line-height, and font-size—crossed out. The browser ignored these rules because a more specific CSS rule targeting the heading overrode them.
![Styles Panel screenshot](screenshots/b2-styles.png)
Finally, I edited the background and accent color variables under #dorsu-home directly in the Styles panel (changing the section background to black and the accents to red), and the webpage updated immediately on screen.
## Network Panel
![Network Panel screenshot](screenshots/b3-network.png)

| What I checked | My finding |
| :--- | :--- |
| Request URL | https://www.dorsu.edu.ph/ |
| Request method | GET |
| Status code | 200 OK |
| Content-Type (response header) | text/html; charset=UTF-8 |
| Server (response header, if shown) | cloudflare |
| Total number of requests | 81 |
| Total data transferred | 2.3MB |
| Load time (no throttling) | 2.25 s |
| Load time (Slow 4G) | 33.44 s |
| Largest file and its size | Website-1260-x-630-px-86.png (861 kB) |

**REFLECTION**

Why does the page make so many requests, and what does the Slow 4G result tell you about users with weak signal here in Davao Oriental?

The DOrSU site makes plenty of requests because loading a complete webpage requires separate files—such as HTML, CSS, JavaScript, images, and fonts—working together. From my own test, I recorded 78 requests totaling 2.5 MB of data, with load times jumping from 2.25 seconds without throttling to 14.12 seconds on Slow 4G. For students and staff dealing with weak or spotty signal across parts of Davao Oriental, that delay means noticeably longer wait times, which shows why keeping the site optimized matters for a smoother experience. 
