## How to use scanning from x
Scanning from url
```
$ dalfox url https://target-url
```

Scanning from urls file
```
$ dalfox file urls_file
```

Scanning from io(pipeline)
```
$ cat urls_file | dalfox pipe
```

## With blind xss
```
$ dalfox url {target} -b(or --blind) your_blind_xss_url
```

e.g
```
$ dalfox url {target} --blind https://hahwul.xss.ht
```

## Pipelining tip
```
$ echo "your-target-domain" | waybackurls | grep "=" | grep -v ".jpg\|.png\|.css\|.js" | dalfox pipe -b https://hahwul.xss.ht
```