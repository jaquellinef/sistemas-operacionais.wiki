# 🛠️ Troubleshooting & FAQ — cloud-so-app

Guia unificado para diagnóstico e solução de problemas comuns durante o desenvolvimento local e o deploy nas plataformas **Render** e **Railway**.

---

## 📋 Sumário
1. [Conexão e Gestão de Portas (`EADDRINUSE` / Timeout)](#1-conexão-e-gestão-de-portas-eaddrinuse--timeout)
2. [Permissões e Execução no Linux (`EACCES` / Erro 500)](#2-permissões-e-execução-no-linux-eacces--erro-500)
3. [Interface Gráfica e Arquivos Estáticos (`public/` / 404 / JSON Direct)](#3-interface-gráfica-e-arquivos-estáticos-public--404--json-direct)
4. [Sincronização do Git e Deploy Desatualizado (`non-fast-forward`)](#4-sincronização-do-git-e-deploy-desatualizado-non-fast-forward)
5. [FAQ — Perguntas Frequentes](#5-faq--perguntas-frequentes)

---

## 1. Conexão e Gestão de Portas (`EADDRINUSE` / Timeout)

* **Sintoma:** O aplicativo encerra com `Error: listen EADDRINUSE: address already in use :::3000` ou o provedor falha na verificação de saúde (*health check*) por tempo limite.
* **Causa:** Definir uma porta estática no código (`3000`). Plataformas de nuvem PaaS atribuem dinamicamente uma porta para o contêiner através da variável de ambiente `process.env.PORT`.
* **Solução:**
  1. No `server.js`, certifique-se de usar a porta dinâmica fornecida pelo ambiente com um *fallback* local:
     ```javascript
     const PORT = process.env.PORT || 3000;
     ```
  2. Garanta que o servidor escute em todas as interfaces do contêiner Linux (`0.0.0.0`):
     ```javascript
     app.listen(PORT, '0.0.0.0', () => {
       console.log(`[cloud-so-app] Servidor ativo na porta ${PORT}`);
     });
     ```

---

## 2. Permissões e Execução no Linux (`EACCES` / Erro 500)

* **Sintoma:** Exceções do tipo `Command failed`, `EACCES` ou erro HTTP 500 ao tentar coletar métricas no endpoint `/api/metrics`.
* **Causa:** Contêineres de nuvem rodam sob usuários não-root em ambiente Linux *headless*. Comandos de terminal exclusivos do Windows (como PowerShell) ou chamadas de sistema sem tratamento falham no ambiente convidado.
* **Solução:**
  1. Priorize módulos e APIs nativas do Node.js:
     * **Memória e SO:** `os.totalmem()`, `os.freemem()`, `os.cpus()`, `os.platform()`.
     * **Armazenamento:** `fs.statfsSync('/')`.
  2. Adicione tratamento defensivo com blocos `try...catch` e valores de retorno padrão:
     ```javascript
     // Exemplo defensivo para métricas do sistema
     try {
       const stats = fs.statfsSync('/');
       // Processa métricas de disco...
     } catch (err) {
       console.error('Aviso: falha na leitura de disco no Linux', err.message);
       // Retorna objeto com valores de fallback seguros
     }
     ```

---

## 3. Interface Gráfica e Arquivos Estáticos (`public/` / 404 / JSON Direct)

* **Sintoma:** A raiz do site (`/`) redireciona automaticamente para o JSON (`/api/metrics`), exibe uma tela em branco ou retorna erro `404` nos arquivos `.css` e `.js`.
* **Causa:** 
  * A pasta `public/` foi ignorada pelo Git e não subiu para o repositório remoto.
  * Incompatibilidade de caixa (*Case Sensitivity*) entre Windows (`Public`) e Linux (`public`).
  * O middleware estático foi declarado abaixo das rotas principais no `server.js`.
* **Solução:**
  1. No `server.js`, declare o middleware da pasta `public` usando caminho absoluto **no topo do arquivo**:
     ```javascript
     const path = require('path');

     // Servir estáticos no topo antes das rotas da API
     app.use(express.static(path.join(__dirname, 'public')));

     app.get('/', (req, res) => {
       res.sendFile(path.join(__dirname, 'public', 'index.html'));
     });
     ```
  2. Verifique se os arquivos estão sendo rastreados pelo Git no terminal:
     ```bash
     git ls-files public/
     ```
  3. Caso a listagem venha vazia, force a inclusão e envie para o repositório:
     ```bash
     git add -f public/
     git commit -m "fix: inclusão forçada dos arquivos estáticos do dashboard"
     git push origin main
     ```

---

## 4. Sincronização do Git e Deploy Desatualizado (`non-fast-forward`)

* **Sintoma:** O comando `git push` é rejeitado com a mensagem `! [rejected] main -> main (non-fast-forward)` ou o Render/Railway continua executando um commit antigo.
* **Causa:** O repositório remoto contém alterações que não estão sincronizadas com o seu ambiente local, ou o webhook de atualização automática do provedor não disparou.
* **Solução:**
  1. Rebaseie seu histórico local com o repositório remoto antes de enviar:
     ```bash
     git pull origin main --rebase
     git push origin main
     ```
  2. Se houver divergências irrecuperáveis no histórico, envie a versão local atualizada:
     ```bash
     git push origin main --force
     ```
  3. No painel do **Railway** ou **Render**, acesse a aba **Deployments** e clique em **Redeploy** para garantir o build da versão mais recente.

---

## 5. FAQ — Perguntas Frequentes

| Pergunta | Resposta Técnica |
| :--- | :--- |
| **Por que a página demora quase 1 minuto no 1º acesso no Render?** |
| No plano gratuito (*Free Tier*), o Render coloca o contêiner em modo de hibernação (*Cold Start*) após 15 minutos sem uso. O primeiro acesso "desperta" o serviço automaticamente. 
| **Por que GPU, áudio e bateria exibem 'Virtualizado' ou 'Headless'?** |
 Contêineres PaaS executam em máquinas virtuais sem placas de hardware físicas. A aplicação detecta o ambiente em nuvem e substitui leituras diretas por dados representativos de contêiner. |
| **Como garantir a detecção correta da nuvem no dashboard?** | 
O código checa as variáveis globais injetadas pelos provedores no `server.js`, como `process.env.RENDER` ou `process.env.RAILWAY_STATIC_URL`. |
| **Como verificar se a pasta `public` subiu para o GitHub?**| 
 Acesse `https://github.com/nick_no_github/cloud-so-app` pelo navegador ou rode `git ls-files public/` no terminal. Os arquivos `index.html`, `style.css` e `app.js` devem figurar na listagem. |