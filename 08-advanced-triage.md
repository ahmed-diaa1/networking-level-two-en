# 8 Advanced triage: one case with every tool

The previous chapters each gave you a tool. This one puts them into a single case, starting from the complaint and reaching the cause in order rather than by guessing.  

## The case

Someone tells you the site is slow and sometimes fails, and you have nothing but this machine and the connection.  

The order: the name, the path, the connection, the certificate, the time at each stage, then the logs. Each step settles something and tells you whether to carry on.  

## The lab

### Step 1: the name

```
dig +short example.com
getent ahosts example.com | head -2
```

Real output:  

```
104.20.23.154
172.66.147.243
```

```
172.66.147.243  STREAM example.com
172.66.147.243  DGRAM  
```

What this proves: the name resolves, and `getent` reads from the same sources the system uses, not from DNS alone.  

If `dig` returns one address and `getent` another, a line in `/etc/hosts` is overriding DNS, and that is the first thing to look at.  

### Step 2: the path

```
ip route get 1.1.1.1
```

Real output:  

```
1.1.1.1 via 172.20.0.1 dev eth0 src 172.20.179.58 uid 1000 
    cache 
```

What this proves: the packet leaves on `eth0` with that source address, and the router it meets is `172.20.0.1`.  

A wrong source address means the interface configuration is the problem, not the site.  

### Step 3: the connection

```
ss -s
```

Real output:  

```
Total: 9
TCP:   10 (estab 1, closed 8, orphaned 0, timewait 8)

Transport Total     IP        IPv6
RAW	  0         0         0        
UDP	  0         0         0        
TCP	  2         0         2        
INET	  2         0         2        
FRAG	  0         0         0        
```

What this proves: one live connection and eight in `timewait`, and a high `timewait` means many connections closing quickly, which is normal for a tool opening and closing and not normal for an application meant to keep the connection.  

### Step 4: the certificate

```
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | grep -E 'Verify return code'
```

Real output:  

```
Verify return code: 0 (ok)
```

What this proves: the chain is sound, so the slowness is not in verification.  

A different number means the certificate is the first thing to fix, because everything after it is affected.  

### Step 5: the time

```
curl -s -o /dev/null -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} first=%{time_starttransfer} total=%{time_total}\n' https://example.com
```

Real output:  

```
dns=0.014048 tcp=0.019832 tls=0.064218 first=0.073502 total=0.073527
```

What this proves: the name took 14 ms, the connection 5, encryption 44 and the first byte 9.  

The largest part is encryption, which is normal on a new connection, and if the complaint is slowness on every request then encryption is not the cause, because it happens once per connection.  

What will differ on your machine: every number, and the proportion between them matters more than the numbers.  

### Step 6: try another path

```
curl -sk -o /dev/null -w 'total=%{time_total} dns=%{time_namelookup}\n' https://1.1.1.1
```

Real output:  

```
total=0.028469 dns=0.000016
```

What this proves: the request by address took 28 ms and the name took nothing, because there was no name to resolve. The gap between 73 and 28 in this example is the destination, not DNS.  

If a request by name is slow and a request by address to the same destination is fast, the problem is name resolution. If both are the same, the problem is distance or the server.  

### Step 7: write the conclusion

From all of the above write three lines: the name is sound, the path is sound, encryption and timing are within normal range.  

And if everything on your side is sound then the problem is on the side of whoever serves the site, which is a useful answer rather than an evasion, because you ruled out everything under your control with evidence.  

## The order to remember

Name, path, connection, certificate, time, log. Six questions, one command each, and every command has output whose shape you know.  

## Something that makes a difference

Advanced triage is not more tools, it is the same tools in a fixed order with output you compare. Whoever wins here is not the one with more tools, it is the one who records the output before changing anything.  
