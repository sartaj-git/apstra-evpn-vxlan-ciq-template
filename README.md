# Apstra EVPN-VXLAN CIQ Template

Enterprise Customer Information Questionnaire (CIQ) template used for **EVPN-VXLAN fabrics** deployed with Juniper Apstra.

## Features

• Simplified 8-sheet CIQ design
• Auto VNI generation
• VLAN → VNI mapping formulas
• Underlay IP planning
• Server connectivity validation
• Firewall / external routing planning
• QoS requirements sheet

Supports data center fabrics using:

* EVPN control plane
* VXLAN overlay
* Spine-Leaf topology

## Workbook Sheets

1. Fabric_Info
2. Underlay_Design
3. Overlay_Tenant_Design
4. Server_Connectivity
5. External_Routing_Firewall
6. Infrastructure_Services
7. QoS_Requirements
8. Misc_Requirements
9. Validation_Lists (hidden)

## Download

Download the Excel template:

`Apstra_Advanced_CIQ_Template.xlsx`

## Usage

1. Fill **Fabric_Info** first
2. Define underlay IPs in **Underlay_Design**
3. Add tenants in **Overlay_Tenant_Design**
4. Map servers in **Server_Connectivity**

The template automatically generates:

• L2VNIs
• L3VNIs
• Route Targets
• Route Distinguishers

## Technologies

* EVPN
* VXLAN
* BGP underlay
* Spine-Leaf architecture
