# PacketTracer_Begginer_to_Advanced

Notas e ficheiros `.pkt` dos exercícios que tenho feito no Cisco Packet Tracer para treinar redes de raiz. A ideia é ir acumulando cenários simples até coisas mais chatas de diagnosticar.

## Labs

- `01-rede-local-ping` — Dois PCs num switch, IPs estáticos, `ping` e leitura de ARP/ICMP em Simulation.
- `02-router-duas-redes` — Ligação entre `192.168.10.0/24` e `192.168.20.0/24` via router, gateways e `no shutdown`.
- `03-dhcp-relay` — Servidor DHCP na `.10.0`, `ip helper-address` no router e renovação nos clientes.
- `04-vlans-isolamento` — VLAN 10 e 20 no mesmo switch em portas access; confirmei que o ping entre elas falha.
- `05-router-on-a-stick` — Trunk 802.1Q e sub-interfaces `dot1Q` para voltar a falar entre VLANs.
- `06-ospf` — Dois routers com OSPF (`area 0`) e validação em `show ip route` (depois de lembrar o modo `#` / `do`).
- `07-acl-standard` — ACL `BLOQUEIA_PC0` aplicada em `Gi0/0` para cortar um host sem tirar o resto da rede.
- `08-nat-pat` — Overload na interface com `show ip nat translations` a mostrar vários IPs internos no mesmo IP de saída.

## Estrutura de cada pasta

- `topologia.pkt` — ficheiro do Packet Tracer
- `notas.txt` — o que montei, o que falhou e o comando que usava para validar

