**_jtr-helper.py is just being developed and has a long way to go._**

https://github.com/awillard1/Pen-Test-Tools/blob/master/python/jtr-helper.py

While there are many things I love about hashcat, I use JTR a lot.

When I crack with hashcat, I constantly run jtr from the cracked passwords with rules in jtr to crack more. The one thing that would drive me crazy is that I couldn't remember all the rules I created in john-local.conf or some of the obscure rule names in john.conf

If you write your own rules, copy jtr rules off the internet or create your own rules from pack-master rulegen.py, ensure they are in a john-local.conf file so they don't get destroyed when you update your version of jtr. I use the jumbo version of jtr and a python3 version of rulegen.py.

I wrote jtr-helper.py to implement things that I wish jtr did. The python script allows you to pick your rules by number to run.
* The * does all the rules
* 10 would load the rule associated to the index of the list 
* 12,24,43 would send those rules to be processed by jtr

It also allows you to use more than 1 wordlist with the "-r r" parameter passed.

The implementation of -r r  of the script allows the recursive nature that is seen in hashcat. This means we can load john in a loop for multiple wordlists. It also allows us to specify rules to run.

I love hashcat. I enjoy that I can specify as many rules as I need in combination. However, even though jtr can't do the rules in combination, the script allows you to queue more attempts without having to watch the terminal or use a bash script. I used to use a loop in bash to go through wordlists.

I use windows subsystem linux all the time and use ubuntu and kali. This allows me to develop things on windows and then easily copy to linux. I can refer to the d drive on it with /mnt/d. This has been useful because I can crack with the GPU on windows with hashcat6 and use the CPU with jtr. I use jtr usually with --fork:10 or --fork 16 on the system I use.

Here are somethings that I find useful (I use some of the scripts in the repo to process things in the following):
In the file "scripts/sh/jtrpot.sh"

`python3 /mnt/d/data/scripts/python/pot.py -f /home/awillard/src/john/run/john.pot -o /mnt/d/data/wordlists/pot.lst; cat /mnt/d/data/wordlists/pot.lst | sort | uniq > /mnt/d/data/wordlists/pot2.lst; rm /mnt/d/data/wordlists/pot.lst`

In the file "scripts/sh/hc.sh" (I do the following because I have two different versions of hashcat on this machine that have been used to crack different files)

`python3 /mnt/d/data/scripts/python/pot.py -f /mnt/d/data/hashcat/hashcat.potfile -o /mnt/d/data/wordlists/hcpot.lst; cat /mnt/d/data/wordlists/hcpot.lst | sort | uniq > /mnt/d/data/wordlists/hcpot2.lst; rm  /mnt/d/data/wordlists/hcpot.lst; python3 /mnt/d/data/scripts/python/pot.py -f /mnt/d/data/hashcat6/hashcat.potfile -o /mnt/d/data/wordlists/hc6pot.lst; cat /mnt/d/data/wordlists/hc6pot.lst | sort | uniq > /mnt/d/data/wordlists/hc6pot2.lst; rm  /mnt/d/data/wordlists/hc6pot.lst`

