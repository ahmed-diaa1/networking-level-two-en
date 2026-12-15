# 7 Filtering: the difference between closed and dropped

When you try to reach a port and fail, the failure has types, and the type tells you exactly where the problem is.  

The first is **refused**: the packet reached the machine and the machine replied that nobody is there. The network is fine and the service is what is missing.  

The second is **timeout**: the packet came back with no reply at all, so something on the way dropped it, usually a filter or a firewall.  

That difference is the most important one in diagnosing ports, and people mix them up and waste time in the wrong place.  

## The lab

### Step 1: try a working port

```
nc -vz -w 4 example.com 443
```

`-w 4` gives it four seconds before declaring failure.  

Real output:  

```
Connection to example.com (172.66.147.243) 443 port [tcp/https] succeeded!
```

What this proves: the connection completed, so the name resolved, the path works and the service is waiting.  

### Step 2: try a closed port on the same machine

```
nc -vz -w 4 127.0.0.1 9999
```

Real output:  

```
nc: connect to 127.0.0.1 port 9999 (tcp) failed: Connection refused
```

The word `refused` is the key. The machine replied, and the reply says nothing is listening on that port.  

What this proves: the network and the path are fine and the problem is the service itself, so if you are diagnosing a service that will not start you are in the right place.  

### Step 3: try a dropped port

```
nc -vz -w 4 example.com 81
```

Real output:  

```
nc: connect to example.com (104.20.23.154) port 81 (tcp) timed out: Operation now in progress
```

And the command's exit code was:  

```
124
```

What this proves: no reply at all, not even a refusal, so packets leave and nothing comes back.  

That is the sign of filtering, because a reachable machine with no service would have refused.  

What will differ on your machine: 124 is the `timeout` exit code from the command itself, and a faster-responding box may show a refusal instead of a timeout, which changes the reading.  

### Step 4: understand why a drop is not a refusal

Dropping is deliberate in filtering. A firewall that refuses tells an attacker there is a machine here with no service. A firewall that drops makes them think the machine does not exist at all.  

That idea is called **filtering versus rejecting**, and filtering buys the defender time.  

Its cost is that diagnosis gets harder, because you also cannot tell whether the machine is there.  

What this proves: the same failure can be evidence for two different things, and the type of failure is what separates them.  

### Step 5: know which tools are not on my box

```
nmap -V
```

Real output, in my environment:  

```
nmap: command not found
```

And:  

```
iptables -L -n
```

Real output:  

```
iptables: command not found
```

What this proves: those tools are not installed in the environment I ran on, so I have no real output from them to show you.  

What you do: `sudo apt install nmap` then `nmap -sT -p 22,80,443 your-machine-address`, and the result separates `open`, `closed` and `filtered`, which mean exactly what was described above.  

For the rules: `sudo iptables -L -n -v` or `sudo nft list ruleset` depending on your distribution.  

## Wrong ideas

A closed port means the machine is safe. Closed here means no service is listening, and with a service listening on another address the machine is not safe, and this port is not the only door.  

A firewall that drops everything means no risk. Filtering protects against certain things, not against a service you opened yourself and not against a program making connections from inside.  

## What will differ on your machine

The exit code and the message text. What stays is the three outcomes: success, refused, dropped.  

## Something that makes a difference

When someone says the port is closed, ask whether it refused or went silent. That answer saves you half an hour, because silence is a path problem and a refusal is a service problem.  
