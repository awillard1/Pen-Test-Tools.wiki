When exporting passwords from Hashcat, you will encounter `$HEX[]` in the output. While this output works well with Hashcat, it may not be in the format you need. It was also seen that you may decode a `$HEX[]` value just to find out there is a `$HEX[]` value embedded that may need to be decoded from the original decode.

After running rules against known password lists and the results became 0 more cracked, I decided to see what would happen if I stripped the passwords in the wordlists down to their core a-z characters and let the rules go to work.

The solution was to then take the wordlist (check for `$HEX[` and decode), lower case the words, remove all numbers and special characters and save that to a separate file. Since rules already insert characters all over the place, it allowed for quickly discovering passwords based on previously known core passwords.

Working with Jake Miller (https://laconicwolf.com/), we tackled this simple script quickly.

The python script is available at:
https://github.com/awillard1/Pen-Test-Tools/blob/master/hashcat/wordlist-helper.py