Recently I have been involved in testing different upload features in applications. Here are somethings I have learned.

Firefox is your friend. Before I go into detail on this, I think that Firefox implemented the response headers correctly. I disagree with a browser that makes assumptions about the characters in a filename. If a developer can not encode a filename correctly for the Content-Disposition header, that is on the developer. For example, if a developer 100% intended, for whatever reason, that a " or a [SPACE] be used in the header, the browser should not change that functionality.

_**At the very end of this article, check out the links and try them in different browsers.**_

## Microsoft EDGE File Extension Truncation
Valid in version Microsoft Edge 42.17134.1.0

This was not the behavoir in Microsoft Edge 40.15063.674.0

UPDATE - Well played Microsoft, you are fixed in Microsoft Edge 44.17763.1.0

UPDATE - Well not played...there is a different bypass though 44.18362.1.0 (most recent version tested)

Apparently, as you will read further in this article about some tricks for work around with FireFox and all, this one completely blew my mind. Normally with a filename is wrapped in "filename.ext", you expect the filename to be filename.ext

Well that is just not the case with MS EDGE as of 3/9/2019. You can insert a ; in your file name such as "filename.hta;.jpg"

You would expect the filename to be filename.hta;.jpg (at least that is how is works in other browsers), but not in MS EDGE. EDGE so nicely truncates our filename. Even though our content disposition is:

```
Content-Disposition: attachment; filename="evil.hta;.jpg"
```

Our actual file is saved to our system as evil.hta

### Give it a try:
Open your favorite browser and see what happens when you access this url (as long as you didn't use edge, it should be a txt file. If you used Edge, hopefully you got an html file - check your version):

https://www.aswsec.com/pub-release/filetype/poc.php

Video of the issue in Microsoft Edge 42.17134.1.0 

https://github.com/awillard1/Pen-Test-Tools/blob/master/TestFiles/msedge.mp4

Proof of concept code
```php
<?php
$fp = @fopen('test.txt','r');
header('Content-Type: "text/plain"');
header('Content-Disposition: attachment; filename="test.html;.txt"');
header("Content-Length:".filesize($fp));
fpassthru($fp);
fclose($fp)
?>

```

The file that it reads: https://www.aswsec.com/pub-release/filetype/test.txt

If the developer would have encoded the filename, this wouldn't have been an issue. The file would download properly as a txt. So, is this issue with the browser or is it with the developer.

```php
header('Content-Disposition: attachment; filename="test.html%3b.txt"');
```

## Not all periods are exactly the same

While a . and %2e are . that doesn't make them the same programmatically. 

If code is looking for
```csharp
indexOf('.')
```
That will not find %2e if that is what is sent to that line of code. While intercepting your upload, modify the content-disposition filename to see how the application handles the data:
```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename="evil.pdf%2ehta"
```
The logic you hope will fail is:
1. they are looking for indexOf() or the lastIndexOf()
2. they look for 3 or 4 characters after that to determine the type but still allow the rest of the string to go along for the ride into the database.

When you call the file out, you are hoping that they have UrlDecoded %2e on the call of the file or if you are lucky, they stored %2e as . in the database.

In your response, you hope for:
```
Content-Disposition: attachment; filename="evil.pdf.hta"
```

## Wait when uploading to systems that use JavaScript checks

So when the file is chosen, certain applications run checks against that file prior to uploading. Use this to your advantage. Choose a fake valid type, wait for the checks to run, then when you upload, intercept the request and then make modifications to your filename, content type and body of the file (as needed).

## Content-Disposition Header

So for that reason, I love Firefox to test file upload character encoding issues. Here are a few I have run across:

1. filename is not wrapped in quotes
2. filename is wrapped in quotes
3. filename is wrapped in apostrophe

If not in quotes, spaces in a filename could be your friend to load a malicious filetype
If wrapped in quotes, put a " in the filename when uploading and see if you can get the response header to have "filename.EVILEXT".pdf 
if wrapped in apostrophe, pat a ' in the filename when uploading and see if you can get the response header to have 'filename.EVILEXT'.pdf

The above assumes that the Content-Disposition header is attachment or inline.

## File physically uploaded to server

What if you can get it to display on the server? Try uploading your file, when you intercept the request, use characters such as #,%23,?,%3F,;,%3B

I have tested several applications that fail to check for characters such as the above. 

The # or %23 indicate a bookmark/anchor in a page
The ? or %3F would allow you to indicate that you have a querystring
The ; or %3B would allow you to potentially separate your URL, as seen with certain applications that have JSESSIONID show up in the URL.

There are many other things to attempt to break. Sometimes using the encoded values in the filename will get converted to the appropriate character on the response.

Don't stop trying to break this just because the basic things failed. Sometimes null bytes work or %0D,%0A etc may allow you to bypass something.

The mime type may need to be modified if they are trying to test that.
Sometimes they actually test the file type but they don't check for EOF. This is great for us because you can have all the junk you want in a file for jsp, asp, hta, htm, and other types. Recommend opening a web browser, create a tab and navigate to about:blank, then print that file to PDF. Open your favorite text editor, go to the last line in the file and insert your malicious payload. If you are able to create a file that bypasses the filename restrictions, and magic number check, you could potentially get you evil payload to impact other users.

Samples of Content-Disposition

```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename='evil.hta".pdf'
Content-Type: text/html
```

```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename="evil.hta".pdf"
Content-Type: text/html
```

```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename=evil.hta".pdf
Content-Type: text/html
```

```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename="evil.hta .pdf"
Content-Type: text/html
```

```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename="evil.hta%27.pdf"
Content-Type: text/html
```

```
-----------------------------13131533331276
Content-Disposition: form-data; name=uploadFile; filename=evil.hta%27.pdf
Content-Type: text/html
```

## What to look for on the response (in your debugging proxy)
You need to be looking out for the Content-Disposition Response Header
Here are a few that would indicate a Firefox user would be able to possibly run your file.

```
Content-Disposition: attachment; filename="evil.hta".pdf"
Content-Disposition: attachment; filename=evil.hta .pdf
Content-Disposition: attachment; filename='evil.hta'.pdf'
```
The file I use for my hta file is a simple MsgBox of the user environment variable. [Not Evil HTA file](https://github.com/awillard1/Pen-Test-Tools/blob/master/TestFiles/demo.hta)

## Try It

See use the URLs below so see what happens in different browsers. I have removed the Content-Type header, as this is an issue in a lot of software.

The code for the pages below is at:

https://github.com/awillard1/Pen-Test-Tools/tree/master/escapes/php-poc
### Content-Disposition where file name is not wrapped with " or '
https://www.aswsec.com/pub-release/filetype/poc-none.php?s=%20

https://www.aswsec.com/pub-release/filetype/poc-none.php?s=;

https://www.aswsec.com/pub-release/filetype/poc-none.php?s=%22
### Content-Disposition wrapped in '
https://www.aswsec.com/pub-release/filetype/poc-apos.php?s=%27

https://www.aswsec.com/pub-release/filetype/poc-apos.php?s=%22
### Content-Disposition wrapped in "
https://www.aswsec.com/pub-release/filetype/poc-quote.php?s=%22

https://www.aswsec.com/pub-release/filetype/poc-quote.php?s=%27
