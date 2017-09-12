## Capturing Netlink
    ip link add type nlmon 
    ip link set nlmon0 up

Then use regular wireshark on that interface, some basic dissectors are even included.