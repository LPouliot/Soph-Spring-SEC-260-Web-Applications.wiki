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

Web content lives onweb servers. Web servers speak the HTTP protocol, so they are often called HTTP servers. These HTTP servers store the Internet’s data and provide the data when it is requested by HTTP clients.

The clients send HTTP requests to servers, and servers return the requested data in HTTP responses.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/b31e019e-aa90-4dac-a229-9e495bb7b9ab)

Web browsers request HTTP objects from servers and display the objects on your screen.

When you browse to a page, such as “http://www.oreilly.com.cobalt.champlain.edu/index.html,” your browser sends an HTTP request to the server www.oreilly.com

The server tries to find the desired object (in this case, “/index.html”) and, if successful, sends the object to the client in an HTTP response, along with the type of the object, the length of the object, and other information.

***

### Resources

Web servers host web resources. A web resource is the source of web content.

The simplest kind of web resource is a static file on the web server’s filesystem. These files can contain anything: they might be text files, HTML files, Microsoft Word files, Adobe Acrobat files, JPEG image files, AVI movie files, etc.

However, resources don’t have to be static files. Resources can also be software programs that generate content on demand. 

These dynamic content resources can generate content based on your identity, on what information you’ve requested, or on the time of day. They can show you a live image from a camera, or let you trade stocks, search real estate databases, or buy gifts from online stores

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/acfafb19-37c1-42f6-8c02-7ddcd04ba558)

In summary, a resource is any kind of content source. A file containing your company’s sales forecast spreadsheet is a resource. A web gateway to scan your local public library’s shelves is a resource. An Internet search engine is a resource.

***

### Media Types

HTTP carefully tags each object being transported through the Web with a data format label called a MIME type. MIME (Multipurpose Internet Mail Extensions) was originally designed to solve problems encountered in moving messages between different electronic mail systems. MIME worked so well for email that HTTP adopted it to describe and label its own multimedia content.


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

### URIs





