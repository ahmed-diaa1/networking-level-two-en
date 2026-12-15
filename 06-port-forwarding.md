# 6 Ports from outside: why a service inside the house shows up on the internet

A service runs on your machine inside the network and someone outside wants to reach it. Between you and them is a router translating addresses, called NAT, and that translation is what keeps the service hidden or makes it visible.  

The step that makes it visible is **port forwarding**, and the step that keeps it hidden is the default. Which is why any service you open to the world should be a deliberate decision.  

## The address the service listens on

Before any talk about the router there is a decision inside the machine: which address the service listens on.  

| Address | What listening on it means |
|---|---|
| `127.0.0.1` | from inside the machine only |
| `0.0.0.0` | every address on the machine |
| the machine's own address | that address only |

The difference between the first two is the difference between a service nobody can see and one anyone on the network can see.  

## The lab

### Step 1: run a service on loopback only

```
python3 -m http.server 8765 --bind 127.0.0.1
```

That runs a simple file server, and `--bind 127.0.0.1` keeps it on loopback only.  

Leave it running in another window while you continue, and this is the real output from `ss` in a third window:  

```
LISTEN 0      5          127.0.0.1:8765      0.0.0.0:*    users:(("python3",pid=1124,fd=4))
```

What this proves: the service is running and waiting, but on one address only.  

### Step 2: try reaching it from outside the machine

```
nc -vz -w 3 your-machine-address 8765
```

Real output, on my box:  

```
nc: connect to 172.20.179.58 port 8765 (tcp) failed: Connection refused
```

Refused, even though the service is running.  

What this proves: the service is running and the port is closed at the same time, because it listens on a different address than the one you came in on.  

Try from inside the machine:  

```
nc -vz -w 3 127.0.0.1 8765
```

Real output:  

```
Connection to 127.0.0.1 8765 port [tcp/*] succeeded!
```

What this proves: the same service succeeded from inside and failed from the other address, so the decision is not in the port, it is in the address.  

### Step 3: run the same service on every address

```
python3 -m http.server 8766 --bind 0.0.0.0
```

Real output from `ss`:  

```
LISTEN 0      5            0.0.0.0:8766      0.0.0.0:*    users:(("python3",pid=1125,fd=4))
```

And from the machine's own address:  

```
nc -vz -w 3 your-machine-address 8766
```

```
Connection to 172.20.179.58 8766 port [tcp/*] succeeded!
```

What this proves: same command, same service, the only difference is `--bind`, and that is what decides whether the service is visible to the network.  

### Step 4: understand the router's part

The service is now visible to the internal network and invisible to the internet.  

Two things are needed to make it visible outside. The router needs a port forwarding rule saying that connections arriving on a given port from outside go to your machine's address and port. And the provider has to allow it, since some providers put you behind another NAT you do not control, called CGNAT, and then port forwarding cannot work however hard you try.  

What this proves: opening a port to the world is not one step. It is a chain from the machine to the router to the provider, and a link you do not control means it does not open.  

### Step 5: find out whether you are behind CGNAT

```
curl -s https://api.ipify.org
echo
ip route get 1.1.1.1
```

Real output for the second, on my box:  

```
1.1.1.1 via 172.20.0.1 dev eth0 src 172.20.179.58 uid 1000 
```

If the address from `curl` differs greatly from the one in `ip route` there is translation in between, and if it also differs from the router's address you are behind another layer.  

What this proves: the question is not whether you have an open port, it is where you sit in that chain.  

## Wrong ideas

An open port in the firewall means it works. The firewall is one thing and listening is another, and a service on `127.0.0.1` will not appear even with every rule in place.  

Forwarding a port on the router means the service runs. The router moves the packet, and with no service waiting on the machine the packet is refused, and the difference between those two states is the first thing to look at.  

## What will differ on your machine

The addresses and the interface names. What stays is the order: check what the service listens on, then the internal network, then the router, then the provider.  

## Something that makes a difference

Before opening any port to the world ask two questions: does this service really need someone from outside, and if it does, does it have strong authentication. The port you open does not close itself, and it is the same port you will find in an audit report two years later.  
