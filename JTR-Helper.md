JTR Helper python script allows you to do more than a simple crack with a rule. It allows you to set the number for --fork, select the rules you want to run by a number representation (could be 0,70,28,11 or if you want to run them all use *) and be recursive for multiple wordlists. This is one feature in Hashcat I use all the time. I primarily use the -hash with `-hash '/mnt/d/data/hashes/*'`, because there are about 150 files in that directory with hashes of all types. 

The latest change was something I wasn't going to include; however, I was really getting annoyed at having to run it over and over. Since JTR and Hashcat are running at the same time, the potfiles are constantly updating. So this allows JTR to grab all the latest cracked passwords and use them in the next rule.

Now there is a -s option:

`python3.9 /mnt/d/data/scripts/python/jtr-helper.py -f raw-sha1 -w /mnt/d/data/wordlists/master.lst -hash '/mnt/d/data/hashes/*' -s`

So after each crackpwds in the loop, we are using the potpy.py script to update master.lst to have the latest cracked passwords from the previously run rules in John the Ripper and will also update the master.lst if hashcat cracked additional passwords while jtr was running.

The recursive usage:

`python3.9 /mnt/d/data/scripts/python/jtr-helper.py -f raw-sha1 -w '/mnt/d/data/wordlists/*' -hash '/mnt/d/data/hashes/*' -s -r`

There are still code changes to be made to ensure files exists; however, it does function at this time as long as the settings are correct. You need to make changes in both jtr-helper.py and potpy.py for your environment.

This is an ongoing project.

https://user-images.githubusercontent.com/5957650/185491658-b60f03f4-bf8f-4fd0-a714-42d3ec434d84.mp4


