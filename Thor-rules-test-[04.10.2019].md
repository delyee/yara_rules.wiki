- Running:
```
$ time yara -g -r -p 14 index.yar ../parts/ > 04.10.2019.log
...
PAS_Webshell_Encoded [] ../parts/[edited]/1a666dc32a0e49c4990224075449ccd3.php
templatr [] ../parts/[edited]/9ce9d732a1964a3eaf342f6a831902b1.php
...

real    106m49.798s
user    27m10.991s
sys     11m7.653s
```

- Detection: 752

`wc -l 04.10.2019.log`

- Duplicates: 199

`cat 04.10.2019.log | awk '{print $3}' | uniq -D | wc -l`

- Effective Detection: 553

- index.yar:
*all the rules have just been downloaded and are current at the time of the test*
```
include "apt_laudanum_webshells.yar"
include "apt_webshell_chinachopper.yar"
include "cn_pentestset_webshells.yar"
include "gen_cn_webshells.yar"
include "thor-webshells.yar"
```

---

*thanks `suslikdarete` for link*

TODO: similar tests