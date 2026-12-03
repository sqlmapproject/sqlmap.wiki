<br>
<br>
<br>
<br>
<br>
<br>
<h2 id="thirdparty">Libraries in thirdparty/ directory</h2>

| Library | License | Notes | Switch |
| ------------ | ----------- | ----------- | ----------- |
| [thirdparty/ansistrm/](https://plumberjack.blogspot.co.uk/2010/12/colorizing-logging-output-in-terminals.html) | BSD | Used to colourize logging messages | - |
| [thirdparty/beautifulsoup/](https://www.crummy.com/software/BeautifulSoup/) | BSD | Used to crawl the target site | --crawl |
| [thirdparty/bottle/](https://bottlepy.org/) | MIT | Used as a micro web server for the RESTful API | sqlmapapi.py |
| [thirdparty/chardet/](https://pypi.org/project/chardet/) | LGPL | Used to heuristically detect the HTTP response body charset | - |
| [thirdparty/clientform/](https://wwwsearch.sourceforge.net/old/ClientForm/) | BSD | Used to parse HTML forms | --forms |
| [thirdparty/colorama/](https://pypi.org/project/colorama/) | BSD | Used to make output colouring cross-platform | - |
| [thirdparty/fcrypt/](https://carey.geek.nz/code/python-fcrypt/) | BSD | Used to crack a generic password hash | --passwords |
| [thirdparty/identywaf/](https://github.com/stamparm/identYwaf) | MIT | Used for identification of WAF/IPS solutions | - |
| [thirdparty/magic/](https://pypi.org/project/python-magic/) | PSF | Used to identify and show the file type in log messages | --file-write |
| [thirdparty/pydes/](https://web.archive.org/web/20190228164641/http://twhiteman.netfirms.com/des.html) | Public domain | Used for cracking the old Oracle password format | --passwords |
| [thirdparty/six/](https://github.com/benjaminp/six) | MIT | Used as a Python 2/3 compatibility library | - |
| [thirdparty/socks/](https://github.com/Anorov/PySocks) | BSD | Used to tunnel your requests over Tor SOCKS proxy | --tor-type and --proxy |
| [thirdparty/termcolor/](https://pypi.org/project/termcolor/) | MIT | Used to colourize output | - |
| [thirdparty/wininetpton/](https://github.com/hickeroar/win_inet_pton) | Public domain | Used for patching `inet_pton` on Windows OS | - |

<h2 id="extra">Libraries and tools in extra/ directory</h2>

The following libraries and tools were not (entirely) developed by the sqlmap developers.

| Library / tool | License | Notes | Switch |
| ------------ | ----------- | ----------- | ----------- |
| [extra/icmpsh/](https://github.com/inquisb/icmpsh) | LGPL | Used for the OS takeover feature via ICMP | --os-pwn |

<h2 id="notbundled">Dependencies not bundled</h2>

See [[Dependencies]] for the up-to-date list of optional (not bundled) third-party libraries and tools.
