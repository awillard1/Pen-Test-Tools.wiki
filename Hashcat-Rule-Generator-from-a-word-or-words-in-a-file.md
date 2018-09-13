This python script (https://github.com/awillard1/Pen-Test-Tools/blob/master/hashcat/rule_generator.py) was based on the work done by madglory (https://github.com/madglory/permute_wordlist/blob/master/permuteWordlist.py)

During the course of password cracking, several rules had been created, but I kept getting confused which permutations I needed in my rule of specific acronyms and words that would show up in passwords.

After discussing the issues with Jake Miller (https://laconicwolf.com/), a version of the script started to take shape. The rule generator needed to create the pre and append rules based on the characters passed to the script.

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

Usage:

`python.exe c:\data\python\rule_generator.py -w cat -o c:\data\your_rule.rule`

`python.exe c:\data\python\rule_generator.py -f c:\data\badwords.txt -o c:\data\your_rule.rule`

There are still some issues with the script; however, it does a great job creating the permutations that I forget to add manually.
