
🏠 Infraestrutura de Rede Residencial (Rack 9U)


<img width="1408" height="768" alt="topologia-rack-9u" src="https://github.com/user-attachments/assets/dc0aa74a-b0cb-4e22-9041-a1227eec8b94" />





Este repositório contém a documentação completa, topologia física, plano de endereçamento e ferramentas de monitoramento para a infraestrutura de rede residencial baseada em um Rack de Parede 9U.

📐 Topologia da Rede

A arquitetura segue o fluxo padrão de borda, roteamento, comutação e distribuição estruturada:
Mostrar código
Baixar SVG do diagrama

## 📐 Topologia da Rede

A arquitetura segue o fluxo padrão de borda, roteamento, comutação e distribuição estruturada:

```text
[Internet / ISP] 
       │
       ▼
[Modem ISP (Modo Bridge)]
       │ (Link WAN)
       ▼
[Roteador MikroTik] ──► (DHCP, Firewall, NAT, VLANs)
       │ (Trunk / LAN)
       ▼
[Switch D-Link GGS-1008G (8 Portas Gigabit)]
       ├──► [Patch Panel 24 Portas] ──► Desktop PC (Escritório)
       ├──► Wi-Fi Access Point (Teto / Corredor)
       └──► Smart TV (Sala de Estar)
```



🛠️ Lista de Equipamentos (Hardware)


Componente	Modelo / Especificação	Função na Rede
Gabinete
	Rack de Parede 9U	Acomodação, organização e ventilação dos ativos
Modem
	Fornecido pelo ISP	Conversão de sinal óptico/coaxial (configurado em Bridge)
Roteador
	MikroTik RouterBOARD	Roteamento principal, Firewall, controle de banda e DHCP
Switch
	D-Link GGS-1008G	Comutação Gigabit Ethernet (8 portas) para a rede local
Cabeamento
	Patch Panel 24 Portas	Terminação e organização do cabeamento estruturado (Cat5e/Cat6)
Energia
	Régua PDU 19"	Distribuição elétrica dedicada com proteção para os equipamentos
Wireless
	Access Point Wi-Fi	Cobertura sem fio de alta velocidade para dispositivos móveis


🔌 Mapeamento de Portas (Port Mapping)


Roteador MikroTik

• Porta 1 (WAN): Conexão direta com o Modem do Provedor (ISP).
• Porta 2 (LAN): Uplink para a Porta 1 do Switch D-Link.
• Portas 3–5: Reservadas para gerenciamento local ou failover.

Switch D-Link (8 Portas)

• Porta 1: Uplink vindo do Roteador MikroTik.
• Porta 2: Patch Panel (Porta 01) ➔ Desktop PC (Escritório).
• Porta 3: Access Point Wi-Fi.
• Porta 4: Smart TV (Sala de Estar).
• Portas 5–8: Livres para expansão futura (Câmeras IP, NAS, Servidor).

🌐 Plano de Endereçamento IP (Sugestão)

• Gateway (MikroTik): 192.168.88.1/24
• Switch Gerenciável (se aplicável): 192.168.88.2
• Access Point Wi-Fi: 192.168.88.3
• Range DHCP (Dispositivos): 192.168.88.50 – 192.168.88.200
• IPs Estáticos (Reservas):
	• Desktop PC (Escritório): 192.168.88.10
	• Smart TV (Sala): 192.168.88.20

🐳 Serviços Auxiliares (Opcional)

Caso utilize um Raspberry Pi ou mini-PC conectado ao switch para gerenciar a rede, este repositório inclui um arquivo docker-compose.yml com:
• Uptime Kuma: Monitoramento de disponibilidade (ping) do MikroTik, Switch, AP e dispositivos.
• Pi-hole: Servidor DNS local e bloqueador de anúncios para toda a rede residencial.

Como iniciar o monitoramento:

bash
docker compose up -d
Use o código com cuidado.

📁 Estrutura do Repositório

Mostrar código
Baixar SVG do diagrama

## 📁 Estrutura do Repositório

```text
├── docs/
│   └── topologia-rack-9u.png   # Diagrama visual da instalação
├── configs/
│   └── mikrotik-backup.rsc     # Exportação das regras do RouterOS (sem senhas)
├── docker-compose.yml          # Stack opcional de monitoramento e DNS
└── README.md                   # Esta documentação
```
