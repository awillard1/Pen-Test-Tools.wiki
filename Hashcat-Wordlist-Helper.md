When exporting passwords from Hashcat, you will encounter `$HEX[]` in the output. While this output works well with Hashcat, it may not be in the format you need. It was also seen that you may decode a `$HEX[]` value just to find out there is a `$HEX[]` value embedded that may need to be decoded from the original decode.

Working with Jake Miller (https://laconicwolf.com/), we tackled this simple script quickly.

The script initially would save a file with unique passwords, then save a file with passwords stripped of numbers and special characters to create a word list file. This was previously done using:

`sed 's/[^a-zA-Z]//g' lists/XXX > lists/XXX.tmp`

`awk '!seen[]++' lists/XXX.tmp > lists/XXX.lst`

After further analysis, it was decided that the script should unique the word list using lower case. Since rules for Hashcat and JtR can manipulate the casing of the characters in the word list, this would reduce duplicate processing of data.

The python script is available at:
https://github.com/awillard1/Pen-Test-Tools/tree/master/hashcat