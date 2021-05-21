coming soon...

# Macvlan
***
`docker network create -d macvlan --subnet=IPv4/24 --gateway=IPv4GatewayIP --subnet=IPv6::/64 --gateway=IPv6::1 -o parent=eth0  -o macvlan_mode=bridge LAN`