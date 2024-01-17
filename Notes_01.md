# SEC260-Notes / HTTP

## Instructions:

1. [https://www.champlain.edu/academics/library/Links to an external site.](https://www.champlain.edu/academics/library/)
 
2. Search for "HTTP The Definitive Guide"

3. Select David Gourley's book

4. Access Options -> AccessResource

5. Redirects to O'Reilly's site

6. Use Champlain .edu account & newly created password via O'Reilly's site

7. Read Chapter 1 (Overview of HTTP)

***

## Notes:

### `HTTP: The Internet’s Multimedia Courier`

HTTP moves the bulk of this information quickly, conveniently, and reliably from web servers all around the world to web browsers on people’s desktops.

Because HTTP uses reliable data-transmission protocols, it guarantees that your data will not be damaged or scrambled in transit, even when it comes from the other side of the globe.

***

### `Web Clients and Servers`

Web content lives on web servers. Web servers speak the HTTP protocol, so they are often called HTTP servers. These HTTP servers store the Internet’s data and provide the data when it is requested by HTTP clients.

The clients send HTTP requests to servers, and servers return the requested data in HTTP responses.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b31e019e-aa90-4dac-a229-9e495bb7b9ab)

Web browsers request HTTP objects from servers and display the objects on your screen.

When you browse to a page, such as “http://www.oreilly.com.cobalt.champlain.edu/index.html,” your browser sends an HTTP request to the server www.oreilly.com

The server tries to find the desired object (in this case, “/index.html”) and, if successful, sends the object to the client in an HTTP response, along with the type of the object, the length of the object, and other information.

***

### `Resources`

Web servers host web resources.` A web resource is the source of web content`.

The simplest kind of web resource is a static file on the web server’s filesystem. These files can contain anything: they might be text files, HTML files, Microsoft Word files, Adobe Acrobat files, JPEG image files, AVI movie files, etc.

However, resources don’t have to be static files. Resources can also be software programs that generate content on demand. 

These dynamic content resources can generate content based on your identity, on what information you’ve requested, or on the time of day. They can show you a live image from a camera, or let you trade stocks, search real estate databases, or buy gifts from online stores

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/acfafb19-37c1-42f6-8c02-7ddcd04ba558)

In summary, a resource is any kind of content source. A file containing your company’s sales forecast spreadsheet is a resource. A web gateway to scan your local public library’s shelves is a resource. An Internet search engine is a resource.

***

### `Media Types`

HTTP carefully tags each object being transported through the Web with a data format label called a `MIME` type. `MIME (Multipurpose Internet Mail Extensions)` was originally designed to solve problems encountered in moving messages between different electronic mail systems. MIME worked so well for email that HTTP adopted it to describe and label its own multimedia content.


Web servers attach a MIME type to all HTTP object data. When a web browser gets an object back from a server, it looks at the associated MIME type to see if it knows how to handle the object.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2d3b2165-b441-403a-a4bf-61ce98aa5efd)

Most browsers can handle hundreds of popular object types: displaying image files, parsing and formatting HTML files, playing audio files through the computer’s speakers, or launching external plug-in software to handle special formats.

A MIME type is a textual label, represented as a primary object type and a specific subtype, separated by a slash. For example:
> 
> An HTML-formatted text document would be labeled with type text/html
>
> A plain ASCII text document would be labeled with type text/plain
>
> A JPEG version of an image would be image/jpeg
>
> A GIF-format image would be image/gif
>
> An Apple QuickTime movie would be video/quicktime
>
> A Microsoft PowerPoint presentation would be application/vnd.ms-powerpoint

A very thorough MIME type list is provided in [Appendix D](https://learning-oreilly-com.cobalt.champlain.edu/library/view/http-the-definitive/1565925092/apd.html).

***

### `URIs`

Each web server resource has a name, so clients can point out what resources they are interested in. 

The server resource name is called a `uniform resource identifier, or URI`. URIs are like the postal addresses of the Internet, uniquely identifying and locating information resources around the world.

Here’s a URI for an image resource on Joe’s Hardware store’s web server:
>
> http://www.joes-hardware.com/specials/saw-blade.gif

The photo below shows how the URI specifies the HTTP protocol to access the saw-blade GIF resource on Joe’s store’s server. 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c7d5f994-3039-45cc-aa7d-2f2674d24268)

