# ☁️ Virtualização Bare-Metal vs Containerização em Nuvem

Uma das principais finalidades do **cloud-so-app** é permitir a análise comparativa entre a execução em hardware físico local e contêineres virtualizados em provedores Cloud PaaS.

### 📊 Tabela Comparativa de Métricas Reais

| Métrica do Sistema | Execução Local (Windows 11) | Execução Nuvem - Render (Linux) | Execução Nuvem - Railway (Linux) |
| :--- | :--- | :--- | :--- |
| **Plataforma / Kernel** | `win32` (Kernel NT 10.0) | `linux` (Kernel AWS `7.0.0`) | `linux` (Kernel LXC `5.15`) |
| **Isolamento** | Bare-Metal / Processo do Usuário | Contêiner Isolado (Docker/LXC) | Contêiner Isolado (Docker/LXC) |
| **Hostname** | Nome da Máquina Física (`DESKTOP-...`) | Hash do Contêiner (`srv-db2ff...`) | Hash do Contêiner (`5f456e...`) |
| **Núcleos de CPU** | Processador Local (ex: 12 vCPUs) | CPU Virtual Compartilhada (8 vCPUs) | CPU de Datacenter (48 vCPUs) |
| **Memória RAM** | Alocação da Placa-Mãe Local | Quota Limite do Contêiner (~30 GB Host) | Quota Limite do Contêiner (~322 GB Host) |
| **Ecrã / Display** | Placa de Vídeo Física (DirectX/WMI) | *Headless* (Virtual / Sem Display) | *Headless* (Virtual / Sem Display) |

### 💡 Principais Conclusões de SO

1. **Abstração de Hardware:** Em plataformas Cloud PaaS, a aplicação não enxerga o hardware real diretamente, mas sim os limites alocados pela camada de virtualização do contêiner.
2. **Tempo de Atividade (*Uptime*):** O *uptime* retornado na nuvem refere-se ao tempo de atividade do nó hospedeiro do datacenter, e não apenas ao contêiner da aplicação.

---