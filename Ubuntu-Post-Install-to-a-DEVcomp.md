#### From the repos
```
$ sudo apt-get install net-tools 	#(194kb)`
$ sudo apt-get install python3-tk
```

#### Where you have an installer

* chrome (46mb)
* visual studio code (44mb)
* sqlworkbench (23mb)


#### xampp (134mb)

   ```
   $ chmod 755 xampp-linux-*-installer.run
   $ sudo ./xampp-linux-*-installer.run
   $ sudo /opt/lampp/lampp start
   ```


#### GIT

   `$ sudo apt-get install git 	#(4kb)`

Generating a new SSH key 
    
   `$ ssh-keygen -t rsa -b 4096 -C "jlz@my.com"`

1. choose the default values
2. adding it to the ssh-agent
3. start the ssh-agent in the background.
   ``` 
   $ eval "$(ssh-agent -s)"
   Agent pid 59566
   ```

add your SSH private key to the ssh-agent
    
   ```
   $ ssh-add ~/.ssh/id_rsa`
   Identity added: /home/jorge/.ssh/id_rsa (/home/jorge/.ssh/id_rsa)
   ```

add the SSH key to your GitHub account
Copy the SSH key (id_rsa.pub file) to your clipboard.
    
   ```
   $ sudo apt-get install xclip #(17kb)
   $ xclip -sel clip < ~/.ssh/id_rsa.pub
   ```