Given the URI, HTTP can retrieve the object. URIs come in two flavors, called URLs and URNs.

***

### `URLs`

The `uniform resource locator` (URL) is the most common form of resource identifier. URLs describe the specific location of a resource on a particular server. They tell you exactly how to fetch a resource from a precise, fixed location.

Today, almost every URI is a URL

URL Examples:
>
> http://www.oreilly.com.cobalt.champlain.edu/index.html
>
> http://www.yahoo.com.cobalt.champlain.edu/images/logo.gif

Most URLs follow a standardized format of three main parts:
>
> The first part of the URL is called the `scheme` , and it describes the protocol used to access the resource. This is usually the HTTP protocol (http:// ).
>
> The second part gives the server Internet address (e.g., www.joes-hardware.com).
>
> The rest names a resource on the web server (e.g., /specials/saw-blade.gif ).

***

### `URNs`

The second flavor of URI is the `uniform resource name, or URN.` A URN serves as a unique name for a particular piece of content, independent of where the resource currently resides. 

These location-independent URNs allow resources to move from place to place. URNs also allow resources to be accessed by multiple network access protocols while maintaining the same name.

For example, the following URN might be used to name the Internet standards document “RFC 2141” regardless of where it resides (it may even be copied in several places):
>
> urn:ietf:rfc:2141

URNs are still experimental and not yet widely adopted. To work effectively, URNs need a supporting infrastructure to resolve resource locations; the lack of such an infrastructure has also slowed their adoption. But URNs do hold some exciting promise for the future.

Unless stated otherwise, we adopt the conventional terminology and use URI and URL interchangeably for the remainder of this book.

***

### `Transactions`

An HTTP transaction consists of a request command (sent from client to server), and a response result (sent from the server back to the client). This communication happens with formatted blocks of data called `HTTP messages` 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/8345472a-02ea-4a94-a51b-673f42368a93)

***

### `Methods`

HTTP supports several different request commands, called `HTTP methods`. Every HTTP request message has a method. The method tells the server what action to perform (fetch a web page, run a gateway program, delete a file, etc.)
>
> HTTP method - Description
>
> GET - Send named resource from the server to the client.
>
> PUT - Store data from client into a named server resource.
>
> DELETE - Delete the named resource from a server.
>
> POST - Send client data into a server gateway application.
>
> HEAD - Send just the HTTP headers from the response for the named resource.

***

### `Status Codes`

Every HTTP response message comes back with a status code. The status code is a three-digit numeric code that tells the client if the request succeeded, or if other actions are required.
>
> HTTP status code - Description
> 
> 200 - OK. Document returned correctly
>
> 302 - Redirect. Go someplace else to get the resource.
>
> 404 - Not Found. Can’t find this resource.


HTTP also sends an explanatory textual “reason phrase” with each numeric status code. The textual phrase is included only for descriptive purposes; the numeric code is used for all processing.

The following status codes and reason phrases are treated identically by HTTP software:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/2a3a2f0e-623c-4768-9d5a-e705c214cc17)

***

### `Web Pages Can Consist of Multiple Objects`

An application often issues multiple HTTP transactions to accomplish a task. 

For example, a web browser issues a cascade of HTTP transactions to fetch and display a graphics-rich web page. The browser performs one transaction to fetch the HTML “skeleton” that describes the page layout, then issues additional HTTP transactions for each embedded image, graphics pane, Java applet, etc. These embedded resources might even reside on different servers.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/c615404e-dfe8-4932-8f0a-fe213305b937)

Thus, a “web page” often is a collection of resources, not a single resource.

***

### `Messages`

The structure of HTTP request and response messages. We’ll study HTTP messages in exquisite detail in [Chapter 3](https://learning-oreilly-com.cobalt.champlain.edu/library/view/http-the-definitive/1565925092/ch03.html).

HTTP messages are simple, line-oriented sequences of characters. Because they are plain text, not binary, they are easy for humans to read and write.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/ee480de5-bbf5-4269-a917-c48a8db9552f)

