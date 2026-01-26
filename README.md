<h1>🌐 Multi-Area OSPF Lab</h1>

<h2>Project Overview</h2>
<p>This lab is designed to gain a practical and conceptual understanding of <strong>Multi-Area OSPF (Open Shortest Path First)</strong>, a scalable link-state routing protocol widely used in enterprise networks.</p>
<p>While small networks can operate using a single OSPF area, larger and more realistic enterprise environments require <strong>multiple OSPF areas</strong> to improve scalability, reduce LSA flooding, and optimize routing performance. Multi-Area OSPF introduces a hierarchical design using <strong>Area 0 (the backbone)</strong>, along with <strong>Area Border Routers (ABRs)</strong> and <strong>Autonomous System Boundary Routers (ASBRs)</strong>.</p>

<h2>Objective</h2>
<ul>
    <li>Understand how Multi-Area OSPF establishes routing across hierarchical areas.</li>
    <li>Configure OSPF Area 0, Area 1, and Area 2.</li>
    <li>Identify and implement ABR and ASBR roles.</li>
    <li>Advertise internal LAN networks into OSPF.</li>
    <li>Inject and propagate a default route from an external network.</li>
    <li>Observe inter-area routing behavior and LSA propagation.</li>
    <li>Gain experience with Cisco IOS OSPF configuration and troubleshooting.</li>
</ul>

<h2>IP Addressing & Subnetting</h2>
<pre>
| Network            | IP Range              | Subnet Mask        | Description                                  |
|------------------- |---------------------- |------------------- |----------------------------------------------|
| Area 1 LAN-A       | 192.168.20.0/25       | 255.255.255.128   | Area 1 internal LAN segment                  |
| Area 1 LAN-B       | 192.168.20.128/25     | 255.255.255.128   | Area 1 internal LAN segment                  |
| Area 2 LAN-A       | 192.168.10.0/25       | 255.255.255.128   | Area 2 internal LAN segment                  |
| Area 2 LAN-B       | 192.168.10.128/25     | 255.255.255.128   | Area 2 internal LAN segment                  |
| Area 0 Backbone    | 10.0.0.0/30           | 255.255.255.252   | Backbone link (ASBR ↔ ABR)                   |
| Area 1 WAN         | 10.0.0.4/30           | 255.255.255.252   | ABR ↔ Area 1 router                          |
| Area 2 WAN         | 10.0.0.8/30           | 255.255.255.252   | ABR ↔ Area 2 router                          |
| External ISP Link  | 203.0.113.0/30        | 255.255.255.252   | ISP connectivity via ASBR                   |
</pre>

<img width="900" height="737" alt="OSPF config" src="https://github.com/user-attachments/assets/c7875c67-624f-4ec1-bb88-d72aec0d9d2f" />


<div class="img-caption">Hierarchical Multi-Area OSPF topology showing Area 0, Area 1, Area 2, ABR, and ASBR.</div>

<h2>How the Multi-Area OSPF Lab Works</h2>
<p>This lab demonstrates how OSPF scales using a hierarchical multi-area design and exchanges routing information between areas:</p>
<ul>
    <li><strong>Forming OSPF adjacencies:</strong> Routers establish neighbor relationships and exchange LSAs within their respective areas.</li>
    <li><strong>Link-state protocol:</strong> OSPF builds a complete topology view per area and calculates best paths using the SPF algorithm.</li>
    <li><strong>Area hierarchy:</strong> Area 0 acts as the backbone, and all inter-area traffic must traverse it.</li>
    <li><strong>ABR operation:</strong> The ABR maintains separate LSDBs per area and generates summary LSAs between areas.</li>
    <li><strong>ASBR operation:</strong> The ASBR injects a default route from an external ISP into the OSPF domain.</li>
    <li><strong>Forwarding traffic:</strong> Traffic between Area 1 and Area 2 flows through the ABR and Area 0 following OSPF path selection.</li>
    <li><strong>Use case:</strong> Multi-Area OSPF is commonly used in large enterprise campus networks and service provider cores.</li>
    <li><strong>Convergence:</strong> OSPF converges faster than distance-vector protocols but scales efficiently when areas are used properly.</li>
</ul>

<h2>Testing & Validation</h2>

<h3>1. OSPF Neighbor Adjacencies</h3>
<img width="771" height="1025" alt="ospf database" src="https://github.com/user-attachments/assets/e6cd6fa4-2842-4abc-b045-8d32b3834387" /><div class="img-caption">Verification of OSPF neighbor adjacencies showing FULL state between routers.</div>

<h3>2. Inter-Area Ping & Traceroute</h3>
<img width="608" height="790" alt="Working Pings to the ASBR   ISP" src="https://github.com/user-attachments/assets/c8c20b4c-c5a7-42f7-9fdb-9fbbfcafee03" /><div class="img-caption">Successful ping and traceroute between Area 1 and Area 2 hosts confirms correct inter-area routing.</div>

<h3>3. Show OSPF Routes</h3>
<img width="641" height="160" alt="ABR OSPF routes" src="https://github.com/user-attachments/assets/a761871f-ae38-4745-a208-4b6beaea42e4" />

<img width="715" height="223" alt="InterArea OSPF" src="https://github.com/user-attachments/assets/9633f364-6e06-4488-87e6-43cc2c37ec75" /><div class="img-caption">Inspection of intra-area (O), inter-area (O IA), and external (O*E2) routes learned via OSPF.</div>

<h3>4. Show Routing Table</h3>
<img width="759" height="476" alt="ASBR routes" src="https://github.com/user-attachments/assets/e8bedd19-eedd-4ecc-adac-576cc2e3ea8c" /><div class="img-caption">Confirmation that OSPF-learned routes and the default route are installed in the routing table.</div>
