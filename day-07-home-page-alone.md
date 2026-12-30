# Day 7: Home (Page) Alone

**Cybersecurity concepts learned:** HTTP, DNS, HTML, JavaScript, Status codes

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material. *My experience* is from my own notes.

## 1. Lab Overview
**Room content.** A web basics room showing one website three ways: the rendered page, its source code and its network traffic. Web security starts with knowing what the browser receives and sends.

## 2. Learning Objectives
Explain how a page is requested and built, and read source and HTTP details.

## 3. Concepts and Technical Definitions
**Client and server.** The client (browser) sends a request; the server returns a response.

**DNS.** Translates a domain name into an IP address so the client knows where to connect.

**HTTP.** The request and response protocol of the web. It is stateless, so sites use cookies or tokens to remember users. **HTTPS** carries HTTP inside TLS, which encrypts it and authenticates the server.

**HTML, CSS, JavaScript.** Structure, appearance and behaviour. All of it reaches the user's device, so it can be read and changed there.

**User agent.** A header naming the client software. The client sets it, so it can be faked.

## 4. Tools and Technologies
**Browser developer tools** are built into the browser. *Elements* shows the live page structure, *Network* records requests with headers and status, and *Console* runs JavaScript. The room presents these views in an interactive page.

## 5. Commands and Syntax
The room needs none. **Extra context:**
```bash
curl -i https://example.com
dig example.com A
```
`curl -i` prints response headers with the body. `dig ... A` asks for IPv4 address records; read the ANSWER section.

## 6. Practical Methodology
1. View the rendered page to see the user's experience.
2. Read the source to find what the page does not display.
3. Inspect traffic for the resolved address, status code and user agent.

## 7. Important Technical Points
| Status | Meaning |
|---|---|
| 200 | Success |
| 301 / 302 | Redirect |
| 401 | Authentication needed |
| 403 | Refused |
| 404 | Not found |
| 500 | Server error |

**GET** retrieves data; **POST** submits it.

## 8. Findings and Observations
**Room content.** The three views answer different questions about the same visit.

**My experience.** I worked on DNS lookup.

## 9. Key Takeaways
**My takeaway.** DNS translates domain names into IP addresses, and lookups are also useful in investigations.

## 10. Important Keywords
- **Header:** extra information on a request or response.
- **Cookie:** small value the browser stores and returns.
- **DOM:** the browser's live model of a page.

## 11. Further Learning
TLS, cookie flags, the same-origin policy and proxies.
