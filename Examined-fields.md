
Not all the available log fields *(expecially for Apache2 and Nginx)* are taken into consideration.

The only **considered fields** are:

* [Date](#date) and [Time](#time)
* Request stuff: [Protocol](#protocol), [Method](#method), [URI](#uri) and [Query](#query)
* Server stuff: [Bytes received](#bytes-received), [Bytes sent](#bytes-sent) and [Time taken](#time-taken)
* Client stuff: [User-agent](#user-agent), [IP address](#ip-address), [Cookie](#cookie) and [Referrer site](#referrer)

<br/><br/>

### Date

The date on which the activity occurred

<br/>

### Time

Time the request was received

<br/>

### Protocol

The request's protocol

<br/>

### Method

The request's method

<br/>

### URI

The URI path requested, not including any query string

<br/>

### Query

The query string (if any)

<br/>

### Bytes received

The number of bytes received

<br/>

### Bytes sent

The number of bytes sent

<br/>

### Time taken

The time taken to serve the request

<br/>

### User-agent

Web-browser or bot identification string

<br/>

### IP address

The IP address of the client that made the request

<br/>

### Cookie

The content of the cookie (if any)

<br/>

### Referrer

The site which provided a link to the current site

<br/>
