
<div align="center">

# 👨‍💻 Matheus Cordeiro

### 🔐 Cybersecurity | Blue Team | SOC Analyst 

**Cibersegurança com foco em defesa de redes, monitoramento de ameaças e resposta a incidentes.**

![Blue Team](https://img.shields.io/badge/Blue%20Team-Defensive%20Security-0078D4?style=for-the-badge&logo=shield&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Systems-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Information%20Security-00C853?style=for-the-badge&logo=hackthebox&logoColor=white)

</div>

---

## 🧠 Sobre mim

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=16&duration=1800&pause=700&color=00FF41&center=true&vCenter=true&width=700&height=100&lines=root%40cybersecurity%3A~%23+whoami;Initializing+Cybersecurity+Environment...;Identity%3A+Blue+Team;Mission%3A+Network+Defense;Status%3A+Learning+%26+Building" />
</p>

Estou construindo minha experiência por meio de estudos, laboratórios práticos e projetos documentados.

Meu objetivo é desenvolver as competências necessárias para atuar em cibersegurança, contribuindo para o monitoramento de ambientes, identificação de atividades suspeitas, análise de alertas e resposta inicial a incidentes.

Acredito que segurança vai além das ferramentas

- 🔵 Foco principal: Blue Team e SOC
- 🛡️ Interesses: monitoramento, análise de logs, detecção de ameaças e hardening
- 🌐 Fundamentos: redes, protocolos, sistemas operacionais e segurança de infraestrutura
- 🧪 Prática: laboratórios controlados, simulações e documentação técnica
- 📚 Atualmente: desenvolvendo um portfólio prático de Cibersegurança com 5 projetos principais.

## 🗂️ Portfólio de Cibersegurança

Meu portfólio está organizado em **5 repositórios principais**, cobrindo diferentes domínios da segurança da informação.

### 🛡️ 01. Laboratório de SOC (Detecção e Resposta)

[![Repository](https://img.shields.io/badge/GitHub-homelab--network--defense-181717?style=for-the-badge&logo=github)](https://github.com/matheuscordeiro-cyber/homelab-network-defense)
 
Ambiente isolado e segmentado para simular ataques e validar a capacidade de detecção.
 
### Ferramentas
 
| Camada | Ferramenta | Função |
|---|---|---|
| Infraestrutura | **VMware** | Virtualização, VLANs, DMZ e segmentação de rede |
| Perímetro | **pfSense** | Firewall, ACLs e controle de tráfego |
| Rede | **Suricata** | IDS/IPS e detecção de ameaças |
| SIEM | **Wazuh** | Coleta de logs, correlação e monitoramento |
| SIEM (mercado) | **Splunk Free / Microsoft Sentinel** | Ingestão de logs, consultas (SPL/KQL), dashboards e alertas |
| Endpoint | **Sysmon** | Telemetria detalhada de endpoints Windows |
| EDR | **Wazuh Active Response / Microsoft Defender for Endpoint (trial)** | Detecção e resposta em endpoints |
| Threat Intel / IR | **MISP + TheHive** | Compartilhamento de IOCs e gestão de incidentes |
| DFIR | **Velociraptor** | Coleta forense e threat hunting |
| Análise de tráfego | **Wireshark / tcpdump** | Inspeção de pacotes e investigação de rede |
| Engenharia de detecção | **Sigma** | Criação e versionamento de regras de detecção |
| Validação | **Purple Team** | Simulação ofensiva integrada à melhoria defensiva |
 
### 🏢 Active Directory e Windows corporativo
 
- **Domínio AD no laboratório:** Domain Controller, estações Windows ingressadas no domínio, usuários, grupos e GPOs.
- **Ataques simulados:** password spraying, Kerberoasting, pass-the-hash e enumeração de domínio (BloodHound).
- **Detecção:** eventos do Windows (4624, 4625, 4768, 4769, 4672), telemetria Sysmon e regras Sigma/Wazuh/Splunk para cada técnica.
- **Documentação:** relatório de incidente por ataque, com evidências, linha do tempo e resposta.
### 📧 Análise de phishing e incidentes de e-mail
 
- Análise de cabeçalhos (SPF, DKIM, DMARC), URLs e anexos suspeitos em sandbox.
- Extração de IOCs, registro do caso no TheHive e compartilhamento no MISP.
- Playbook de resposta: triagem, contenção, erradicação e comunicação ao usuário.
### 🗺️ Mapeamento MITRE ATT&CK
 
- Cada detecção e cada ataque simulado mapeado para táticas e técnicas do framework (ex.: T1110, T1558.003, T1550.002).
- Matriz de cobertura no **ATT&CK Navigator** mostrando o que o laboratório detecta e as lacunas restantes.
### 🌐 02. Programação e Automação Defensiva (SOAR & Baixo Nível)

[![Repository](https://img.shields.io/badge/GitHub-cybersec--automation--dev-181717?style=for-the-badge&logo=github)](https://github.com/matheuscordeiro-cyber/cybersec-automation-dev)

- **Enriquecimento de IOCs:** scripts em Python que consultam APIs de reputação (AbuseIPDB para IPs e VirusTotal para hashes SHA-256), reduzindo o tempo de triagem.
- **Resposta automatizada (SOAR):** playbooks que executam contenção lógica (bloqueio de IPs maliciosos) e geram relatórios estruturados em JSON.
- **Automação de triagem de phishing:** script que extrai cabeçalhos, URLs e hashes de anexos de e-mails (`.eml`), enriquece os IOCs e gera um relatório com veredito.
- **Parsing e análise de logs:** ferramentas em Python/Bash que processam logs brutos (`auth.log`, logs web, eventos Windows exportados), detectando anomalias e extraindo métricas.
- **Monitoramento de baixo nível (C / Rust):** ferramentas para inspeção de processos ativos, verificação de integridade de binários e captura de cabeçalhos de rede.
- **Mapeamento ATT&CK:** cada script indica quais técnicas ajuda a detectar ou responder.

### 💻 03. CTF

[![Repository](https://img.shields.io/badge/GitHub-CTF--LAB--Solutions-181717?style=for-the-badge&logo=github)](https://github.com/matheuscordeiro-cyber/CTF-LAB-Solutions)

Cada desafio (Web, Linux, Windows/AD, PrivEsc) é documentado em cinco etapas:
 
1. **Análise da exploração:** passo a passo técnico da vulnerabilidade em ambiente controlado.
2. **Forense e timeline:** rastros em logs e capturas `.pcap`, reconstruindo o ataque do reconhecimento à persistência.
3. **Mapeamento MITRE ATT&CK:** técnicas usadas em cada fase do ataque, com identificadores (ex.: T1190, T1068, T1053).
4. **Remediação e hardening:** correção prática por ajuste de código ou configuração.
5. **Detecção:** regras **Sigma** (logs) e **YARA** (arquivos) para identificar o mesmo ataque no futuro.

### ⚙️ 04. Governança, Risco e Compliance (GRC)

[![Repository](https://img.shields.io/badge/GitHub-Compliance--SEC--Corporation-181717?style=for-the-badge&logo=github)](https://github.com/matheuscordeiro-cyber/Compliance-SEC-Corporation)

- **Gestão de riscos:** inventário de ativos críticos, matriz de riscos (inerente e residual) e planos de tratamento.
- **Gestão de vulnerabilidades:** varreduras com OpenVAS/Nessus nos ativos do laboratório, priorização por severidade (CVSS) e criticidade do ativo, plano de correção com prazos e reteste para validar a correção.
- **Políticas e procedimentos:** Política de Segurança da Informação (PSI), Controle de Acesso e Plano de Resposta a Incidentes.
- **Conformidade e comunicação:** mapeamento entre os controles técnicos do laboratório e os requisitos de normas (ex.: ISO 27001, NIST CSF, LGPD), além de matriz de escalonamento e comunicação de incidentes.
- **Métricas de segurança:** indicadores como MTTD, MTTR, quantidade de vulnerabilidades por severidade e cobertura de detecção ATT&CK.


### 🤖 05. Arquitetura de Defesa em Profundidade (Defense in Depth)

[![Repository](https://img.shields.io/badge/GitHub-Defense--in--Depth--Priority-181717?style=for-the-badge&logo=github)](https://github.com/matheuscordeiro-cyber/Defense-in-Depth-Priority)

| Camada | Controles |
|---|---|
| **Perímetro e segmentação** | Firewall *default deny*, VLANs isoladas, microsegmentação (bloqueio de movimento lateral leste-oeste) e VPN para acesso remoto |
| **Borda e tráfego** | Suricata (IDS/IPS) e WAF (Nginx + ModSecurity com OWASP CRS) protegendo aplicações na DMZ |
| **Hardening e identidade** | CIS Benchmarks (Linux/Windows), gestão de patches, MFA em acessos críticos e hardening de Active Directory (GPOs, modelo de camadas administrativas, política de senhas, LAPS) |
| **Endpoint** | Sysmon, EDR e controle de execução (AppLocker/WDAC) |
| **Criptografia e resiliência** | DNSSEC, HTTPS/TLS, criptografia de disco e backup 3-2-1 com restauração testada |
 
### ☁️ Segurança em nuvem (Azure ou AWS)
 
- **Identidade e acesso:** IAM com privilégio mínimo, MFA e revisão de permissões.
- **Logs e monitoramento:** ingestão de logs de nuvem (Azure Activity/Entra ID ou CloudTrail) no SIEM, com detecções para login suspeito, criação de chaves e mudanças de permissão.
- **Postura:** revisão de configurações expostas (storage público, security groups abertos) com checklist baseado em CIS Benchmarks.


---

## 🧰 Ferramentas e tecnologias

*Ferramentas estudadas, utilizadas ou previstas nos laboratórios do portfólio.*

## <p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=15&duration=1500&pause=600&color=00BFFF&center=true&vCenter=true&width=700&height=100&lines=%5BSYSTEM%5D+Loading+Security+Modules...;%5BNETWORK%5D+Initializing+TCP%2FIP...;%5BSIEM%5D+Loading+Threat+Detection...;%5BLINUX%5D+Accessing+System+Tools...;%5BSTATUS%5D+Modules+Initialized+%3E_" />
</p>


### 🔵 Blue Team, SOC & Monitoramento

![Wazuh](https://img.shields.io/badge/Wazuh-5A3E85?style=for-the-badge&logo=wazuh&logoColor=white)
![Security Onion](https://img.shields.io/badge/Security%20Onion-263238?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=for-the-badge)
![pfSense](https://img.shields.io/badge/pfSense-212121?style=for-the-badge)
![MISP](https://img.shields.io/badge/MISP-Threat%20Intelligence-263238?style=for-the-badge)
![TheHive](https://img.shields.io/badge/TheHive-Incident%20Response-F5A623?style=for-the-badge)
![Sysmon](https://img.shields.io/badge/Sysmon-Telemetry-0078D6?style=for-the-badge)

### 🌐 Redes & Infraestrutura

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-00599C?style=for-the-badge)
![VPN](https://img.shields.io/badge/VPN-34495E?style=for-the-badge)
![Firewall](https://img.shields.io/badge/Firewall-B22222?style=for-the-badge)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

### 💻 Sistemas & Laboratórios

<table>
  <tr>
    <td align="center" width="25%">
      <img src="https://cdn.simpleicons.org/kalilinux" width="100"><br>
      <sub><b>kali</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="https://cdn.simpleicons.org/metasploit" width="100"><br>
      <sub><b>Metasploit</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="https://cdn.simpleicons.org/burpsuite" width="100"><br>
      <sub><b>Burp Suite</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="https://cdn.simpleicons.org/owasp" width="100"><br>
      <sub><b>OWASP</b></sub>
    </td>
  </tr>
</table>

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

### ⚙️ Automação & Desenvolvimento

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

## 📌 Metodologia dos projetos

## <p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=15&duration=1700&pause=700&color=00FF41&center=true&vCenter=true&width=750&height=100&lines=%24+sudo+./start-lab.sh;%5B%2B%5D+Scanning+Repositories...;%5B%2B%5D+Analyzing+Security+Labs...;%5B%2B%5D+Testing+Detection+Rules...;%5BOK%5D+Cyber+Operations+In+Progress" />
</p>

Todas as atividades ofensivas serão realizadas exclusivamente em ambientes próprios, plataformas de treinamento ou sistemas com autorização explícita.

## 📈 Estatísticas do GitHub


<p align="center">
  <img
    src="https://github-readme-stats.vercel.app/api?username=matheuscordeiro-cyber&show_icons=true&theme=tokyonight&hide_border=true"
    width="430"
  />
<p align="center">
  <img
    src="https://streak-stats.demolab.com?user=matheuscordeiro-cyber&theme=tokyonight&hide_border=true"
    width="500"

---

## 🔭 Atualmente

- Desenvolvendo um portfólio técnico com oito projetos de Cibersegurança.
- Aprofundando os fundamentos de operações SOC e Blue Team.
- Praticando análise de tráfego, eventos e logs.
- Construindo laboratórios de monitoramento e defesa.
- Documentando configurações, evidências e resultados.

---

## 🤝 Contato e colaboração

Tenho interesse em trocar conhecimento, colaborar em projetos de segurança defensiva e aprender com a comunidade de Cibersegurança.

**Se você também estuda ou trabalha com Blue Team, SOC ou segurança de redes, vamos conectar!**

<div align="center">

*"᥉ᥱᥴᥙrιtᥡ ι᥉ ᥒ᥆t ᥲ ρr᥆dᥙᥴt, bᥙt ᥲ ρr᥆ᥴᥱ᥉᥉."*

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:050505,50:001f3f,100:00ff9d&height=120&section=footer" />
</p>

</div>
