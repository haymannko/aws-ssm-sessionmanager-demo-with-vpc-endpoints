### Install SessionManager Plugin on your laptop
```
https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html
```
```
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"
```
```
sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
```
```
rm -rf session-manager-plugin.pkg 
```
### Drawing
![alt text](ssm(4).png)


### Terraform Outputs
```
Outputs:
# terraform output

instance_ids = {
  "instance01" = "i-0ee7bb327a213989f"
  "instance02" = "i-00ac243c363f355ea"
  "instance03" = "i-0355a83fff14aaa1e"
}
session_manager_commands = {
  "instance01" = "aws ssm start-session --target i-0ee7bb327a213989f"
  "instance02" = "aws ssm start-session --target i-00ac243c363f355ea"
  "instance03" = "aws ssm start-session --target i-0355a83fff14aaa1e"
}
session_manager_role_arn = "arn:aws:iam::730335566159:role/frontend-session-manager-role"
vpc_endpoints = {
  "ec2_messages" = "vpce-0640aa429a6e648ef"
  "ssm" = "vpce-0692ffcdf38740429"
  "ssm_messages" = "vpce-0f4a5553629918afe"
}
```

## To Connect to your private EC2 instances
### To connect to private instance 01
```
$ aws ssm start-session --target i-0ee7bb327a213989f

Starting session with SessionId: dev-user-p8o7uzzsga26b67nul3ax92klu
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:ff:ef:8b:62:a7 brd ff:ff:ff:ff:ff:ff
    inet 10.0.253.247/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
       valid_lft 3015sec preferred_lft 3015sec
    inet6 fe80::4ff:efff:fe8b:62a7/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-247
```
### To connect to private instance 02
```
$ aws ssm start-session --target i-00ac243c363f355ea

Starting session with SessionId: dev-user-k3voyjyz975oaayfcedbiciq68
$ 
$ 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:ff:da:9f:59:d7 brd ff:ff:ff:ff:ff:ff
    inet 10.0.254.202/24 metric 100 brd 10.0.254.255 scope global dynamic enX0
       valid_lft 2829sec preferred_lft 2829sec
    inet6 fe80::ff:daff:fe9f:59d7/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-254-202
```
### To connect to private instance 03
```
$ aws ssm start-session --target i-00ac243c363f355ea

Starting session with SessionId: dev-user-dvo3bsrg8xkijdqgn3dz9ppeka
$ 
$
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 0a:ff:e8:3e:2b:93 brd ff:ff:ff:ff:ff:ff
    inet 10.0.255.216/24 metric 100 brd 10.0.255.255 scope global dynamic enX0
       valid_lft 2337sec preferred_lft 2337sec
    inet6 fe80::8ff:e8ff:fe3e:2b93/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-255-216
```