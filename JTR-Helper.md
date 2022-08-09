JTR Helper python script allows you to do more than a simple crack with a rule. It allows you to set the number for --fork, select the rules you want to run by a number representation (could be 0,70,28,11 or if you want to run them all use *) and be recursive for multiple wordlists. This is one feature in Hashcat I use all the time. I primarily use the -hash with `-hash '/mnt/d/data/hashes/*'`, because there are about 150 files in that directory with hashes of all types. 

The latest change was something I wasn't going to include; however, I was really getting annoyed at having to run it over and over. Since JTR and Hashcat are running at the same time, the potfiles are constantly updating. So this allows JTR to grab all the latest cracked passwords and use them in the next rule.

I personally use a bash script that pulls the latest cracked passwords from certain potfiles. So now there is a -s option:

`python3.9 /mnt/d/data/scripts/python/jtr-helper.py -f raw-sha1 -w /mnt/d/data/wordlists/master.lst -hash '/mnt/d/data/hashes/*' -s /home/awillard/scripts/sh/master.sh`

So after each crackpwds in the loop, I run the master.sh script to update master.lst to have the latest cracked passwords from the previously run rule.

Here is a version of the master.sh file which uses the pot.py file in the repository, and a bunch of sort uniq. Probably a better way to do this, but it works. I have several potfiles that are either old, because I no longer have those hashes, but I want the cracked password in the list or they are from different password cracking software (JtR, Hashcat).

`python3 /mnt/d/data/scripts/python/pot.py -f /mnt/d/data/hashcat-6.2.4/hashcat.potfile -o /mnt/d/data/wordlists/hc6pot1.lst; cat /mnt/d/data/wordlists/hc6pot1.lst | sort | uniq > /mnt/d/data/wordlists/hc6pot3.lst; rm  /mnt/d/data/wordlists/hc6pot1.lst; python3 /mnt/d/data/scripts/python/pot.py -f /mnt/d/data/hashcat/hashcat.potfile -o /mnt/d/data/wordlists/hcpot.lst; cat /mnt/d/data/wordlists/hcpot.lst | sort | uniq > /mnt/d/data/wordlists/hcpot2.lst; rm  /mnt/d/data/wordlists/hcpot.lst; python3 /mnt/d/data/scripts/python/pot.py -f /mnt/d/data/hashcat6/hashcat.potfile -o /mnt/d/data/wordlists/hc6pot.lst; cat /mnt/d/data/wordlists/hc6pot.lst | sort | uniq > /mnt/d/data/wordlists/hc6pot2.lst; rm  /mnt/d/data/wordlists/hc6pot.lst; python3 /mnt/d/data/scripts/python/pot.py -f /home/awillard/src/john/run/john.pot -o /mnt/d/data/wordlists/pot.lst; cat /mnt/d/data/wordlists/pot.lst | sort | uniq > /mnt/d/data/wordlists/pot2.lst; rm /mnt/d/data/wordlists/pot.lst; cat /mnt/d/data/wordlists/hc6pot3.lst /mnt/d/data/wordlists/hc6pot2.lst /mnt/d/data/wordlists/hcpot2.lst /mnt/d/data/wordlists/pot2.lst | sort | uniq > /mnt/d/data/wordlists/master.lst`

The recursive usage:

`python3.9 /mnt/d/data/scripts/python/jtr-helper.py -f raw-sha1 -w '/mnt/d/data/wordlists/*' -hash '/mnt/d/data/hashes/*' -s /home/awillard/scripts/sh/master.sh -r`
