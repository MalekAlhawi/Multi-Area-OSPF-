
```cisco
hostname ASBR
! Autonomous System Boundary Router
! OSPF Backbone (Area 0)
! Provides external ISP connectivity and injects a default route

!===============================
! OSPF Configuration
!===============================
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 default-information originate
 ! Inject default route into OSPF

!===============================
! Static Routing
!===============================
ip route 0.0.0.0 0.0.0.0 203.0.113.1
! Default route toward ISP

!===============================
! Interface Configuration
!===============================
interface GigabitEthernet0/0
 no ip address
 ip ospf 1 area 0
 shutdown
 ! Unused interface

interface GigabitEthernet0/1
 ip address 203.0.113.2 255.255.255.252
 duplex auto
 speed auto
 ! External WAN link to ISP

interface GigabitEthernet0/2
 ip address 10.0.0.1 255.255.255.252
 ip ospf 1 area 0
 duplex auto
 speed auto
 ! Backbone link to ABR

interface Vlan1
 no ip address
 shutdown
 ! Default VLAN not used
