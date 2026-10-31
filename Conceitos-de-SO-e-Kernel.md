## 📄 Página 2: `Conceitos-de-SO-e-Kernel.md`

# 🧠 Conceitos de Sistemas Operacionais e Kernel

A aplicação **cloud-so-app** interage diretamente com o Kernel do Sistema Operacional hospedeiro. Abaixo estão detalhados os conceitos teóricos e como foram implementados na aplicação.

### 1. Chamadas de Sistema (*System Calls*)

As *System Calls* representam a interface entre o espaço do usuário (*User Space*) e a camada protegida do Kernel (*Kernel Space*).

* **Alocação e Memória:** As chamadas `os.freemem()` e `os.totalmem()` acionam chamadas ao sistema para obter estatísticas do subsistema de memória virtual do Kernel.
  A memória utilizada é calculada dinamicamente via fórmula:
  $$RAM_{\text{USADA}} = RAM_{\text{TOTAL}} - RAM_{\text{LIVRE}}$$
* **Medição de Armazenamento:** No Linux, a função `fs.statfsSync('/')` executa a chamada `statfs(2)` do Kernel para ler o número de blocos e o tamanho dos blocos do sistema de arquivos:
  $$\text{Espaço}_{\text{Total}} = \frac{\text{blocks} \times \text{bsize}}{1024^3} \quad (\text{em } GB)$$

### 2. Gerenciamento de Processos e PCB

Cada instância da aplicação Node.js roda como um processo isolado gerenciado pelo SO:

* **Process Control Block (PCB):** O Kernel mantém uma estrutura de dados PCB para rastrear o `PID` (Process Identifier) retornado por `process.pid`, o consumo de memória Heap da V8 e o estado atual de execução.
* **Quantidade de Processos no SO:** O método `getProcessCount()` executa `powershell` (no Windows) ou `ps aux | wc -l` (no Linux) para contabilizar o número total de tarefas na tabela de processos do Kernel.

### 3. Escalonamento de CPU e Carga Média (*Load Average*)

A chamada `os.loadavg()` retorna um array com a média móvel de processos na fila de execução do escalonador (*Scheduler*) nos intervalos de $1$, $5$ e $15$ minutos:

* No Linux, os valores indicam a demanda de CPU e de operações de E/S (*I/O Wait*).
* Um *Load Average* de $1.00$ em um processador de $1$ núcleo indica $100\%$ de utilização contínua.

---
