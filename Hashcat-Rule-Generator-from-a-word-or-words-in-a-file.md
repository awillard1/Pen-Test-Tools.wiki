During the course of password cracking, several rules had been created based on client acronyms, but I kept getting confused which permutations I needed in my rule files.

After discussing the issues with Jake Miller (https://laconicwolf.com/), a version of the script started to take shape. The rule generator needed to create the pre and append rules based on the characters passed to the script.

These python scripts (https://github.com/awillard1/Pen-Test-Tools/blob/master/hashcat/rule_generator.py and https://github.com/awillard1/Pen-Test-Tools/blob/master/hashcat/rule_generator_simple.py) were based on the work done by madglory (https://github.com/madglory/permute_wordlist/blob/master/permuteWordlist.py)

The idea was to create as many variants of a word to ensure they were added to the words in the wordlist.

So for example append of cat would be $c$a$t

However the pre would be ^t^a^c

The script output of cat is over 360 different versions of pre and append. Here are the first 22 items it created:
`$($/$-$\$+`
`^+^\^-^/^(`
`$K$@$'$]$[$'`
`^'^[^]^'^@^K`
`$c$a$T`
`^T^a^c`
`$K`
`^7^4^K`
`$S$/$\`
`^7^\^/^S`
`$C$a$'$]$[$'`
`^'^[^]^'^a^C`
`$S$@$'$]$[$'`
`^'^[^]^'^@^S`
`$<$/$-$\`
`^7^\^-^/^<`
`$K$A$+`
`^+^A^K`
`$S$a$'$]$[$'`
`^'^[^]^'^a^S`
`$<$/$-$\$T`
`^T^\^-^/^<`

While certain rules already handle leet speak, they process on the words in the wordlist. By breaking out words into their own rule, and then joining them with other haschat rules, we can control how the manipulation of our rules are appended/prepended to our wordlist to increase success.

## Usage

`python.exe c:\data\python\rule_generator.py -w cat -o c:\data\your_rule.rule`

`python.exe c:\data\python\rule_generator.py -f c:\data\badwords.txt -o c:\data\your_rule.rule`

These scripts allow you to quickly create rules to append to hashcat with wordlists and in combination with other rules.

For example: I use a rule list that has append only for special characters/numbers and one that is a prepend of the same. I like to run these rules in many different ways. Ordering of the rules does matter with hashcat especially if you are prepending.

>**The referenced files for num_p.rule and num_a.rule can be found at https://github.com/awillard1/Pen-Test-Tools/tree/master/hashcat/rules**

So `-r rules/num_p.rule -r rules/d3ad0ne.rule` is different than `-r rules/d3ad0ne.rule -r rules/num_p.rule`

If I wanted to prepend CATS1 to a word but used two rules you need to reverse it. If I generated a rule for cats and all variants in 1 file and have specials and numbers in another rule file I have to reverse the order.

`CATS` would come from the cats generated rule file as `^S^T^A^C`

`1` would come from my num_p.rule file as `^1`

To have the CATS1 added prior to the word in the dictionary you'd do: `-r rules/num_p.rule -r rules/cats.rule`
 
A simple example is with the append.
`-r rules/d3ad0ne.rule -r rules/num_a.rule` would run the d3ad0ne rule then append a special or number to the end of the mutated word

`-r rules/num_a.rule -r rules/d3ad0ne.rule` would append the characters to the end then mutate the word.

Manipulating the wordlist based on patterns seen in cracked passwords can be very useful. Using the rule generator in combination with wordlist helper (https://github.com/awillard1/Pen-Test-Tools/wiki/Hashcat-Wordlist-Helper), you may be able to increase your success.