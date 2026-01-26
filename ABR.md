```cisco
hostname ABR
! Area Border Router
! Connects Area 0, Area 1, and Area 2
! Maintains separate LSDBs per area

!===============================
! OSPF Configuration
!===============================
router ospf 1
 router-id 2.2.2.2
 log-adjacency-changes

!===============================
! Static Routing
!===============================
ip route 0.0.0.0 0.0.0.0 10.0.0.1
! Default route toward ASBR

!===============================
! Interface Configuration
!===============================
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 ! Backbone link to ASBR

interface Serial0/2/0
 ip address 10.0.0.5 255.255.255.252
 ip ospf 1 area 1
 ! WAN link to Area 1 router

interface Serial0/2/1
 ip address 10.0.0.9 255.255.255.252
 ip ospf 1 area 2
 ! WAN link to Area 2 router

interface Vlan1
 no ip address
 shutdown
 ! Default VLAN not used
