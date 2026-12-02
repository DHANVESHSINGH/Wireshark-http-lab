# Wireshark - HTTP Password Capture Lab

Target: http://testaspnet.vulnweb.com/login.aspx
Tool: Wireshark

## Steps
1. Started Wireshark capture on Wi-Fi
2. Logged in with test singh / test@123
3. Applied filter: http contains tbPassword
4. Found Packet 15150 - POST /login.aspx
5. Expanded HTML Form URL Encoded

## Result
tbUsername = test singh
tbPassword = test@123

## Proof
![Packet List](1-packet-list.png)
![Password Found](2-password-found.png)

## Conclusion
HTTP is insecure because data is in plain text. Always use HTTPS.
