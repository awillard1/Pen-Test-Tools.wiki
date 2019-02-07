During an engagement, padbuster was needed to attack a couple specific values. However, it was a problem running the tool due to certificate errors and a constant 500 error before letting the fun begin.

Simple fix, locate the lines that contain:
```perl
$lwp = LWP::UserAgent->new(env_proxy => 1,
                            keep_alive => 1,
                            timeout => 30,
			    requests_redirectable => [],
                            );
```

Right underneath; add a new line and paste the following:
```perl
$lwp->ssl_opts( verify_hostname => 0 ,SSL_verify_mode => 0x00);
```

That should do the trick. Happy hacking!

