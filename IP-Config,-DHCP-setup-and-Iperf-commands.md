The iperf tests are used to check network characteristics:<br>
ifconfig eth5 down    // done to remove the current IP settings on the interface<br>
<br>
ifconfig eth5 192.168.99.14 netmask 255.255.255.0 up<br>
route add default gw 192.168.99.254    // all packets will now we routed to this address
<br>

<br>
<h3>Settings for interfaces </h3>
server 1<br>
192.168.10.1  netmask 255.255.255.0<br>
route add default gw 192.168.10.3<br><br>
server 2<br>
192.168.10.2  netmask 255.255.255.0<br>
route add default gw 192.168.10.3<br><br>
router<br>
eth5    192.168.10.3  netmask 255.255.255.0<br>
route add default gw 192.168.30.1<br>
eth6    192.168.30.1  netmask 255.255.255.0<br><br>
client<br>
192.168.30.2  netmask 255.255.255.0<br>
route add default gw 192.168.30.1<br><br>

<h3>Installing and configuring DHCP</h3><br>
<a href=https://help.ubuntu.com/lts/serverguide/dhcp.html>info</a><br>
installing dhcp server<br>
sudo apt-get install isc-dhcp-server<br>
Below is the contemt that we can put in the file<br>
minimal sample /etc/dhcp/dhcpd.conf<br>
default-lease-time 600;<br>
max-lease-time 7200;<br><br>

subnet 192.168.1.0 netmask 255.255.255.0 {
 range 192.168.1.150 192.168.1.200;
 option routers 192.168.1.254;
 option domain-name-servers 192.168.1.1, 192.168.1.2;
 option domain-name "mydomain.example";
}
<h3>IPERF3</h3><br>
For more <a href http://openmaniak.com/iperf.php>info</a><br>
iperf -c 10.1.1.1  // run this on the client the IP is of the server<br>
iperf -s  //run this on the server 

bi-directional bandwidth measurement<br>
iperf -c 10.1.1.1 -d<br>
TCP Window size<br>
iperf -c 10.1.1.1 -w 2000 <br>

<h3>TCPDump</h3><br>
tcpdump takes the first 96 bytes from the packet but we want the full packet.

tcpdump -s0 -i eth6 -(n)vv -w month_date_Xmbps_RTT_Loss.cap
tcpdump -s0 -i eth6 -vv  src 1.1.1.1<br>
tcpdump -s0 -i eth6 -vv  dst 2.2.2.2<br>
tcpdump -s0 -i eth6 -vv  port 22<br>
tcpdump udp and port 22<br>


<h3>MiddleBox Netem and tc</h3><br>

Set bottleneck bandwidth 1, 2, 4, 8, 16, 32, 64
Set latency 25ms, 50ms, 100ms, 150ms, 200ms
Loss 1% 2% 4%

Initial tests     8 mbps 1 ms 0% for QUIC and TCP alone and together
Find bytes /sec and packets /sec in both direction
Try to create a CDF -- 

