```cisco
hostname Area2R
! Area 2 Internal Router
! Advertises Area 2 LAN networks into OSPF

!===============================
! OSPF Configuration
!===============================
router ospf 1
 router-id 4.4.4.4
 log-adjacency-changes

!===============================
! Static Routing
!===============================
ip route 0.0.0.0 0.0.0.0 10.0.0.8
! Default route toward ABR

!===============================
! NAT Configuration
!===============================
ip nat inside source list 1 interface Serial0/3/0 overload

access-list 1 permit 192.168.10.0 0.0.0.127
access-list 1 permit 192.168.10.128 0.0.0.127

!===============================
! Interface Configuration
!===============================
interface GigabitEthernet0/0
 ip address 192.168.10.129 255.255.255.128
 ip ospf 1 area 2
 ip nat inside
 duplex auto
 speed auto
 ! Area 2 LAN subnet B

interface GigabitEthernet0/1
 ip address 192.168.10.1 255.255.255.128
 ip ospf 1 area 2
 ip nat inside
 duplex auto
 speed auto
 ! Area 2 LAN subnet A

interface Serial0/3/0
 ip address 10.0.0.10 255.255.255.252
 ip ospf 1 area 2
 ip nat outside
 clock rate 2000000
 ! WAN link to ABR

interface Vlan1
 no ip address
 shutdown
 ! Default VLAN not used
