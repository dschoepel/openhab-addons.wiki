# Tailwind Controller Discovery Test (Windows 10)
### Verify that your Windows 10 PC can find your Tailwind controller on your home network

This quick test checks whether your Windows 10 computer can discover your Tailwind controller using mDNS (multicast DNS). Tailwind devices broadcast a hostname that looks like:

```
tailwind-XXXXXXXXXXXX.local
```

You can find this hostname in the Tailwind app or in your router’s device list.

## Step 1 — Open PowerShell
1. Click Start  
2. Type PowerShell  
3. Press Enter  

## Step 2 — Run the discovery command
Replace the hostname with the one from your Tailwind device:

```powershell
dns-sd -G v4 tailwind-XXXXXXXXXXXX.local
```

## What a successful result looks like
If everything is working, you will see a line similar to this:

```
Add     tailwind-XXXXXXXXXXXX.local.   10.x.x.x
```

This means:
- Your Windows PC successfully discovered the Tailwind controller  
- The controller is online and responding  
- mDNS is working correctly on your network  
- openHAB or other apps should be able to connect to it  

## If you do NOT see an IP address
If the command shows:
- No records found  
- DNSServiceGetAddrInfo() failed  
- Or nothing at all  

Then one of these is likely the cause:

### 1. PC and Tailwind are on different networks
They must be on the same LAN. If you use UniFi, ensure mDNS Reflector is enabled.

### 2. Tailwind device is offline
Check the Tailwind app to confirm it’s online.

### 3. Firewall blocking mDNS
mDNS uses UDP port 5353. If needed, allow it:

```powershell
New-NetFirewallRule -DisplayName "mDNS" -Direction Inbound -Protocol UDP -LocalPort 5353 -Action Allow
```

### 4. Hostname mismatch
Double-check the exact hostname from the Tailwind app or router.

## Step 3 — Optional: Ping the device
If discovery succeeded, you can also try:

```powershell
ping tailwind-XXXXXXXXXXXX.local
```

Even if the device doesn’t respond to ping, the important part is that the hostname resolves to an IP.

## Quick Pass/Fail Summary
| Test | Expected Result | Meaning |
|------|----------------|---------|
| dns-sd -G v4 tailwind-xxxx.local | Shows an IP | Tailwind discoverable via mDNS |
| No records found | No IP returned | mDNS not reaching the device |
| Ping resolves hostname | Shows IP | Name resolution OK |
| Ping fails to resolve | Unknown host | mDNS broken or hostname wrong |
