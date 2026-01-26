```cisco
hostname Area1R
! Area 1 Internal Router
! Advertises Area 1 LAN networks into OSPF

!===============================
! OSPF Configuration
!===============================
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes

!===============================
! Static Routing
!===============================
ip route 0.0.0.0 0.0.0.0 10.0.0.4
! Default route toward ABR

!===============================
! Interface Configuration
!===============================
interface GigabitEthernet0/0
 ip address 192.168.20.1 255.255.255.128
 ip ospf 1 area 1
 ip nat inside
 duplex auto
 speed auto
 ! Area 1 LAN subnet A

interface GigabitEthernet0/1
 ip address 192.168.20.129 255.255.255.128
 ip ospf 1 area 1
 ip nat inside
 duplex auto
 speed auto
 ! Area 1 LAN subnet B

interface Serial0/3/0
 ip address 10.0.0.6 255.255.255.252
 ip ospf 1 area 1
 ip nat outside
 clock rate 2000000
 ! WAN link to ABR

interface Vlan1
 no ip address
 shutdown
 ! Default VLAN not used
