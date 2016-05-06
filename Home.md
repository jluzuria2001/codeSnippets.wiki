Welcome to the codeSnippets wiki!

# Share your Public Key with the other well-know computers

1. Generate it

```shell
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

2. to see the RSA key

```shell
$ ls -l ~/.ssh
```

```shell
$ ssh-add -l
4096 SHA256:7/vuTHmRkcJpFQF2u7cY8tQQuFP0QVvNZAcywmjcNlY your_email@example.com (RSA)
```

```shell
$ eval `ssh-agent -s`
$ ssh-add
```


3. Share it

```shell
$ cat ~/.ssh/id_rsa.pub | ssh user@host 'cat >> ~/.ssh/authorized_keys'
# on RPi1
cat ~/.ssh/id_rsa.pub | ssh pi@192.168.1.48 'cat >> ~/.ssh/authorized_keys'
#on RPi2
cat ~/.ssh/id_rsa.pub | ssh pi@192.168.1.41 'cat >> ~/.ssh/authorized_keys'
```
