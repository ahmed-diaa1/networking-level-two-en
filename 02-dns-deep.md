# 2 Name resolution from the root

The first level showed you the command that asks about a name and the answer it gets. Here you walk the question yourself from the top of the world: from the root servers to the server responsible for the domain.  

The point is to see with your own eyes that no single server knows everything, and that every step asks someone else and takes a referral.  

## The lab

### Step 1: walk the question from the root

```
dig +trace example.com
```

`+trace` makes the tool ask from the root instead of asking the local resolver.  

Real output, trimmed:  

```
.			517036	IN	NS	a.root-servers.net.
.			517036	IN	NS	b.root-servers.net.
...
;; Received 525 bytes from 172.21.0.1#53(172.21.0.1) in 4 ms
```

The lines starting with a dot are the root servers, and the dot alone means the root itself.  

What this proves: the first step of every question starts at the root, and the root does not know the final address. It knows who is responsible for the extension after it.  

What will differ on your machine: the server addresses and the numbers, and if your network blocks direct queries to those servers the command stops at the first step.  

### Step 2: read the administration records

```
dig +noall +answer example.com SOA
dig +noall +answer example.com NS
```

`+noall` hides every section and `+answer` shows only the answer section.  

Real output:  

```
example.com.		173	IN	SOA	elliott.ns.cloudflare.com. dns.cloudflare.com. 2422151317 10000 2400 604800 1800
example.com.		76802	IN	NS	hera.ns.cloudflare.com.
example.com.		76802	IN	NS	elliott.ns.cloudflare.com.
```

The SOA record carries a row of numbers: the serial, the refresh interval, the retry interval, the expiry, and the minimum cache time.  

What this proves: a domain is not just an address. It carries numbers that decide how the world refreshes its information about it, and getting them wrong makes changes spread slowly or quickly depending on them.  

What will differ on your machine: the names and the numbers.  

### Step 3: compare the cache time between two records

```
dig +noall +answer example.com A
dig +noall +answer example.com NS
```

You find the address record with a small cache time and the nameserver record with a large one.  

What this proves: the cache time is not one number for the whole domain. Every record has its own, and whatever changes often gets a small one.  

### Step 4: ask an authoritative server directly

```
dig @hera.ns.cloudflare.com example.com A
```

The `@` sign picks the server you ask.  

What you see is an answer without passing through the local resolver, and the `aa` field in the header means this is an authoritative answer, not one from cache.  

What this proves: you can ask the source itself, and if the local resolver gives a different answer then the resolver is the one with the problem.  

### Step 5: see when the answer came from cache

```
dig example.com A | grep -E 'Query time|SERVER'
dig example.com A | grep -E 'Query time|SERVER'
```

The first time takes a little longer and the second is faster because the answer is cached.  

What this proves: the cache saves time, and the cache time you saw in the record is what decides how long the answer stays valid.  

## Something that makes a difference

When you change your site's address, the change does not reach people at that moment. It arrives when the cache time expires at each of them, which is why people who know the work lower that time a day before the change, and people who do not wonder why half their users see the new site and half do not.  
