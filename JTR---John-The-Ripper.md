# Hail Mary example...

```
./src/john/run/john hashes/*  --fork:16 --format=nt --prince wordlists/english.txt --prince-case-permute --prince-elem-cnt-min=1 --min-length:10 --rules:up --rules-stack:mega1,dup
```

**_jtr-helper.py is just being developed and has a long way to go._**

# jtr-helper.py 

https://github.com/awillard1/Pen-Test-Tools/blob/master/python/jtr-helper.py

Video of the -r usage

https://github.com/awillard1/Pen-Test-Tools/blob/master/python/documentation/helpexport.mp4?raw=true


While there are many things I love about hashcat, I use JTR a lot.

When I crack with hashcat, I constantly run jtr from the cracked passwords with rules in jtr to crack more. The one thing that would drive me crazy is that I couldn't remember all the rules I created in john-local.conf or some of the obscure rule names in john.conf

If you write your own rules, copy jtr rules off the internet or create your own rules from pack-master rulegen.py, ensure they are in a john-local.conf file so they don't get destroyed when you update your version of jtr. I use the jumbo version of jtr and a python3 version of rulegen.py.

I wrote jtr-helper.py to implement things that I wish jtr did. The python script allows you to pick your rules by number to run.
* The * does all the rules
* 10 would load the rule associated to the index of the list 
* 12,24,43 would send those rules to be processed by jtr

It also allows you to use more than 1 wordlist with the "-r" parameter passed.

The implementation of -r of the script allows the recursive nature that is seen in hashcat. This means we can load john in a loop for multiple wordlists.

I use windows subsystem linux with ubuntu and kali. This allows me to develop things on windows and then easily copy to linux. I can refer to the d drive on windows with /mnt/d. This has been useful because I can crack with the GPU on windows with hashcat6 and use the CPU with jtr. I use jtr usually with --fork:10 or --fork 16 on the system I use.

# JTR Rules

https://github.com/awillard1/Pen-Test-Tools/tree/master/jtr

Here is an example of a version of john-local.conf and hashcat rules. Some hashcat rules had to be removed for them to work with jtr.