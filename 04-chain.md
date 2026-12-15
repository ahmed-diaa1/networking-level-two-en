# 4 The certificate and the chain: who vouches for whom

A certificate is not one thing, it is a chain. Every certificate is signed by the one above it until it reaches a root certificate already on your machine.  

Break one link and verification fails. And even with a perfect certificate, if its name does not match the name you asked for, verification fails too.  

## The layers

| Layer | Who signs it | Where it lives |
|---|---|---|
| root certificate | itself | on your machine in the trust store |
| intermediate | the root | sent by the server with its own |
| site certificate | the intermediate | sent by the server |

The server should send the site certificate and the intermediate. Forget the intermediate and browsers sometimes fetch it themselves and sometimes not, which is why a site works for you and fails for someone else.  

## The lab

### Step 1: show the whole chain

```
echo | openssl s_client -connect example.com:443 -servername example.com -showcerts 2>/dev/null | grep -E '^ [0-9]+ s:|^   i:|Verify return code'
```

`echo |` closes the connection after receiving, `-servername` sets the name sent in SNI, `-showcerts` asks for the whole chain, and `grep` filters the lines carrying the owner and the signer.  

Real output:  

```
 0 s:CN = example.com
   i:C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
 1 s:C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
   i:C = US, O = SSL Corporation, CN = SSL.com TLS Transit ECC CA R2
 2 s:C = US, O = SSL Corporation, CN = SSL.com TLS Transit ECC CA R2
   i:C = US, O = SSL Corporation, CN = SSL.com TLS ECC Root CA 2022
 3 s:C = US, O = SSL Corporation, CN = SSL.com TLS ECC Root CA 2022
   i:C = GB, ST = Greater Manchester, L = Salford, O = Comodo CA Limited, CN = AAA Certificate Services
Verify return code: 0 (ok)
```

Read the lines in order. `s` is whose certificate it is and `i` is who signed it, and each line is signed by the one after it.  

What this proves: the chain here has four layers, and the last certificate is signed by an old root already on your machine.  

What will differ on your machine: the authority names and the numbers. The shape is the same for any site.  

### Step 2: count the certificates in the chain

```
echo | openssl s_client -connect example.com:443 -servername example.com -showcerts 2>/dev/null | grep -c 'BEGIN CERTIFICATE'
```

`-c` counts the lines carrying that text.  

Real output:  

```
4
```

What this proves: the server sent four certificates, and had it sent only one, verification would fail on machines that do not hold the intermediate.  

### Step 3: look at an expired certificate

```
echo | openssl s_client -connect expired.badssl.com:443 -servername expired.badssl.com 2>&1 | grep -E 'verify error|NotAfter' | head -2
```

That site exists to fail on purpose. Real output:  

```
verify error:num=10:certificate has expired
   v:NotBefore: Apr  9 00:00:00 2015 GMT; NotAfter: Apr 12 23:59:59 2015 GMT
```

Number 10 is the error code and it means the certificate has expired, and the dates show it expired in 2015.  

What this proves: verification does not only ask whether the certificate is signed correctly, it asks whether it is inside its dates.  

Run the same command against `https://example.com` and the number is zero, and the difference between the two commands is the date, not the signature.  

### Step 4: understand that checking the name is a separate thing

```
echo | openssl s_client -connect example.com:443 -servername wrong.example.com 2>&1 | grep -E 'subject=|Verify return code'
```

Real output:  

```
subject=CN = example.com
Verify return code: 0 (ok)
```

You asked for a different name and verification returned zero, because `openssl s_client` verifies the chain only and does not check the name matches.  

What this proves: a zero from that tool does not mean the certificate matches the name. The matching is done by whatever connects, such as the browser or curl.  

Try the difference yourself:  

```
curl -sv https://wrong.host.badssl.com -o /dev/null 2>&1 | grep -iE 'subject|does not match'
```

Real output:  

```
*  subject: CN=*.badssl.com
*  subjectAltName does not match wrong.host.badssl.com
* SSL: no alternative certificate subject name matches target host name 'wrong.host.badssl.com'
```

Here the failure is clear and the reason is written, and the certificate itself is fine and correctly signed.  

What this proves: there are two separate checks, one for the chain and one for the name, and the second is what protects you from an impersonating site.  

### Step 5: know when the chain breaks

Three cases: the server forgets the intermediate, so machines that hold it succeed and the rest fail. The certificate is expired, and the test above shows that failure. Or the certificate is signed by an authority you do not have, which happens with internal company certificates.  

That is not pedantry, those three are what make a site work for half the people.  

## Wrong ideas

The padlock means the site is safe. It means the connection is encrypted with whoever the certificate names, the name matches, and the certificate is signed by a trusted authority. It does not mean the site itself is clean.  

An expensive certificate is stronger. The difference between commercial certificates is warranty and support, not the strength of the encryption, which is the same.  

## What will differ on your machine

The names, the dates and the chain length. The rule stays: every certificate needs its chain verified and its name checked.  

## Something that makes a difference

When someone says their site works but not for certain people, ask for the chain count. Below two means the intermediate is missing, which happens a lot on servers set up by hand.  
