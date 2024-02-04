# HTTP Status Code

## Here, you are going to purposely "mess up" to trigger HTTP status messages!

### 1. Review the HTTP Response Status Codes at [https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.htmlLinks to an external site.](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)

### Types of HTTP Status Codes 
* All 100s - 10.1 Informational 1xx
* All 200s - 10.2 Successful 2xx
* All 300s - 10.3 Redirection 3xx
* All 400s - 10.4 Client Error 4xx
* All 500s - 10.5 Server Error 5xx

### 2. Using earlier CLI tools, connect to a HTTP server and format your request in a way to trigger a 404 error.  Post the syntax you used or a screenshot of the exchange.
* 404 Not Found: The server has not found anything matching the Request-URI. No indication is given of whether the condition is temporary or permanent. The 410 (Gone) status code SHOULD be used if the server knows, through some internally configurable mechanism, that an old resource is permanently unavailable and has no forwarding address. This status code is commonly used when the server does not wish to reveal exactly why the request has been refused, or when no other response is applicable.

* I removed a portion of the URL to generate a 404 Error 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/f9514637-d2fc-4431-90f0-84455e87954d)


### 3. Using earlier CLI tools, connect to a HTTP server and format your request in a way to trigger a 400 error.  Post the syntax you used or a screenshot of the exchange.
* 400 Bad Request: The request could not be understood by the server due to malformed syntax. The client SHOULD NOT repeat the request without modifications.

* Incorrect Use of Special Characters is used to generate a bad request, such as adding a % 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/921bc6b5-9511-443a-bc76-f8c945f6a6db)

### 4. Use a browser and connect to 192.168.4.242 on port 8090. You should see a login prompt. Then using earlier CLI tools, connect to 192.168.4.242 on on port 8090. You should be able to generate a 401 error.  Post the syntax you used or a screenshot of the exchange.
* 401 Unauthorized: The request requires user authentication. The response MUST include a WWW-Authenticate header field (section 14.47) containing a challenge applicable to the requested resource. The client MAY repeat the request with a suitable Authorization header field (section 14.8). If the request already included Authorization credentials, then the 401 response indicates that authorization has been refused for those credentials. If the 401 response contains the same challenge as the prior response, and the user agent has already attempted authentication at least once, then the user SHOULD be presented the entity that was given in the response, since that entity might include relevant diagnostic information. HTTP access authentication is explained in "HTTP Authentication: Basic and Digest Access Authentication" [43].

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/3b3308f0-602a-456f-914a-417a94e03129)

### 5. Using earlier CLI tools, connect to 192.168.4.243  and request the file /private/file.html. You should receive a 403 error.  Post the syntax you used or a screenshot of the exchange.
* 403 Forbidden: The server understood the request, but is refusing to fulfill it. Authorization will not help and the request SHOULD NOT be repeated. If the request method was not HEAD and the server wishes to make public why the request has not been fulfilled, it SHOULD describe the reason for the refusal in the entity. If the server does not wish to make this information available to the client, the status code 404 (Not Found) can be used instead.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4573a9ea-28b2-43ea-87e6-a53858e72211)


