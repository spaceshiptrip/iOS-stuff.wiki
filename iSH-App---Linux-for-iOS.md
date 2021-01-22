Download iSH app then check out:

```
cat /etc/apk/repositories
```
 
Added:
```
http://dl-cdn.alpinelinux.org/alpine/v3.12/main http://dl-cdn.alpinelinux.org/alpine/v3.12/community 
```

Basically, I switched the repos' URLs back to default and it worked fine. However, this isn't an "official solution" - maybe I didn't see a better way to fix it.

there is a new link though:
```
http://dl-cdn.alpinelinux.org/alpine/v3.9/community/
```

Can add others?

```
http://dl-cdn.alpinelinux.org/alpine/v3.9/main/
http://dl-cdn.alpinelinux.org/alpine/v3.9/releases/
```

Not sure have to read up on the repo list meaning.


----

Tools to download:

```
apk update
apk upgrade

apk add busybox-extras

apk add nodejs
apk add npm

apk add git
apk add python3
```


### Installing Docker

https://docs.genesys.com/Documentation/System/latest/DDG/InstallationofDockeronAlpineLinux

