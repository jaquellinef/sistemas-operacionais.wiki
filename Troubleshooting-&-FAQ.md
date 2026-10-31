Guia unificado para diagnóstico e solução de problemas comuns durante o desenvolvimento local e deploy nas plataformas Render e Railway.

1. Conexão e Portas (EADDRINUSE / Timeout)
Problema: O servidor falha ao iniciar com EADDRINUSE: address already in use :::3000 ou entra em timeout de health check na nuvem.

Causa: Porta estática configurada no código (3000). Plataformas PaaS atribuem a porta dinamicamente via process.env.PORT.

Solução:
const PORT = process.env.PORT || 3000;

app.listen(PORT, '0.0.0.0', () => {
  console.log(`[cloud-so-app] Servidor ativo na porta ${PORT}`);
});

2. Permissões e Comandos no Linux (EACCES / Erro 500)
Problema: Erros EACCES ou crash ao coletar métricas de CPU, disco ou processos.

Causa: O contêiner de nuvem executa em ambiente Linux restrito (sem privilégios de root) e sem utilitários do Windows (PowerShell).

Solução: Substitua chamadas de terminal por módulos nativos do Node.js e adicione blocos defensivos com valores de fallback:

3. Interface em Branco e Arquivos Estáticos (public/ / 404)
Problema: O navegador carrega apenas o JSON (/api/metrics), exibe tela em branco ou retorna erro 404 nos arquivos .css e .js.

Causa: Pasta public/ não rastreada pelo Git, sensibilidade de caixa no Linux (Public vs public), ou declaração do middleware estático abaixo das rotas.

Solução: No server.js, declare o middleware da pasta public com caminho absoluto antes das rotas:

4. Sincronização de Código e Git (non-fast-forward)
Problema: O comando git push é rejeitado ou o Railway/Render continua executando um commit antigo.

Causa: O histórico remoto do GitHub possui alterações mais recentes que o ambiente local, ou o webhook de deploy automático não disparou.

Solução:

a)Sincronize o histórico local antes de enviar: git pull origin main --rebase & git push origin main;
b)Caso o painel do Railway/Render continue desatualizado, acesse a aba Deployments no painel da plataforma e clique em Redeploy.