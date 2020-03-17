# MERN boilerplate docs
* [REACT API](react_api)
* REST API
* DATABASE
## Setting up the DNS redirect (bing.com)

It is possible to redirect a certain website to localhost. On Linux and similar systems you just need to edit one file: /etc/hosts

`ShellScript
$ sudo su
# echo 127.0.0.1 bing.com >> /etc/hosts
# ping bing.com
PING bing.com (127.0.0.1) 56(84) bytes of data.
64 bytes from pnx (127.0.0.1): icmp_seq=1 ttl=64 time=0.037 ms
... [ctrl-c]
`