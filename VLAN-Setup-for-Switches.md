For each switch, do the following:

```
Config -> VLAN Database
Add all VLANS- Include a name and corresponding number (10,20,30...)
Go under each port that will be used (FastEthernet, Giga). 

For connecting to PCs, use Access. This will normally be the FastEthernet wire connections. 
Check off only the VLAN that corresponds to that set of PCs. Continue for each FastEthernet set. 
(FastEthernet1 -> Check 10, FastEthernet2 -> Check 20)

For connecting to other switches, use Trunk. This will normally be the GigabitEthernet wire connections. 
Check off all VLANS for each set of connections, as opposed to just one.