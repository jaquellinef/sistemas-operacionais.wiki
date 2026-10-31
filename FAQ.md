<html>
<body>
<!--StartFragment--><html><head></head><body>
Pergunta | Causa / Solução Técnica
-- | --
Por que a página demora quase 1 minuto no 1º acesso do Render? | O plano gratuito desliga a aplicação após 15 min sem uso (Cold Start). O primeiro acesso reativa o contêiner automaticamente.
Por que a GPU, áudio e bateria mostram 'Virtualizado' ou 'Headless'? | Contêineres em nuvem não possuem hardware físico dedicado. A aplicação detecta o ambiente PaaS e ajusta as métricas exibidas.
Como garantir a detecção correta da nuvem no dashboard? | O código deve checar as variáveis injetadas pelas plataformas, como process.env.RENDER ou process.env.RAILWAY_STATIC_URL.
Como verificar se os arquivos da pasta public estão no Git? | Execute git ls-files public/ no terminal. Se nenhum arquivo for listado, execute git add -f public/.

</body></html><!--EndFragment-->
</body>
</html>