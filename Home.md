Welcome to the Confs wiki!
How To configure DHCP routing via Router,
-IP dhcp pool (pool name)
-network (ip) (sub)
-default Router 192.168.50.1
-ip Dhcp exclude address (start exclude ip) (end exclude ip) 

When selecting more ports on a switch at the samen time 
use 
-interface range fa0/1-(other number)
to give access to ports from vlan
-switchport access vlan (number)
setting a max ammount of users per port 
-switchport poort-security maximum 2 
to keep the same mac adderess use 
-switchport poort-security mac sticky
-switchpoort poort-sec violation shutdown
so the poorts goes down when there is a violation

interface fa0/1 to select interface 
-interfface tunnbel (number of tunnel) 
-ip address (tunnel side 1)
-tunnel source (interface) 
-tunnel destination (tunnel ip 2 side) 
-ip route (lokal ip 2) sub (tunnel ip 2) 
-ip route 0.0.0.0 0.0.0.0 fa0/1