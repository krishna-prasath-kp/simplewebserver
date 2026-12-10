# EX01 Developing a Simple Webserver

Date : 30/09/2026

Name: Krishna Prasath

Register Number: 26017238

Department : Information Technology

## AIM:
To develop a simple webserver to serve html pages and display the list of protocols in TCP/IP Protocol Suite.

## DESIGN STEPS:
1. Import HTTPServer and BaseHTTPRequestHandler from http.server.
2. Create the HTML content listing the TCP/IP protocols by layer.
3. Define a handler class that responds to GET requests with the HTML page.
4. Start the server on port 8000.
5. Open 127.0.0.1:8000 in the browser to verify the output.

## PROGRAM:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TCP/IP Protocol Suite</title>
  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f4f6f9;
      margin: 0;
      padding: 40px 20px;
      color: #222;
    }

    h1 {
      text-align: center;
      color: #1c3d6e;
      margin-bottom: 10px;
    }

    .student-info {
      text-align: center;
      font-size: 18px;
      font-weight: bold;
      color: #444;
      margin-bottom: 30px;
    }

    table {
      width: 80%;
      margin: 0 auto;
      border-collapse: collapse;
      background-color: #ffffff;
    }

    th, td {
      border: 1px solid #b0b8c4;
      padding: 10px 14px;
      text-align: left;
      font-size: 16px;
    }

    th {
      background-color: #1c3d6e;
      color: #ffffff;
    }

    tr:nth-child(even) td {
      background-color: #eef1f6;
    }

    td:first-child {
      width: 28%;
    }

    @media (max-width: 700px) {
      table {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <h1>List of Protocols in the TCP/IP Protocol Suite</h1>
  <p class="student-info">Name: Krishna Prasath &nbsp;|&nbsp; Register No: 26017238</p>

  <table>
    <thead>
      <tr>
        <th>Layer</th>
        <th>Protocols</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Application Layer</td>
        <td>HTTP, HTTPS, FTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP, TFTP</td>
      </tr>
      <tr>
        <td>Transport Layer</td>
        <td>TCP, UDP, SCTP</td>
      </tr>
      <tr>
        <td>Internet (Network) Layer</td>
        <td>IP (IPv4, IPv6), ICMP, IGMP, ARP, RARP, IPsec</td>
      </tr>
      <tr>
        <td>Network Access (Link) Layer</td>
        <td>Ethernet, Wi-Fi (802.11), PPP, Frame Relay, ATM</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
```


## OUTPUT:
![Browser output](Screenshot%202026-11-22%20135505.png)
![Terminal output](Screenshot%202026-11-22%20135542.png)

## RESULT:
The program for implementing a simple webserver is executed successfully.
