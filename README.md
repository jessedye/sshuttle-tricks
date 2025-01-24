## sshuttle tricks
https://github.com/sshuttle/sshuttle

## Connect to private AWS VPC via AWS SSM with sshuttle tunnel 

aws ssm start-session --target $INSTANCE_ID --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters '{"host":["localhost"],"portNumber":["22"],"localPortNumber":["2022"]}' &

 sshuttle --dns -vr ec2-user@localhost --ssh-cmd "ssh -i key.pem -p 2022 -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" $CIDR &

## Partial DNS forwarding on Mac
scutil
> open
> d.init
> d.add ServerAddresses * 127.0.0.1
> d.add SupplementalMatchDomains example.com example.org
> set State:/Network/Service/com.apple.dns.partial
### verify
> show State:/Network/Service/com.apple.dns.partial
> quit
scutil
### remove
> remove State:/Network/Service/com.apple.dns.partial
> quit

## run sshuttle without DNS

sshuttle -vr ec2-user@10.1.1.1 -s sshuttle_subnets.txt -X sshuttle_exclude_subnets.txt --ssh-cmd '\''ssh -i server.pem'

## example sshuttle_subnets.txt
10.0.0.0/8
10.1.1.0/16

## example exclude subnets.txt
192.168.0.0/24
3.3.3.3/32