By no means am I an expert with Hashcat; however, I have a fairly decent track record for cracking passwords. As discussed in [Hashcat Rule Generator from a word or words in a file](https://github.com/awillard1/Pen-Test-Tools/wiki/Hashcat-Rule-Generator-from-a-word-or-words-in-a-file), the order of rules matter when chaining them together.

## Duplicate the word

If your environment requires users to have rather large passwords, I highly suggest the following rule:
```
d
cd
```
Utilizing rules such as dive, d3ad0ne and then chaining the dup.rule file for 1 or both of the above could really help.

In this scenario the rule exists in rules/dup.rule
```
hashcat64.exe -m 100 -o mine.txt -r rules/dive.rule -r rules/dup.rule ../hashes/hashes.txt ../wordlists/english.txt
```
You can chain as many of the rules that your system will let you and then you can duplicate the value:

asdf123 becomes
* asdf123asdf123
* Asdf123Asdf123

I also like to tack on specials at the end sometimes. Using a variation of [the num append rules](https://github.com/awillard1/Pen-Test-Tools/blob/master/hashcat/rules/num_a.rule) could be beneficial.
```
hashcat64.exe -m 100 -o mine.txt -r rules/generated.rule -r rules/dup.rule -r rules/num_p.txt ../hashes/hashes.txt ../wordlists/english.txt
```

I have just scratched the surface of this; however, I hope that this will help someone who may be looking to do the same thing. Unfortunately, I don't have a lot of time to dedicate to learning how to write rules.


