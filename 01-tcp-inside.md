# 1 The connection from the inside

The first level taught you that a connection passes through states and that a port separates one program from another. Here you read the connection itself without opening a packet analyser: you read the numbers the kernel keeps for every connection.  

The kernel tracks a lot per connection. How many bytes went out and were acknowledged. How many it may send before waiting for a reply. The round trip time. How many times it waited before getting an acknowledgement.  

Those numbers are what explain why a connection is slow, or why it keeps starting over.  

## The lab

### Step 1: see how many connections the machine holds

```
ss -s
```

`-s` means summary.  

Real output:  

```
Total: 9
TCP:   2 (estab 1, closed 0, orphaned 0, timewait 0)

Transport Total     IP        IPv6
RAW	  0         0         0        
UDP	  0         0         0        
TCP	  2         0         2        
INET	  2         0         2        
FRAG	  0         0         0        
```

The first line counts every connection, the second splits them by state, and the table after it distributes them across protocols.  

What this proves: the machine knows its connection count at any moment, and a number that keeps climbing means a program leaving its connections open.  

What will differ on your machine: the numbers.  

### Step 2: open a connection and read its details

```
curl -s https://example.com -o /dev/null
ss -tin | head -12
```

`-t` for TCP connections, `-i` for the connection's internal information, `-n` for numbers instead of names.  

Real output, trimmed:  

```
State      Recv-Q Send-Q   Local Address:Port      Peer Address:Port Process
FIN-WAIT-1 0      56       172.20.145.61:49158     104.20.23.154:443  
	 cubic wscale:13,7 rto:208 rtt:6.345/2.024 mss:1388 pmtu:1500 cwnd:10 bytes_sent:841 bytes_acked:787
```

The first line is the connection and its state, and the line under it is the detail.  

What this proves: every number on that second line has a fixed meaning, and the next step takes them one at a time.  

### Step 3: understand the numbers one by one

`cwnd` is the congestion window: how many packets may be sent before waiting for an acknowledgement. It starts small and grows with every acknowledgement that arrives.  

`rtt` is the round trip time in milliseconds, and the number after the slash is the variation.  

`rto` is how long the kernel waits before resending, computed from the rtt plus a safety margin.  

`mss` is the largest data payload in one packet, and `pmtu` is the largest packet the path allows.  

`bytes_acked` is what the other side confirmed, `bytes_sent` is what actually left, and the gap between them is data still on the way.  

What this proves: a slow connection has a numeric cause, either a small window, a large round trip, or too many retransmissions, and these numbers say which.  

### Step 4: tie the number to the state

In the output above the state is `FIN-WAIT-1`, meaning one side closed and waits for confirmation. A lot of `SYN-SENT` means the machine is trying to connect and nobody answers. A lot of `CLOSE-WAIT` means a program is not closing its connections.  

What this proves: the state and the numbers are read together. The state says where the connection is and the numbers say how it performs.  

### Step 5: compare two connections

Open a second connection to another site and run the same command:  

```
curl -s https://github.com -o /dev/null
ss -tin | grep -c ESTAB
```

`grep -c` counts the lines carrying that word.  

What you see on your machine is a number that grows with every live connection, and what matters is comparing `rtt` and `cwnd` between two connections.  

What this proves: the difference between a near site and a far one shows in the round trip time, and the difference between a new connection and an old one shows in the window size.  

## Something that makes a difference

When someone tells you the internet is slow, these numbers say whether the slowness is in the name, in the connection, or in the server. That difference is the difference between fixing something and losing a day.  
