# ðŸ›¡ï¸ auditoria-seguranca

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![GRAVE: atualize seus sistemas](guia/assets/banner.jpg)](https://inematds.github.io/auditoria-seguranca/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

**Guia v1.1.2 Â· atualizado em 23/10/2026** <!-- versao: ferramentas/versao.py -->

## O que Ã©

Este Ã© um guia de seguranÃ§a para quem tem servidor, site, automaÃ§Ã£o ou agente de IA rodando. Em outubro de 2026 vieram duas notÃ­cias graves juntas: vazaram as chaves secretas de 8 certificados da certificadora eMudhra (uma delas era literalmente o nÃºmero 4), e uma falha no PHP, chamada PHP2Shell, deixa invadir sites sem senha. O guia mostra como testar se cada ferramenta ainda estÃ¡ exposta, com um script que nÃ£o instala nem altera nada (sÃ³ executa os testes), e como atualizar cada camada. Precisa sÃ³ de um terminal na mÃ¡quina que vocÃª quer conferir.

## ðŸ“– Guia de uso

Guia completo (o que houve, como auditar, como atualizar, caso real, PHP2Shell, rotina): **https://inematds.github.io/auditoria-seguranca/guia/**

## Teste em 10 segundos

```bash
curl https://dv-g3b-emudhra.we-have-a-problem.com/
curl https://dv-g3b-aaa-emudhra.we-have-a-problem.com/
# "SSL certificate problem" = protegido Â· mostrou a pÃ¡gina = EXPOSTO
```

O navegador jÃ¡ estÃ¡ protegido. curl antigo, Python (certifi), Node, Deno, Bun, Java, Go, Docker, n8n e agentes de IA tÃªm lista prÃ³pria de certificados (ou seguem a do sistema/container) e precisam de correÃ§Ã£o prÃ³pria.

## âš  Antes e depois de atualizar

> **Antes de atualizar qualquer coisa:** faÃ§a backup (banco, volumes, imagem antiga com tag de reserva, configuraÃ§Ã£o) e confira que o sistema estÃ¡ saudÃ¡vel **antes**.
>
> ```bash
> docker exec meu-postgres pg_dumpall -U postgres > backup-$(date +%F).sql   # banco
> docker tag meuapp:latest meuapp:pre-update                              # imagem antiga de reserva
> docker inspect meuapp > meuapp.inspect.json                             # portas, env, volumes
> curl -fsS https://meusite/health && echo OK                             # saÃºde antes
> docker exec meu-postgres psql -U postgres -d app -c "select count(*) from clientes"   # anote os nÃºmeros
> ```
>
> **Depois de atualizar:** muita coisa que rodava pode ficar incompatÃ­vel com a versÃ£o nova (vimos dependÃªncia sem trava quebrar um app, venv ressincronizar e desfazer a correÃ§Ã£o, proxy com endereÃ§o antigo dando 502). Teste e valide: o serviÃ§o subiu, responde, faz o que fazia e os dados estÃ£o lÃ¡ (mesmas contagens). SÃ³ dÃª por encerrado quando estiver ok **e no ar**.

## O script `audita.sh` (nÃ£o altera nada)

Testa a **conexÃ£o real** (nÃ£o sÃ³ lista certificados) com curl, wget, cada Node, Deno e Bun do disco (inclusive os embutidos), o Python do sistema, cada venv e ambiente conda com o certifi dele e cada container Docker em execuÃ§Ã£o. Confere tambÃ©m a lista do Java (`cacerts`, pelo `keytool`), a versÃ£o do PHP no servidor e nos containers (PHP2Shell) e os processos que precisam ser reiniciados. No fim, agrupa o que achou por tipo com a correÃ§Ã£o sugerida.

Estados: `EXPOSTO` (conectou), `protegido` (o certificado foi recusado, com cÃ³digo ou mensagem de verificaÃ§Ã£o), `SEM TESTE` (o teste nÃ£o terminou ou nÃ£o prova nada: rede, DNS, timeout, container sem shell ou sem ferramenta, saÃ­da cortada, SSH que falhou, busca no disco interrompida, programa que nÃ£o Ã© seguro executar â€” nunca conta como protegido), `VERIFIQUE` (PHP em versÃ£o de teste, ou de distribuiÃ§Ã£o abaixo da versÃ£o corrigida: confira o backport) e `REINICIE` (processo rodando com o programa ou a lista antiga).

```bash
curl -fsSLO https://raw.githubusercontent.com/inematds/auditoria-seguranca/main/audita.sh
less audita.sh                              # leia antes de rodar
chmod +x audita.sh
./audita.sh                                 # esta mÃ¡quina (atÃ© 3 min)
./audita.sh --rapido                        # sem busca no disco
./audita.sh --comandos                      # lista os comandos de correÃ§Ã£o (nÃ£o executa)
./audita.sh --go                            # teste real do Go (compila em pasta temporÃ¡ria, ~100 MB, apagada no fim)
./audita.sh --ssh root@servidor1 --ssh deploy@servidor2
./audita.sh --chave ~/.ssh/minha_chave --ssh root@servidor1
./audita.sh --hosts servidores.txt          # um destino SSH por linha
./audita.sh --raiz /opt --raiz /srv         # busca no disco sÃ³ nessas pastas
```

SaÃ­da: `0` as verificaÃ§Ãµes feitas passaram, **dentro do escopo impresso no fim** (`--rapido`, `--sem-docker`, `--raiz`, `--php-ok` e o usuÃ¡rio aparecem lÃ¡) Â· `1` hÃ¡ EXPOSTO Â· `2` hÃ¡ SEM TESTE Â· `3` falta reiniciar processos ou conferir o PHP.

> **O script aponta problemas; nÃ£o Ã© certificado de "tudo protegido".** SaÃ­da `0` nÃ£o quer dizer que a mÃ¡quina inteira estÃ¡ segura, e nÃ£o deve liberar deploy sozinha. Ele nÃ£o instala, nÃ£o altera e nÃ£o corrige nada, mas executa as ferramentas que testa. Com `sudo`, um programa achado no disco sÃ³ roda se o arquivo, cada link e cada pasta do caminho forem do root ou do dono e ninguÃ©m mais puder gravar neles; o de um usuÃ¡rio roda como esse usuÃ¡rio (`runuser`), nunca como root. O que nÃ£o passa vira `SEM TESTE`.

Testes do prÃ³prio script (sem rede, sem containers de verdade): `bash testes/roda.sh`.

## VersÃµes corrigidas (eMudhra)

| Camada | VersÃ£o |
|---|---|
| Ubuntu | `20260816ubuntu0.<versÃ£o do Ubuntu>` (ex.: `20260816ubuntu0.24.04.1`) |
| Debian | `20250419~deb12u2` (12) Â· `20250419+deb13u1` (13) |
| Alpine | `20261020-r0` |
| Python | `certifi 2026.10.19` Â· `pip 26.2.2` Â· `uv 0.13.5` Â· o prÃ³prio Python `3.15.1` Â· `3.14.9` Â· `3.13.17` |
| Node | `22.23.4` Â· `24.22.1` Â· `26.12.1` (Node 20 sem correÃ§Ã£o) |
| Go | `1.27.3` Â· `1.26.10` + recompilar (no Linux segue a lista do sistema) |
| Java | tirar as duas raÃ­zes do `cacerts` com `keytool -delete` (o `update-ca-certificates -f` sozinho nÃ£o tira) ou JDK novo |
| Deno Â· Bun | recusaram no nosso teste: `2.9.8` Â· `1.4.4` |
| Firefox / NSS | `158.0.1` Â· `3.131.1` |
| Electron | `44.9.1` Â· `43.8.1` Â· `42.11.16` |
| Rust | `rustls-webpki 0.103.16` Â· `webpki-roots 1.0.10` |
| FreeBSD | `ca_root_nss 1.131.1` (ports) Â· base `15.1-RELEASE-p6` Â· `14.5-RELEASE-p3` Â· `14.4-RELEASE-p12` (FreeBSD-SA-26:73) |

## PHP2Shell

`CVE-2026-109618` e `CVE-2026-109619`, execuÃ§Ã£o remota sem login. Corrigido em **PHP 8.5.12 Â· 8.4.27 Â· 8.3.36 Â· 8.2.35**. Verificador: [openai/php2shell-checker](https://github.com/openai/php2shell-checker). Detalhes, mitigaÃ§Ãµes temporÃ¡rias e sinais de invasÃ£o no guia.

**Aviso novo do PHP (23/10/2026, `CVE-2026-115560`):** mantenha `session.upload_progress.enabled = 0` mesmo depois de atualizar, atÃ© a prÃ³xima versÃ£o regular. SÃ³ afeta apps que trocam o `session.serialize_handler` para `php` em tempo de execuÃ§Ã£o (com `ini_set()` antes do `session_start()`); quem nunca troca pode deixar o recurso ligado.

## O processo, do inÃ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Teste rÃ¡pido com curl nas duas cadeias | `curl https://dv-g3b-emudhra.we-have-a-problem.com/` | ðŸ§  vocÃª |
| 2 | Auditoria completa da mÃ¡quina, com a lista de correÃ§Ãµes | `./audita.sh --comandos` | âš™ï¸ script |
| 3 | Auditoria dos servidores | `./audita.sh --hosts servidores.txt` | âš™ï¸ script |
| 4 | Backup (banco, volumes, imagem antiga com tag de reserva, configuraÃ§Ã£o) e saÃºde ANTES | `pg_dumpall` Â· `docker tag <img> <img>:pre-update` Â· `docker inspect > x.json` Â· `curl -fsS â€¦/health` | ðŸ§  vocÃª |
| 5 | PHP2Shell primeiro (ataques em curso): testar, atualizar, reiniciar workers (servidor e containers) | `node phpcheck.js https://seusite` Â· `sudo apt install --only-upgrade $(dpkg -l 'php*' \| awk '/^ii/{print $2}')` | ðŸ§  vocÃª |
| 6 | Atualizar o sistema (e o `cacerts` do Java) | `sudo apt install --only-upgrade ca-certificates` Â· `sudo keytool -delete -alias â€¦ -keystore /etc/ssl/certs/java/cacerts` | ðŸ§  vocÃª |
| 7 | Atualizar o certifi de cada venv / conda | `<venv>/bin/python -m pip install -U certifi` Â· `uv pip install --python <venv>/bin/python -U certifi` | ðŸ§  vocÃª |
| 8 | Trocar o Node (20 â†’ 22/24), atualizar Deno e Bun | `nvm install 22` Â· `sudo apt install --only-upgrade nodejs` Â· `deno upgrade` Â· `bun upgrade` | ðŸ§  vocÃª |
| 9 | Containers por grupo: A puxar e recriar Â· B camada por cima Â· C subir a versÃ£o / Supabase | `docker compose up -d --pull always <svc>` Â· `FROM <img>:pre-emudhra` Â· `pg_dumpall` + `npx -y supabase@latest stop && npx -y supabase@latest start` | ðŸ§  vocÃª |
| 10 | Achar e reiniciar serviÃ§os (fora de job/upload/live) | seÃ§Ã£o `processos a reiniciar` do script Â· `systemctl restart â€¦` Â· `pm2 restart all` | ðŸ§  vocÃª |
| 11 | Testar e validar: subiu, responde, faz o que fazia, dados iguais (contagens); sÃ³ encerra ok e no ar | `docker compose ps` Â· `curl -fsS â€¦/health` Â· `select count(*)` | ðŸ§  vocÃª |
| 12 | Auditar de novo atÃ© zerar (passada completa, escopo sem nada importante de fora) | `./audita.sh` â†’ `0 EXPOSTO Â· 0 SEM TESTE Â· 0 VERIFIQUE Â· 0 REINICIE` (saÃ­da 0; PHP de pacote conferido: `--php-ok`) | âš™ï¸ script |
| 13 | Rotina mensal | checklist da seÃ§Ã£o Rotina do guia | ðŸ§  vocÃª |

O histÃ³rico de versÃµes estÃ¡ no [CHANGELOG.md](CHANGELOG.md).

## Fontes

- https://emudhra.we-have-a-problem.com/
- https://bugzilla.mozilla.org/show_bug.cgi?id=2083449
- https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/
- https://socradar.io/blog/emudhra-ca-key-compromise-weak-keys-risks-and-fixes/
- https://www.php.net/archive/2026.php#2026-10-21-5
- https://www.php.net/archive/2026.php (aviso de 23/10/2026, CVE-2026-115560)
- https://github.com/openai/php2shell-checker

## LicenÃ§a

MIT. Aberto e gratuito â€” [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>