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
Working in a distrubuted environment can be difficult. One of the main issues is that using live share, you can actually work on one living project with your team, but sharing the dev-server does turn out to be a problem. To work around this you can use my server to build a "tunnel" from the Teamlead's machine to your own. This will feel just like developing on your local machine. In the example below you can access the remote dev-server via http://localhost:3000

Host (the one with the devserver running):
```ShellScript
ssh -4 -R3000:127.0.0.1:3000 ssh-tunnel@suntzu.hktr.de
```
Client (the one joining with LiveShare):
```ShellScript
ssh -4 -L3000:127.0.0.1:3000 ssh-tunnel@suntzu.hktr.de
```

## GIT workflow for a shared master branch
This workflow makes sense if using feature branches is too much overhead.
### To get changes
```ShellScript
git stash     # save all local changes to a stash
git pull      # get changes from github
git stash pop # apply local changes again
```
### To push changes
just use the normal workflow:
```ShellScript
git add src
git commit -m "message"
git push
```