# 🎄 Day 07 – Home (Page) Alone

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red)
![Day](https://img.shields.io/badge/Day-07-blue)
![Category](https://img.shields.io/badge/Category-Web%20Fundamentals-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## 📌 Room Information

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 07
- **Room Name:** Home (Page) Alone
- **Category:** Web Fundamentals
- **Difficulty:** Easy (Beginner Level)
- **Learning Focus:** Web Security, Networking & Blue Team

🔗 **Room Link:** https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an

## 🎯 Learning Objectives

The objective of this room was to understand how websites work, explore the fundamental technologies behind web applications, and investigate suspicious website activity from a cybersecurity perspective.

**Key learning objectives:**

- Understand HTML, CSS, and JavaScript.
- Learn how web browsers communicate with web servers.
- Understand DNS resolution.
- Explore HTTP and HTTPS protocols.
- Understand HTTP request methods.
- Learn about HTTP headers and response status codes.
- Investigate suspicious URLs and phishing websites.
- Understand web fundamentals from a defensive security perspective.

## 📚 Topics Covered

### 1. Understanding Web Technologies

Websites are built using several technologies that work together to provide content, visual presentation, and functionality.

The three fundamental web technologies are:

| Technology | Full Form | Purpose |
|---|---|---|
| HTML | HyperText Markup Language | Defines webpage structure. |
| CSS | Cascading Style Sheets | Controls webpage appearance. |
| JavaScript | JavaScript | Adds functionality and interactivity. |

Understanding these technologies helps cybersecurity professionals analyze websites and recognize potentially malicious behavior.

### 2. HyperText Markup Language (HTML)

HTML is a markup language used to organize and structure content on web pages.

It uses elements and tags to define different types of content.

**Common HTML tags:**

| Tag | Purpose |
|---|---|
| `<html>` | Defines the root HTML document. |
| `<head>` | Contains document metadata and resource references. |
| `<title>` | Defines the webpage title. |
| `<body>` | Contains the visible webpage content. |
| `<h1>` | Defines a main heading. |
| `<p>` | Defines a paragraph. |
| `<img>` | Displays an image. |
| `<a>` | Creates a hyperlink. |
| `<form>` | Creates a form for collecting user input. |
| `<input>` | Defines an input field. |

**Basic HTML example:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Web Security Learning</title>
</head>
<body>
    <h1>Cybersecurity Fundamentals</h1>
    <p>Learning how websites work.</p>
</body>
</html>
```

**Security Importance:**

HTML source code can provide useful information about webpage structure, embedded resources, hyperlinks, and form behavior.

Security analysts can examine webpage source code during authorized investigations to identify potentially suspicious elements.

### 3. Cascading Style Sheets (CSS)

CSS is a stylesheet language used to control the visual presentation of web pages.

**CSS controls:**

- Text colors.
- Background colors.
- Font styles and sizes.
- Element positioning.
- Page layouts.
- Spacing and alignment.
- Responsive design.

**Basic CSS example:**

```css
body {
    background-color: #ffffff;
    font-family: Arial, sans-serif;
}

h1 {
    color: navy;
}
```

**Security Importance:**

Phishing websites may use CSS to imitate the appearance of legitimate websites.

A professional-looking webpage does not necessarily indicate that the website is trustworthy.

Users should verify the website's domain and legitimacy before submitting sensitive information.

### 4. JavaScript

JavaScript is a programming language used to add dynamic behavior and functionality to web pages.

**Common applications of JavaScript:**

- Interactive buttons.
- Form validation.
- Dynamic content updates.
- Animations.
- Notifications.
- Communication with web servers.
- Interactive web applications.

**Basic JavaScript example:**

```javascript
console.log("Learning Web Security");
```

**Security Importance:**

JavaScript is widely used in legitimate web applications, but malicious scripts can also be used to perform unauthorized actions or redirect users to suspicious websites.

Security analysts should examine suspicious scripts within authorized and isolated investigation environments.

### 5. Domain Name System (DNS)

The Domain Name System is a distributed naming system that helps translate human-readable domain names into IP addresses.

Computers use IP addresses to communicate across networks, while users typically access websites through domain names.

**Basic DNS resolution process:**

1. A user enters a website address into a browser.
2. The browser or operating system checks available DNS information.
3. A DNS resolver is queried when necessary.
4. The resolver returns the relevant IP address.
5. The browser establishes a connection with the destination server.

**Why is DNS important in cybersecurity?**

DNS information can help security analysts investigate suspicious domains and identify potentially malicious network activity.

**Blue Team Perspective:**

- Monitor suspicious DNS queries.
- Investigate unfamiliar domains.
- Analyze domain-to-IP relationships.
- Correlate DNS activity with other security logs.
- Identify potentially malicious network destinations.

### 6. Understanding HTTP and HTTPS

HTTP stands for HyperText Transfer Protocol.

It defines how web clients and servers exchange requests and responses.

HTTPS uses TLS encryption to protect HTTP communication between clients and servers.

| Feature | HTTP | HTTPS |
|---|---|---|
| Full Form | HyperText Transfer Protocol | HyperText Transfer Protocol Secure |
| Encryption | No transport encryption | TLS encryption |
| Default Port | 80 | 443 |
| Data Protection | Limited | Encrypted in transit |
| Common Usage | Unencrypted web communication | Secure web communication |

**Important Security Concept:**

HTTPS helps protect data during transmission, but it does not guarantee that a website is legitimate.

Phishing websites can also use HTTPS certificates.

Users should verify the domain name, website context, and legitimacy rather than relying only on the browser's security indicator.

### 7. HTTP Request and Response

Web communication generally follows a client-server model.

A client sends a request to a web server, and the server returns a response.

**HTTP Request:**

An HTTP request may contain:

- Request method.
- Requested resource or path.
- HTTP version.
- Request headers.
- Request body, when applicable.

**HTTP Response:**

An HTTP response may contain:

- HTTP version.
- Status code.
- Response headers.
- Response body.

**Basic web communication workflow:**

```text
User enters a URL
        |
        v
DNS Resolution
        |
        v
Connection to Web Server
        |
        v
HTTP Request
        |
        v
HTTP Response
        |
        v
Browser Displays Webpage
```

For HTTPS connections, TLS protects the communication between the browser and the server.

Understanding this workflow helps security analysts interpret web traffic and investigate suspicious network activity.

### 8. HTTP Request Methods

HTTP methods indicate the intended operation that a client wants to perform on a resource.

**Common HTTP methods:**

| Method | Purpose |
|---|---|
| GET | Retrieves a resource from a server. |
| POST | Submits data to a server for processing. |
| DELETE | Requests the removal of a resource. |
| PUT | Creates or replaces a resource at a specified location. |
| PATCH | Applies partial modifications to a resource. |
| HEAD | Retrieves response headers without the response body. |

**GET Request Example:**

```http
GET /index.html HTTP/1.1
Host: example.com
```

**POST Request Example:**

```http
POST /feedback HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 15

message=example
```

These examples use generic resources and sample data for educational purposes.

**Security Importance:**

HTTP methods provide useful context during web traffic investigations.

For example, POST requests may indicate form submissions or other data transfers. However, the request method alone does not establish whether an activity is malicious.

### 9. HTTP Headers

HTTP headers provide additional information about requests and responses.

They help clients and servers communicate information about content, connection behavior, and other request or response properties.

**Common HTTP headers:**

| Header | Purpose |
|---|---|
| Host | Identifies the requested host. |
| User-Agent | Provides information about the client application. |
| Content-Type | Identifies the format of the message content. |
| Accept | Indicates content types accepted by the client. |
| Content-Length | Indicates the message content length in bytes. |
| Referer | May identify the page from which a request originated. |
| Cookie | Sends stored cookie information to the server. |
| Set-Cookie | Instructs the browser to store cookie information. |

**User-Agent Header:**

The User-Agent header may provide information about the browser, operating system, or client application making a request.

**Blue Team Perspective:**

HTTP headers can provide useful investigation context when analyzing web server logs, proxy logs, and suspicious network traffic.

However, header values can be modified or spoofed and should not be treated as definitive evidence of identity.

### 10. HTTP Response Status Codes

HTTP status codes indicate the outcome of a client's request.

**Status code categories:**

| Range | Category |
|---|---|
| 1xx | Informational Responses |
| 2xx | Successful Responses |
| 3xx | Redirection Responses |
| 4xx | Client Error Responses |
| 5xx | Server Error Responses |

**Common HTTP status codes:**

| Status Code | Meaning |
|---|---|
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found / Temporary Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

**Security Importance:**

HTTP status codes help analysts understand how web servers respond to requests.

Repeated errors, unusual request patterns, and unexpected redirections may provide useful context during security investigations.

Status codes should always be correlated with other available evidence before determining whether an activity is malicious.

### 11. Phishing Website Investigation

Phishing websites are deceptive web pages designed to manipulate users into revealing sensitive information or performing unsafe actions.

They may imitate legitimate websites to appear trustworthy.

**Common phishing website indicators:**

- Suspicious or unfamiliar domain names.
- Unexpected requests for sensitive information.
- Misleading hyperlinks.
- Unusual website behavior.
- Unexpected redirections.
- Inconsistent branding.
- Unnecessary requests for organizational information.

**Potential information targeted by phishing websites:**

- Login credentials.
- Personal information.
- Employee details.
- Organizational information.
- Internal software and security information.

**General investigation methodology:**

1. Identify the suspicious URL within the authorized investigation scope.
2. Examine the webpage in a controlled environment.
3. Review the available webpage source code.
4. Understand the webpage's form behavior.
5. Examine available DNS information.
6. Review HTTP requests and responses.
7. Analyze relevant headers and status codes.
8. Document suspicious indicators and potential security risks.

**Important Security Practice:**

Suspicious websites should be investigated using authorized and isolated environments. Real credentials or confidential information should never be submitted to an untrusted website.

## 🛡️ Blue Team / SOC Analyst Perspective

Web fundamentals are important for Security Operations Center analysts because many cybersecurity incidents involve web applications, suspicious URLs, phishing websites, and network communication.

A SOC Analyst should understand how browsers and servers communicate and how web traffic can provide evidence during security investigations.

**Important Monitoring and Investigation Activities:**

- Investigate suspicious URLs.
- Analyze phishing websites.
- Review DNS query logs.
- Examine HTTP requests and responses.
- Analyze web server and proxy logs.
- Review unusual User-Agent values.
- Investigate unexpected redirections.
- Monitor unusual HTTP request patterns.
- Identify potentially suspicious data transfers.
- Correlate web activity with other security alerts.

**Security Recommendations:**

- Use HTTPS for sensitive web communication.
- Verify website domains before submitting information.
- Implement secure web filtering and DNS security controls.
- Monitor suspicious network destinations.
- Maintain centralized web and network logs.
- Educate users about phishing websites.
- Investigate suspicious form submissions.
- Avoid relying solely on website appearance as a trust indicator.
- Use authorized sandbox environments for suspicious URL analysis.
- Validate security findings using multiple sources of evidence.

## 💡 Key Learnings

After completing this learning session, I strengthened my understanding of:

- HTML and webpage structure.
- CSS and webpage styling.
- JavaScript and webpage interactivity.
- Domain Name System fundamentals.
- DNS resolution.
- HTTP and HTTPS protocols.
- Client-server communication.
- HTTP request and response structure.
- HTTP request methods.
- HTTP headers and User-Agent information.
- HTTP response status codes.
- Phishing website investigation.
- Web security from a Blue Team and SOC Analyst perspective.

## 🛠️ Tools & Technologies

- TryHackMe
- TryHackMe Interactive Website Simulator
- Web Browser
- HTML
- CSS
- JavaScript
- Domain Name System (DNS)
- HTTP and HTTPS
- HTTP Request and Response Analysis
- Webpage Source Code Analysis

## 📸 Practical Evidence

Screenshots from my learning session will be documented here.

<img width="1900" height="922" alt="Screenshot 2026-12-22 225954" src="https://github.com/user-attachments/assets/d95f54b8-7a2d-477a-b088-5c6c25fe4189" />

<img width="1888" height="912" alt="image" src="https://github.com/user-attachments/assets/c662f22d-31ab-4b33-9eaf-d1df3fbd294d" />

## 📈 Skills Developed

- Web Fundamentals
- HTML Fundamentals
- CSS Fundamentals
- JavaScript Fundamentals
- Networking Fundamentals
- DNS Analysis
- HTTP Traffic Analysis
- HTTP Header Analysis
- Webpage Source Code Analysis
- Suspicious URL Investigation
- Phishing Website Analysis
- Web Security Fundamentals
- Blue Team Fundamentals

## 📝 Personal Reflection

Day 7 helped me understand how websites work and how web technologies contribute to modern cybersecurity investigations.

I learned how HTML, CSS, and JavaScript work together to provide webpage structure, appearance, and functionality. I also explored how DNS resolution allows browsers to locate web servers and how HTTP requests and responses enable communication between clients and servers.

Understanding HTTP methods, headers, and response status codes provided useful insight into how web traffic can be analyzed during security investigations.

The phishing website scenario demonstrated why a legitimate-looking webpage should not automatically be considered trustworthy. It also highlighted the importance of examining suspicious URLs, webpage source code, and network communication.

From a Blue Team and SOC Analyst perspective, this session helped me understand how web fundamentals support phishing investigations, network traffic analysis, security monitoring, and incident response.

I will continue improving my practical cybersecurity knowledge through the TryHackMe Advent of Cyber 2026 journey.

---

**Learning Status:** Day 7 Documentation

**Journey:** TryHackMe Advent of Cyber 2026

*These notes are written for educational and portfolio purposes. No challenge flags, credentials, challenge-specific investigation results, or proprietary room answers are published.*
