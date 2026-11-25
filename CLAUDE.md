# CLAUDE.md ê¢â¬â auditoria-seguranca

Kit/guia de seguranêÂ§a do ARCKHê (23/10/2026): como atualizar cada camada, como auditar com `audita.sh` (teste de conexêÂ£o real, nêÂ£o altera nada; êÂ© levantamento, nêÂ£o certificado), caso real (eMudhra) e PHP2Shell.

- Repo: `linnoff88-dev/auditoria-seguranca` (pêÂºblico). Commits com autor `linnoff88-dev <linnoff88-dev@gmail.com>`.
- Guia: `guia/index.html` (PT, fonte) + `guia/en/` + `guia/es/`; GitHub Pages por Actions (`.github/workflows/pages.yml`). Push de mudanêÂ§a no workflow: por SSH (`git push git@github.com:linnoff88-dev/auditoria-seguranca.git main`).
- VersêÂ£o: arquivo `VERSION` êÂ© a fonte; `python3 ferramentas/versao.py X.Y.Z` atualiza audita.sh, capa/rodapêÂ© do guia (`data-v`) e README. CHANGELOG.md êÂ  mêÂ£o.
- `audita.sh` **nêÂ£o altera nada**: nunca instalar, alterar ou gravar nada nas mêÂ¡quinas auditadas (mas executa as ferramentas que testa). Estados EXPOSTO / protegido / SEM TESTE / VERIFIQUE / REINICIE.
- **Teste que nêÂ£o terminou ou nêÂ£o prova nada = SEM TESTE e saêÂ­da ê¢â°Â  0** (1.1.2): SSH ê¢â°Â  0/1/2/3, container sem shell/sem ferramenta/timeout/sem `__FIM_SONDA__`, `php -v` vazio, find cortado, docker sem permissêÂ£o. "protegido" sêÂ³ por cêÂ³digo/mensagem de verificaêÂ§êÂ£o (curl 60/51, wget 5) ou, no busybox, pela lista do sistema sem a raiz daquela cadeia ê¢â¬â nunca por deduêÂ§êÂ£o (site de controle abriu, palavra "certif" na mensagem). SaêÂ­da 0 vale sêÂ³ dentro do escopo impresso.
- **Executar binêÂ¡rio achado no disco sêÂ³ se `ok_exec` aprovar** (arquivo, cada link e cada pasta do root/dono, sem gravaêÂ§êÂ£o de outros; grupo pessoal aceito); com root, binêÂ¡rio de usuêÂ¡rio roda via `runuser` como o dono. Guardar `$?` numa variêÂ¡vel ANTES de qualquer `echo`; variêÂ¡veis das funêÂ§êÂµes do host com `local` (os laêÂ§os usam `p`, `n`, `d`).
- Mudou o `audita.sh` ê¢â â `bash testes/roda.sh` (stubs, sem rede) tem de dar 0 falhas, e rodar de verdade `--rapido` comparando os EXPOSTO com a versêÂ£o anterior.
- Nada de IP, hostname ou nome de cliente no repo (caso real anonimizado). Lista de servidores (`servidores.txt`) fica fora do git.
- Fatos sêÂ³ de fontes oficiais (php.net, Mozilla, Google, emudhra.we-have-a-problem.com, SOCRadar). NêÂ£o citar vêÂ­deos de terceiros.
- Mudou o PT ê¢â â retraduzir EN/ES com `ARCKHê-traduz` e conferir.

## O processo, do inêÂ­cio ao fim

Ver a seêÂ§êÂ£o de mesmo nome no [README.md](README.md).

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule at the TOP of the Lessons section below, so it never happens again.

## Lessons

- NêÂ£o editar o `audita.sh` enquanto ele roda (o bash lêÂª o arquivo aos poucos): testar sempre numa cêÂ³pia. (23/10/2026)
- No Linux o Go segue a lista do sistema: Go 1.26.3 conectou com lista antiga (`SSL_CERT_FILE`) e recusou com a nova. (23/10/2026)
- Deno/Bun saem com cêÂ³digo 1 tanto em erro de certificado quanto de DNS: o teste sai com 10/11/12 prêÂ³prios. (23/10/2026)

- `grep` do nome da raiz em `/etc/ssl/certs/ca-certificates.crt` nunca casa (PEM sem cabeêÂ§alho de texto); sêÂ³ o `cacert.pem` do certifi tem `# Subject:`. Teste conexêÂ£o real. (23/10/2026)
- `echo "$(teste) $(r $?)"` pega o `$?` errado: guardar o cêÂ³digo numa variêÂ¡vel logo depois do teste. (23/10/2026)
- Testar as DUAS cadeias (G3 e AAA): vêÂ¡rias ferramentas recusam uma e aceitam a outra. (23/10/2026)
- `certifi` em `/usr/lib/python3/dist-packages` (pacote Debian/Ubuntu) aponta para a lista do sistema: versêÂ£o antiga ali nêÂ£o êÂ© exposiêÂ§êÂ£o. (23/10/2026)
- Node: `--use-openssl-ca` bloqueou as duas cadeias com o sistema atualizado; `--use-system-ca` nêÂ£o (soma as listas). (23/10/2026)
