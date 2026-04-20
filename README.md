**:arrow_right: HTTP Architecture** 

- **Hypertext Transfer Protocol (HTTP) Architecture**
Hypertext Transfer Protocol (HTTP) is the foundational application-layer protocol for communication across the World Wide Web. It operates as a **stateless request–response protocol**, meaning each client request is treated independently, with no inherent memory of prior exchanges. State persistence, when required, is achieved through mechanisms such as cookies or tokens. HTTP typically runs over **TCP/IP**, which is not a single protocol but a suite of protocols (including IP, TCP, and UDP) that collectively enable reliable communication across networks. In practice, the client initiates a request, the server processes it, and a structured response is returned.

<br/>

- **Request/Response Model**
An HTTP transaction consists of well-defined components:
    - **Client Request**  
        - **Request Line**: Specifies the method (e.g., GET, POST), the target resource (URI), and the HTTP version.  
        - **Headers**: Carry metadata such as authentication tokens, cookies, or content negotiation parameters.  
        - **Message Body**: Optional payload, typically used with methods like POST or PUT to transmit data.
    - **Server Response**  
      - **Status Line**: Includes the HTTP version, a numeric status code, and a reason phrase.  
      - **Headers**: Provide metadata such as content type, caching directives, or security policies.  
      - **Message Body**: Contains the requested resource or error details, depending on the outcome.

<br/>

- **Methods (Request Types)**
**Get** requests are far more common than any other type
    - **Get** requests – Retrieve a representation of a resource (safe, cacheable).
    - **Post** requests – Submit data to a resource, often creating something new or triggering server-side changes.
    - **Put** requests – Replace the resource at the given path with the request body.
    - **Delete** requests – Remove the resource identified by the path.
    - **Patch** – Apply partial modifications to a resource

<br/>

- **Status Codes**
Every response from the server includes a HTTP **status code**. HTTP status codes are **three-digit** values that classify and tells the client the **outcome of a request** i.e. whether a request succeeded or not:
    - **1xx Informational** – Request received, continuing process (e.g., 100 Continue).  
    - **2xx Success** – Request successfully processed (e.g., 200 OK, 201 Created).  
    - **3xx Redirection** – Further action required (e.g., 301 Moved Permanently, 304 Not Modified).  
    - **4xx Client Error** – Issue with the client’s request i.e. fault attributable to the **client side** (e.g., 400 Bad Request, 403 Forbidden, 404 Not Found).  
    - **5xx Server Error** – Issue with the server i.e. failure on the **server side** (e.g., 500 Internal Server Error, 503 Service Unavailable).

<br/>

- **Role of Headers**
Headers are critical for both functionality and security. They define how requests and responses are interpreted and controlled. In HTTP/1 they contain a case-insensitive name followed by a colon, then a value (Allow: POST). In HTTP/2 and HTTP/3, headers are transmitted in lowercase and developer tools reflect this.

    - **Request Headers** - Contain metadata about the client or the resource being requested.
        - **User-Agent** – Identifies the client software and operating environment.  
        - **Authorization** – Transmits credentials for access control.  

    - **Response Headers** - Display additional information about the response, such as its location, or the server providing it.
        - **Cache-Control** – Governs caching behavior.  
        - **Security Headers** – such as:  
            - `Strict-Transport-Security` – Enforces HTTPS connections.  
            - `X-Content-Type-Options` – Prevents MIME type sniffing.  
            - `Content-Security-Policy` – Restricts sources of content to mitigate XSS and injection attacks.  

    - **Representation Headers** - Describes the body of the resource such as its MIME type or encoding/compression applied to it.
        - **Content-Type** – Declares the format of the body (e.g., text/html, application/json).

    - **Payload Headers** - Provides representation-independent information about payload data, like content length and the encoding used for transport.
        - **Content-Length** – Specifies payload size in bytes.  
 
<details>
<summary> Show tabulated mapping of each header to its correct category for quick reference </summary>


| **Category**              | **Header**                                                                 | **Purpose**                                                                 |
|----------------------------|----------------------------------------------------------------------------|------------------------------------------------------------------------------|
| **Request Headers**        | `User-Agent`                                                               | Identifies the client software and operating environment.                    |
|                            | `Authorization`                                                            | Transmits credentials for access control.                                    |
| **Response Headers**       | `Cache-Control`                                                            | Governs caching behavior.                                                    |
|                            | **Security Headers** (`Strict-Transport-Security`, `X-Content-Type-Options`, `Content-Security-Policy`) | Mitigate common attack vectors and enforce security policies. |
| **Representation Headers** | `Content-Type`                                                             | Declares the format of the body (e.g., `text/html`, `application/json`).     |
| **Payload Headers**        | `Content-Length`                                                           | Specifies payload size in bytes.                                             |

---

### 📝 Key Notes
- **Security Headers** are technically a subset of *Response Headers*, since they are sent by the server to instruct the client.  
- **Content-Type vs Content-Length:**  
  - `Content-Type` → describes *what* the body is.  
  - `Content-Length` → describes *how much* body data is being sent.  

<!-- Maybe add examples of real-world values for each header like sample User-Agent string or a Cache-Control directive so can see them in action and learn? -->

</details>

<br/>

- **Cookies and Sessions**
Because HTTP is stateless, cookies and sessions provide continuity across multiple requests:
    - **Cookies** – Small data elements stored client-side, transmitted via the `Cookie` header. Servers set them using `Set-Cookie`.  
    - **Sessions** – Servers issue a unique session identifier, often stored in a cookie. On subsequent requests, the client presents this identifier, allowing the server to associate the request with stored state (e.g., authentication, shopping cart contents).  

From a security perspective, cookies and sessions are frequent targets for exploitation (e.g., session hijacking, fixation). Proper safeguards include secure attributes (`HttpOnly`, `Secure`, `SameSite`) and transport-layer protection (TLS).


### HTTP for Cybersecurity Context
HTTP’s stateless design, reliance on headers, and use of cookies for state management make it a frequent attack surface. Understanding its architecture is essential for detecting anomalies, enforcing secure configurations, and mitigating threats such as **man-in-the-middle attacks, header injection, and session hijacking**.
