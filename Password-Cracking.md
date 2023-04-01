[Wordlist Helper](https://github.com/awillard1/Pen-Test-Tools/wiki/Hashcat-Wordlist-Helper)

[Hashcat Word Rule Generator](https://github.com/awillard1/Pen-Test-Tools/wiki/Hashcat-Rule-Generator-from-a-word-or-words-in-a-file)

[JTR - John The Ripper](https://github.com/awillard1/Pen-Test-Tools/wiki/JTR---John-The-Ripper)

## Prince for windows native Hashcat using WSL
```
shuf /home/willard/converted/master.lstwl.lst | /home/willard/pp/princeprocessor-master/src/pp64.bin --pw-min=8 | /mnt/c/PenTesting/data/hashcat-6.2.4/hashcat.exe -a 0 -m 1000 -r rules/up.rule -r rules/master.rule -r rules/ap.rule -r rules/dup.rule c:/PenTesting/data/hashes/ntjtr.txt -O -o master.txt --username
```

## Combinator

```
/mnt/c/Python27/python.exe "c:\PenTesting\data\scripts\python\walk\Method 2 - Combinator Script\Combinator.py" "c:\PenTesting\data\scripts\python\walk\Method 2 - Combinator Script\8_Walk.txt" -l 16 | ./hashcat.exe  -m 1000 -a 0 -o master.txt  -r rules/d3ad0ner.rule ../hashes/ntjtr.txt  -O --username                                                                  
```