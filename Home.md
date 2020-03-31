# MERN boilerplate docs
* [REACT API](react_api)
* REST API
* DATABASE
## Setting up the DNS redirect (bing.com)

It is possible to redirect a certain website to localhost. On Linux and similar systems you just need to edit one file: /etc/hosts

```ShellScript
$ sudo su
# echo 127.0.0.1 bing.com >> /etc/hosts`
# ping bing.com`
PING bing.com (127.0.0.1) 56(84) bytes of data.`
64 bytes from pnx (127.0.0.1): icmp_seq=1 ttl=64 time=0.037 ms`
... [ctrl-c]
```

It is also possible to use `sudo nano /etc/hosts` and add the line `127.0.0.1 bing.com` manually at the end.

In order to use this with your react application you need to start the dev-server with:

`HOST=bing.com npm run devel`

After that go to [fake bing.com](http://bing.com:3000/)

## Example for sharing devserver on port 3000:
Host (the one with the devserver running):
```ShellScript
ssh -4 -R3000:127.0.0.1:3000 ssh-tunnel@suntzu.hktr.de
```
Client (the one joining with LiveShare):
```ShellScript
ssh -4 -L3000:127.0.0.1:3000 ssh-tunnel@suntzu.hktr.de
```
