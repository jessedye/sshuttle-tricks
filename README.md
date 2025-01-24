# sshuttle Tricks and Tips

This repository contains handy tricks and configurations for using [sshuttle](https://github.com/sshuttle/sshuttle) effectively. Whether you're connecting to private AWS VPCs, setting up partial DNS forwarding on macOS, or using custom subnet files, you'll find practical solutions here.

## Features
- Create tunnels to private AWS VPCs via AWS SSM
- Enable partial DNS forwarding on macOS
- Use `sshuttle` without DNS forwarding
- Example configurations for subnet inclusion and exclusion

---

## Table of Contents
- [Connecting to a Private AWS VPC via AWS SSM](#connecting-to-a-private-aws-vpc-via-aws-ssm)
- [Partial DNS Forwarding on macOS](#partial-dns-forwarding-on-macos)
- [Running `sshuttle` Without DNS Forwarding](#running-sshuttle-without-dns-forwarding)
- [Example Subnet Configurations](#example-subnet-configurations)

---

## Connecting to a Private AWS VPC via AWS SSM

Establish a connection to a private AWS VPC using AWS Session Manager and create a tunnel with `sshuttle`:

```bash
# Start an AWS SSM session with port forwarding
aws ssm start-session \
  --target $INSTANCE_ID \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["localhost"],"portNumber":["22"],"localPortNumber":["2022"]}' &

# Run sshuttle with DNS forwarding enabled
sshuttle --dns -vr ec2-user@localhost \
  --ssh-cmd "ssh -i key.pem -p 2022 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" $CIDR &
```

---

## Partial DNS Forwarding on macOS

Use macOS's `scutil` to enable split DNS forwarding for specific domains through `sshuttle`:

### Enable Partial DNS Forwarding
```bash
scutil
> open
> d.init
> d.add ServerAddresses * 127.0.0.1
> d.add SupplementalMatchDomains example.com example.org
> set State:/Network/Service/com.apple.dns.partial
> quit
```

### Verify the Configuration
```bash
scutil
> show State:/Network/Service/com.apple.dns.partial
> quit
```

### Remove the Configuration
```bash
scutil
> remove State:/Network/Service/com.apple.dns.partial
> quit
```

---

## Running `sshuttle` Without DNS Forwarding

To use `sshuttle` without intercepting DNS traffic, run it like this:

```bash
sshuttle -vr ec2-user@10.1.1.1 \
  -s sshuttle_subnets.txt \
  -X sshuttle_exclude_subnets.txt \
  --ssh-cmd 'ssh -i server.pem'
```

---

## Example Subnet Configurations

### Include Subnets (`sshuttle_subnets.txt`)
Specify the subnets you want to include in the tunnel:

```
10.0.0.0/8
10.1.1.0/16
```

### Exclude Subnets (`sshuttle_exclude_subnets.txt`)
Specify the subnets you want to exclude from the tunnel:

```
192.168.0.0/24
3.3.3.3/32
```

---

