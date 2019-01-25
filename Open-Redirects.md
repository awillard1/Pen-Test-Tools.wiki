Open redirects are useful for sending someone to a malicious site to collect information from them and once the data has been collected sending them back via the ```Referer``` header.

Here are a few examples of how to possibly inject your malicious URL. Additionally, the examples below could allow you to bypass a WAF rule. Since their domain shows up in the Querystring, certain rules would then allow your payload into the real Querystring parameter.
```
/?SomeRandomParam=https://TheDomainYouAreOn&TheirParam=javascript://prompt(1)

/?SomeRandomParam=https://TheDomainYouAreOn&TheirParam=mailto://SomeoneEvil@SOMEDOMAIN?Subject=How about that!%26Body=Please send me credentials

/?SomeRandomParam=https://TheDomainYouAreOn&TheirParam=https://www.google.com
```

## Protocols
There are protocols that you can use that may not be fixed when someone develops the patch. 

Do not forget about things like **ftp** and **mailto**.