HTTP messages sent from web clients to web servers are called `request messages`. Messages from servers to clients are called `response messages`. There are no other kinds of HTTP messages. The formats of HTTP request and response messages are very similar.

HTTP messages consist of three parts:
>
> Start line
> * The first line of the message is the start line, indicating what to do for a request or what happened for a response.
>
> Header Fields 
> * Zero or more header fields follow the start line. Each header field consists of a name and a value, separated by a colon (:) for easy parsing. The headers end with a blank line. Adding a header field is as easy as adding another line.
>
> Body
> * After the blank line is an optional message body containing any kind of data. Request bodies carry data to the web server; response bodies carry data back to the client. Unlike the start lines and headers, which are textual and structured, the body can contain arbitrary binary data (e.g., images, videos, audio tracks, software applications). Of course, the body can also contain text.

***

### `Simple Message Example`

The photo below shows the HTTP messages that might be sent as part of a simple transaction. The browser requests the resource http://www.joes-hardware.com/tools.html

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/70085c4d-0854-4961-91d5-a406eaba7e5d)

the browser sends an HTTP request message. The request has a GET method in the start line, and the local resource is /tools.html. The request indicates it is speaking Version 1.0 of the HTTP protocol. The request message has no body, because no request data is needed to GET a simple document from a server.

The server sends back an HTTP response message. The response contains the HTTP version number (HTTP/1.0), a success status code (200), a descriptive reason phrase (OK), and a block of response header fields, all followed by the response body containing the requested document. The response body length is noted in the Content-Length header, and the document’s MIME type is noted in the Content-Type header.

***

### `Connections`

Now that we’ve sketched what HTTP’s messages look like, let’s talk for a moment about how messages move from place to place, across Transmission Control Protocol (TCP) connections.

***

### `TCP/IP`

`HTTP is an application layer protocol.`  HTTP doesn’t worry about the nitty-gritty details of network communication; instead, it leaves the details of networking to `TCP/IP`, the popular reliable Internet transport protocol.

TCP provides:
>
> Error-free data transportation
>
> In-order delivery (data will always arrive in the order in which it was sent)
>
> Unsegmented data stream (can dribble out data in any size at any time)

The Internet itself is based on TCP/IP, a popular layered set of packet-switched network protocols spoken by computers and network devices.

TCP/IP hides the peculiarities and foibles of individual networks and hardware, letting computers and networks of any type talk together reliably.

Once a TCP connection is established, messages exchanged between the client and server computers will never be lost, damaged, or received out of order.

In networking terms, the HTTP protocol is `layered` over TCP. HTTP uses TCP to transport its message data. Likewise, TCP is layered over IP

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fe3f5218-e1a5-41b8-847c-8264db916f34)

***

### `Connections, IP Addresses, and Port Numbers`


Before an HTTP client can send a message to a server, it needs to establish a TCP/IP connection between the client and server using `Internet protocol (IP) addresses and port numbers.`

Setting up a TCP connection is sort of like calling someone at a corporate office. First, you dial the company’s phone number. This gets you to the right organization. Then, you dial the specific extension of the person you’re trying to reach.

In TCP, you need the IP address of the server computer and the TCP port number associated with the specific software program running on the server.

But how do you get the IP address and port number of the HTTP server in the first place? We mentioned before that URLs are the addresses for resources, so naturally enough they can provide us with the IP address for the machine that has the resource. Let’s take a look at a few URLs:
>
> http://207.200.83.29:80/index.html
> * The first URL has the machine’s IP address, “207.200.83.29”, and port number, “80”.
>
> http://www.netscape.com:80/index.html
> * The second URL doesn’t have a numeric IP address; it has a textual domain name, or hostname (“www.netscape.com”). The hostname is just a human-friendly alias for an IP address. Hostnames can easily be converted into IP addresses through a facility called the Domain Name Service (DNS)
>
> http://www.netscape.com/index.html
> * The final URL has no port number. When the port number is missing from an HTTP URL, you can assume the default value of port 80.

