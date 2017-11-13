## Password encryption
The password is encrypted using the aes-rijndael-128 in ECB
initialize the AES using the CHALLENGE response header from the first /auth as key then encrypt the password using the apropreate method.

the password needs to be padded to the lenth of the block used for the encription in the case of rijndeal-128, 16 bytes
> password + (16 - len(password) % 16) * '\0'

## HTTP
The REQUEST HEADERS for all requests
```
__UA = {
                'Host': 'api.iptv.bulsat.com',
                'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36',
                'Accept':'*/*',
                'Accept-Language': 'bg-BG,bg;q=0.8,en;q=0.6',
                'Accept-Encoding': 'gzip, deflate, br',
                'Referer': 'https://test.iptv.bulsat.com/iptv-login.php',
                'Origin': 'https://test.iptv.bulsat.com',
                'Connection': 'keep-alive',
                }
```
First /auth used to get valid CHALLENGE and SSBULSATAPI
Request
```
HTTP/1.1 POST https://api.iptv.bulsat.com/auth
Connection: keep-alive
Accept-Encoding: gzip, deflate, br
Accept: */*
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36
Origin: https://test.iptv.bulsat.com
Host: api.iptv.bulsat.com
Accept-Language: bg-BG,bg;q=0.8,en;q=0.6
Referer: https://test.iptv.bulsat.com/iptv-login.php
Content-Length: 0
```
Response
```
HTTP/1.1 200
Server: nginx
Date: Thu, 02 Nov 2017 16:43:42 GMT
Content-Type: application/json; charset=utf-8
Transfer-Encoding: chunked
Connection: keep-alive
Keep-Alive: timeout=5
Vary: Accept-Encoding
Set-Cookie: SSBULSATAPI=f362769be57a174e9cc5a54c0a8d8dbe; path=/
SSBULSATAPI: f362769be57a174e9cc5a54c0a8d8dbe
Logged: false
CHALLENGE: ed65c0b43058d4a6a9cd38562f20c6ab
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,SSBULSATAPI,STBDEVEL,STB_SERIAL,DEMODEVS,STBSERIAL
Access-Control-Expose-Headers: CHALLENGE,SSBULSATAPI,Logged,STBDEVEL,STB_SERIAL,DEMODEVS,STBSERIAL
Content-Encoding: gzip
                                            
{"Logged":"false"}
```             

Second /auth is used to send login parameters
Request
```
HTTP/1.1 POST https://api.iptv.bulsat.com/auth
Connection: keep-alive
Accept-Encoding: gzip, deflate, br
Accept: */*
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36
SSBULSATAPI: f362769be57a174e9cc5a54c0a8d8dbe
Origin: https://test.iptv.bulsat.com
Host: api.iptv.bulsat.com
Accept-Language: bg-BG,bg;q=0.8,en;q=0.6
Referer: https://test.iptv.bulsat.com/iptv-login.php
Cookie: SSBULSATAPI=f362769be57a174e9cc5a54c0a8d8dbe
Content-Length: 213
Content-Type: application/x-www-form-urlencoded
                                            
device_name=pcweb&os_version=pcweb&user={USERNAME}&pass={ENC_PASS}&os_type=pcweb&app_version=0.01&device_id=pcweb   
```         
Response
```
HTTP/1.1 200
Server: nginx
Date: Thu, 02 Nov 2017 16:43:42 GMT
Content-Type: application/json; charset=utf-8
Transfer-Encoding: chunked
Connection: keep-alive
Keep-Alive: timeout=5
Vary: Accept-Encoding
Set-Cookie: SSBULSATAPI=f362769be57a174e9cc5a54c0a8d8dbe; path=/
SSBULSATAPI: f362769be57a174e9cc5a54c0a8d8dbe
Logged: true
CHALLENGE: 04ea2647ab2ec88094a20c4f4b6fbbd5
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,SSBULSATAPI,STBDEVEL,STB_SERIAL,DEMODEVS,STBSERIAL
Access-Control-Expose-Headers: CHALLENGE,SSBULSATAPI,Logged,STBDEVEL,STB_SERIAL,DEMODEVS,STBSERIAL
Content-Encoding: gzip
                                            
{"Logged":"true"}
```