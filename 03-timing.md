# 3 Time inside a request: where the delay goes

When a site is slow the first question is where the slowness is, and the answer is not one number. One request has four stages, each with its own time and its own cause.  

The name becoming an address. The connection opening. The certificate verified and encryption starting. The first byte of the reply arriving.  

Know each one alone and you know what to look at. Look only at the total and you know there is a problem without knowing where.  

## The command that separates the four

`curl` has an option `-w` that prints prepared values about the request:  

| Value | Meaning |
|---|---|
| `time_namelookup` | time until the name became an address |
| `time_connect` | time until the TCP connection opened |
| `time_appconnect` | time until TLS finished |
| `time_starttransfer` | time until the first byte of the reply |
| `time_total` | the total |

Each value measures from the start of the request, not from the one before it, so the real time of each stage is the difference between two values.  

## The lab

### Step 1: measure the whole request once

```
curl -s -o /dev/null -w 'namelookup=%{time_namelookup} connect=%{time_connect} appconnect=%{time_appconnect} starttransfer=%{time_starttransfer} total=%{time_total}\n' https://example.com
```

`-s` hides the progress bar, `-o /dev/null` throws the content away, and `-w` prints the values you asked for.  

Real output, on my box:  

```
namelookup=0.019125 connect=0.024649 appconnect=0.069006 starttransfer=0.078727 total=0.078792
```

All the numbers are in seconds, so the whole request finished in about 79 milliseconds.  

What this proves: one request is not one thing, it is four stages with a number each.  

What will differ on your machine: every number changes per run, and the shape is what stays.  

### Step 2: compute each stage

From the numbers above:  

| Stage | Arithmetic | Time |
|---|---|---|
| name | 19.1 ms | 19.1 |
| connection | 24.6 minus 19.1 | 5.5 |
| certificate and encryption | 69.0 minus 24.6 | 44.4 |
| first byte | 78.7 minus 69.0 | 9.7 |

What this proves: the largest part here is TLS, which is normal on a new connection because all the verification happens the first time.  

Run the same request again on the same connection and `appconnect` is zero, because the connection is already open and verification does not repeat.  

### Step 3: compare a first request with a second

```
curl -s -o /dev/null -w '%{time_total}\n' https://example.com
curl -s -o /dev/null -w '%{time_total}\n' https://example.com
```

Each command here is its own new connection, so both measure roughly the same work.  

To measure on one connection, use a single command with two paths:  

```
curl -s -o /dev/null -w '%{time_total}\n' https://example.com https://example.com/
```

That shows the first request paying for the name, the connection and the certificate, and the next one paying only for the request itself.  

What this proves: a large part of the slowness you see on a first visit is not the server, it is the cost of building the connection from nothing.  

### Step 4: know when a big number is a real problem

The total alone says nothing. The proportion is what matters.  

A large `namelookup` alone means a DNS problem on your side or your provider's. A large `connect` with a fast name means distance or the network. A large `appconnect` with the rest small means certificate verification or the cipher agreed. And a large `starttransfer` with the rest small means the server itself is slow to prepare the reply.  

What this proves: the same large number has four different explanations, and which stage took the time is what tells them apart.  

## Wrong ideas

A machine that answers `ping` fast means a fast site. `ping` measures reachability at the ICMP level, not the name, the certificate or the server, and a site can answer ping in 5 ms and take two seconds to build a page.  

Measuring from your own machine is enough. You are measuring from one place, and what someone in another country sees can be completely different because of distance or the network path.  

## What will differ on your machine

All the numbers, affected by place, provider and time of day. What stays is that `connect` is always smaller than `appconnect`, and `appconnect` smaller than `starttransfer`. A different order means something odd worth a look.  

## Something that makes a difference

When someone tells you the site is slow on their side, do not ask how slow. Ask for this output exactly, and the number that turns out large tells you where to start.  
