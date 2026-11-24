# CLAUDE.md â€” auditoria-seguranca

Kit/guia de seguranÃ§a do ARCKHÉ (23/10/2026): como atualizar cada camada, como auditar com `audita.sh` (teste de conexÃ£o real, nÃ£o altera nada; Ã© levantamento, nÃ£o certificado), caso real (eMudhra) e PHP2Shell.

- Repo: `linnoff88-dev/auditoria-seguranca` (pÃºblico). Commits com autor `linnoff88-dev <linnoff88-dev@gmail.com>`.
- Guia: `guia/index.html` (PT, fonte) + `guia/en/` + `guia/es/`; GitHub Pages por Actions (`.github/workflows/pages.yml`). Push de mudanÃ§a no workflow: por SSH (`git push git@github.com:linnoff88-dev/auditoria-seguranca.git main`).
- VersÃ£o: arquivo `VERSION` Ã© a fonte; `python3 ferramentas/versao.py X.Y.Z` atualiza audita.sh, capa/rodapÃ© do guia (`data-v`) e README. CHANGELOG.md Ã  mÃ£o.
- `audita.sh` **nÃ£o altera nada**: nunca instalar, alterar ou gravar nada nas mÃ¡quinas auditadas (mas executa as ferramentas que testa). Estados EXPOSTO / protegido / SEM TESTE / VERIFIQUE / REINICIE.
- **Teste que nÃ£o terminou ou nÃ£o prova nada = SEM TESTE e saÃ­da â‰  0** (1.1.2): SSH â‰  0/1/2/3, container sem shell/sem ferramenta/timeout/sem `__FIM_SONDA__`, `php -v` vazio, find cortado, docker sem permissÃ£o. "protegido" sÃ³ por cÃ³digo/mensagem de verificaÃ§Ã£o (curl 60/51, wget 5) ou, no busybox, pela lista do sistema sem a raiz daquela cadeia â€” nunca por deduÃ§Ã£o (site de controle abriu, palavra "certif" na mensagem). SaÃ­da 0 vale sÃ³ dentro do escopo impresso.
- **Executar binÃ¡rio achado no disco sÃ³ se `ok_exec` aprovar** (arquivo, cada link e cada pasta do root/dono, sem gravaÃ§Ã£o de outros; grupo pessoal aceito); com root, binÃ¡rio de usuÃ¡rio roda via `runuser` como o dono. Guardar `$?` numa variÃ¡vel ANTES de qualquer `echo`; variÃ¡veis das funÃ§Ãµes do host com `local` (os laÃ§os usam `p`, `n`, `d`).
- Mudou o `audita.sh` â†’ `bash testes/roda.sh` (stubs, sem rede) tem de dar 0 falhas, e rodar de verdade `--rapido` comparando os EXPOSTO com a versÃ£o anterior.
- Nada de IP, hostname ou nome de cliente no repo (caso real anonimizado). Lista de servidores (`servidores.txt`) fica fora do git.
- Fatos sÃ³ de fontes oficiais (php.net, Mozilla, Google, emudhra.we-have-a-problem.com, SOCRadar). NÃ£o citar vÃ­deos de terceiros.
- Mudou o PT â†’ retraduzir EN/ES com `ARCKHÉ-traduz` e conferir.

## O processo, do inÃ­cio ao fim

Ver a seÃ§Ã£o de mesmo nome no [README.md](README.md).

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule at the TOP of the Lessons section below, so it never happens again.

## Lessons

- NÃ£o editar o `audita.sh` enquanto ele roda (o bash lÃª o arquivo aos poucos): testar sempre numa cÃ³pia. (23/10/2026)
- No Linux o Go segue a lista do sistema: Go 1.26.3 conectou com lista antiga (`SSL_CERT_FILE`) e recusou com a nova. (23/10/2026)
- Deno/Bun saem com cÃ³digo 1 tanto em erro de certificado quanto de DNS: o teste sai com 10/11/12 prÃ³prios. (23/10/2026)

- `grep` do nome da raiz em `/etc/ssl/certs/ca-certificates.crt` nunca casa (PEM sem cabeÃ§alho de texto); sÃ³ o `cacert.pem` do certifi tem `# Subject:`. Teste conexÃ£o real. (23/10/2026)
- `echo "$(teste) $(r $?)"` pega o `$?` errado: guardar o cÃ³digo numa variÃ¡vel logo depois do teste. (23/10/2026)
- Testar as DUAS cadeias (G3 e AAA): vÃ¡rias ferramentas recusam uma e aceitam a outra. (23/10/2026)
- `certifi` em `/usr/lib/python3/dist-packages` (pacote Debian/Ubuntu) aponta para a lista do sistema: versÃ£o antiga ali nÃ£o Ã© exposiÃ§Ã£o. (23/10/2026)
- Node: `--use-openssl-ca` bloqueou as duas cadeias com o sistema atualizado; `--use-system-ca` nÃ£o (soma as listas). (23/10/2026)