With the IP address and port number, a client can easily communicate via TCP/IP.

The photo below shows how a browser uses HTTP to display a simple HTML resource that resides on a distant server.

But first, here are the steps: 

(a)
The browser extracts the server’s hostname from the URL.

(b)
The browser converts the server’s hostname into the server’s IP address.

(c)
The browser extracts the port number (if any) from the URL.

(d)
The browser establishes a TCP connection with the web server.

(e)
The browser sends an HTTP request message to the server.

(f)
The server sends an HTTP response back to the browser.

(g)
The connection is closed, and the browser displays the document.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/faef7ce9-b554-48e0-b086-e5a9520eb23f)

***

### `A Real Example Using Telnet`

Because HTTP uses TCP/IP, and is text-based, as opposed to using some obscure binary format, it is simple to talk directly to a web server.

The `Telnet utility` connects your keyboard to a destination TCP port and connects the TCP port output back to your display screen. Telnet is commonly used for remote terminal sessions, but it can generally connect to any TCP server, including HTTP servers.

You can use the Telnet utility to talk directly to web servers. Telnet lets you open a TCP connection to a port on a machine and type characters directly into the port. The web server treats you as a web client, and any data sent back on the TCP connection is displayed onscreen.

Let’s use Telnet to interact with a real web server. We will use Telnet to fetch the document pointed to by the URL [http://www.joes-hardware.com:80/tools.html](http://www.joes-hardware.com/tools.html)

Let’s review what should happen:
>
> First, we need to look up the IP address of www.joes-hardware.com and open a TCP connection to port 80 on that machine. Telnet does this legwork for us.
>
> Once the TCP connection is open, we need to type in the HTTP request.
>
> When the request is complete (indicated by a blank line), the server should send back the content in an HTTP response and close the connection.

% telnet www.joes-hardware.com 80
Trying 161.58.228.45...
Connected to joes-hardware.com.
Escape character is '^]'.
GET /tools.html HTTP/1.1
                     Host: www.joes-hardware.com

HTTP/1.1 200 OK
Date: Sun, 01 Oct 2000 23:25:17 GMT
Server: Apache/1.3.11 BSafe-SSL/1.38 (Unix) FrontPage/4.0.4.3
Last-Modified: Tue, 04 Jul 2000 09:46:21 GMT
ETag: "373979-193-3961b26d"
Accept-Ranges: bytes
Content-Length: 403
Connection: close
Content-Type: text/html

<HTML>
<HEAD><TITLE>Joe's Tools</TITLE></HEAD>
<BODY>
<H1>Tools Page</H1>
<H2>Hammers</H2>
<P>Joe's Hardware Online has the largest selection of hammers on the earth.</P>
<H2><A NAME=drills></A>Drills</H2>
<P>Joe's Hardware has a complete line of cordless and corded drills, as well as the latest 
in plutonium-powered atomic drills, for those big around the house jobs.</P> ...
</BODY>
</HTML>
Connection closed by foreign host.

***

### `Protocol Versions`

There are several versions of the HTTP protocol in use today. HTTP applications need to work hard to robustly handle different variations of the HTTP protocol. The versions in use are:

HTTP/0.9
>
> The 1991 prototype version of HTTP is known as HTTP/0.9. This protocol contains many serious design flaws and should be used only to interoperate with legacy clients. HTTP/0.9 supports only the GET method, and it does not support MIME typing of multimedia content, HTTP headers, or version numbers. HTTP/0.9 was originally defined to fetch simple HTML objects. It was soon replaced with HTTP/1.0.

HTTP/1.0
> 1.0 was the first version of HTTP that was widely deployed. HTTP/1.0 added version numbers, HTTP headers, additional methods, and multimedia object handling. HTTP/1.0 made it practical to support graphically appealing web pages and interactive forms, which helped promote the wide-scale adoption of the World Wide Web. This specification was never well specified. It represented a collection of best practices in a time of rapid commercial and academic evolution of the protocol.

HTTP/1.0+
> HTTP/1.1 focused on correcting architectural flaws in the design of HTTP, specifying semantics, introducing significant performance optimizations, and removing mis-features. HTTP/1.1 also included support for the more sophisticated web applications and deployments that were under way in the late 1990s. HTTP/1.1 is the current version of HTTP.

HTTP-NG (a.k.a. HTTP/2.0)
> HTTP-NG is a prototype proposal for an architectural successor to HTTP/1.1 that focuses on significant performance optimizations and a more powerful framework for remote execution of server logic. The HTTP-NG research effort concluded in 1998, and at the time of this writing, there are no plans to advance this proposal as a replacement for HTTP/1.1. See [Chapter 10](https://learning-oreilly-com.cobalt.champlain.edu/library/view/http-the-definitive/1565925092/ch10.html) for more information.

### `Architectural Components of the Web`

In this overview chapter, we’ve focused on how two web applications (web browsers and web servers) send messages back and forth to implement basic transactions. There are many other web applications that you interact with on the Internet. In this section, we’ll outline several other important applications, including:

Proxies
>
> HTTP intermediaries that sit between clients and servers

Caches
> 
> HTTP storehouses that keep copies of popular web pages close to clients

Gateways
> 
> Special web servers that connect to other applications

Tunnels
> 
> Special proxies that blindly forward HTTP communications

Agents
>
> Semi-intelligent web clients that make automated HTTP requests

***

### `Proxies`

Important building blocks for web security, application integration, and performance optimization.

proxy sits between a client and a server, receiving all of the client’s HTTP requests and relaying the requests to the server (perhaps after modifying the requests). These applications act as a proxy for the user, accessing the server on the user’s behalf.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b16fe9a9-122a-4c0e-b1f6-d574822381e6)

Proxies are often used for security, acting as trusted intermediaries through which all web traffic flows. Proxies can also filter requests and responses; for example, to detect application viruses in corporate downloads or to filter adult content away from elementary-school students.

***

### `Caches`

A web cache or caching proxy is a special type of HTTP proxy server that keeps copies of popular documents that pass through the proxy. The next client requesting the same document can be served from the cache’s personal copy

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/993d92c7-4414-4c2b-b6f4-016fd12820c5)

