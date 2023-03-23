Create a Rocky 9.1 Base VM following the same steps as before:
run the script and take a snapshot: https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh  

DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw:  
Create a static route on 480-fw such that 480-WAN traffic destined to the BLUE network IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface  
Using an ansible playbook, create the DHCP pool on fw-blue1 code: https://github.com/EnlightenedMint/480Journal/blob/main/ansible/vyos-blue.yml  
Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address. Code:  https://github.com/EnlightenedMint/480Journal/blob/main/480Driver.ps1 + https://github.com/EnlightenedMint/480Journal/blob/main/Modules/480-Utils/480-Utils.psm1  

Provisioning Rocky 1-3 w/ Ansible:

Created a public key for use with vms in xubuntu and pasted into linux.yaml:  
https://github.com/EnlightenedMint/480Journal/blob/main/ansible/inventories/linux.yaml  
Created ansible playbook for rocky:  
https://github.com/EnlightenedMint/480Journal/blob/main/ansible/rocky-playbook.yml  

Provisioning Ubuntu 1-2 w/ Ansible:  
Ran ClonerV2 function through loop twice in driver and followed similar steps for creating ansible playbook. 
Created j2 file for netplan:  https://github.com/EnlightenedMint/480Journal/blob/main/ansible/files/ubuntu/netplan.j2  
Ubuntu Playbook:  https://github.com/EnlightenedMint/480Journal/blob/main/ansible/ubuntu-playbook.yml  
 
