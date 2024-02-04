# TLS Assignment

## TLS (the current replacement for SSL) is the encryption methodology used by HTTPS.

## Review the following diagram of the TLS Handshake:

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/477ba940-044a-4a5e-92ee-c60e3c65db73)

## Use Wireshark to capture a HTTPS session - make sure to start the capture before you load the page.

* Used the Link to Champlain Collge but refreshed it to say HTTP://chmaplin.edu

### Identify the packets that make up the TLS negotiation and certificate exchange

**Submit Screenshot(s) of capture**

* Look for version 2 when looking for the certificate because version 3 hides the certificate.

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/bcb19cca-ffdf-4269-a688-1d21df225c8e)

* This is the packet  that holds the certificate information

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/7e5d61a4-c069-4feb-8276-74b0fd571812)

* This is in the Transport Layer Security section of the packet 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/fdd531d5-9873-4cbb-a23c-6462a011d29c)

### What details can you find in the server certificate, such as:

### `validity date`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/4a4bef1a-5806-47c6-8571-72467da71d61)


### `certificate authority (issuer)`

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/e8c2ab82-c737-4065-9d0d-efa25cad9be6)

### `public key`

* The public key was very long 

![image](https://github.com/LPouliot/Sophomore-Spring-SEC-260-01-Web-Applications/assets/113251856/944f7182-52de-412f-8aa4-e27b3f6c3260)

### `Submit  Server Certificate packet details in Wireshark`