A client may be able to download a document much more quickly from a nearby cache than from a distant web server. HTTP defines many facilities to make caching more effective and to regulate the freshness and privacy of cached content.

***

### `Gateways`

Gateways are special servers that act as intermediaries for other servers. They are often used to convert HTTP traffic to another protocol.

A gateway always receives requests as if it was the origin server for the resource. The client may not be aware it is communicating with a gateway.

For example, an HTTP/FTP gateway receives requests for FTP (File Transfer Protocol) URIs via HTTP requests but fetches the documents using the FTP protocol. The resulting document is packed into an HTTP message and sent to the client.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/56a93f7c-a787-44d8-91fc-f2220e49a73d)

***

### `Tunnels`

Tunnels are HTTP applications that, after setup, blindly relay raw data between two connections. HTTP tunnels are often used to transport non-HTTP data over one or more HTTP connections, without looking at the data.

One popular use of HTTP tunnels is to carry encrypted `Secure Sockets Layer (SSL)` traffic through an HTTP connection, allowing SSL traffic through corporate firewalls that permit only web traffic.

An HTTP/SSL tunnel receives an HTTP request to establish an outgoing connection to a destination address and port, then proceeds to tunnel the encrypted SSL traffic over the HTTP channel so that it can be blindly relayed to the destination server.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3cbed0b1-6963-4b53-8d86-ed386da7079c)

***

### `Agents`

User agents (or just agents) are client programs that make HTTP requests on the user’s behalf. Any application that issues web requests is an HTTP agent. 

So far, we’ve talked about only one kind of HTTP agent: web browsers. But there are many other kinds of user agents.

For example, there are machine-automated user agents that autonomously wander the Web, issuing HTTP transactions and fetching content, without human supervision. These automated agents often have colorful names, such as “spiders” or “web robots”

Spiders wander the Web to build useful archives of web content, such as a search engine’s database or a product catalog for a comparison-shopping robot.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3eaddc58-7725-48b6-97e6-64f6ec2736f3)


