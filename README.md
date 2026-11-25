# ê°Å¸âºÂ¡ê¯Â¸Â auditoria-seguranca

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![GRAVE: atualize seus sistemas](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

**Guia v1.1.2 êÂ· atualizado em 23/10/2026** <!-- versao: ferramentas/versao.py -->

## O que êÂ©

Este êÂ© um guia de seguranêÂ§a para quem tem servidor, site, automaêÂ§êÂ£o ou agente de IA rodando. Em outubro de 2026 vieram duas notêÂ­cias graves juntas: vazaram as chaves secretas de 8 certificados da certificadora eMudhra (uma delas era literalmente o nêÂºmero 4), e uma falha no PHP, chamada PHP2Shell, deixa invadir sites sem senha. O guia mostra como testar se cada ferramenta ainda estêÂ¡ exposta, com um script que nêÂ£o instala nem altera nada (sêÂ³ executa os testes), e como atualizar cada camada. Precisa sêÂ³ de um terminal na mêÂ¡quina que vocêÂª quer conferir.

## ê°Å¸ââ Guia de uso

Guia completo (o que houve, como auditar, como atualizar, caso real, PHP2Shell, rotina): **https://linnoff88-dev.github.io/

## Teste em 10 segundos

```bash
curl https://dv-g3b-emudhra.we-have-a-problem.com/
curl https://dv-g3b-aaa-emudhra.we-have-a-problem.com/
# "SSL certificate problem" = protegido êÂ· mostrou a pêÂ¡gina = EXPOSTO
```

O navegador jêÂ¡ estêÂ¡ protegido. curl antigo, Python (certifi), Node, Deno, Bun, Java, Go, Docker, n8n e agentes de IA têÂªm lista prêÂ³pria de certificados (ou seguem a do sistema/container) e precisam de correêÂ§êÂ£o prêÂ³pria.

## ê¢Å¡Â  Antes e depois de atualizar

> **Antes de atualizar qualquer coisa:** faêÂ§a backup (banco, volumes, imagem antiga com tag de reserva, configuraêÂ§êÂ£o) e confira que o sistema estêÂ¡ saudêÂ¡vel **antes**.
>
> ```bash
> docker exec meu-postgres pg_dumpall -U postgres > backup-$(date +%F).sql   # banco
> docker tag meuapp:latest meuapp:pre-update                              # imagem antiga de reserva
> docker inspect meuapp > meuapp.inspect.json                             # portas, env, volumes
> curl -fsS https://meusite/health && echo OK                             # saêÂºde antes
> docker exec meu-postgres psql -U postgres -d app -c "select count(*) from clientes"   # anote os nêÂºmeros
> ```
>
> **Depois de atualizar:** muita coisa que rodava pode ficar incompatêÂ­vel com a versêÂ£o nova (vimos dependêÂªncia sem trava quebrar um app, venv ressincronizar e desfazer a correêÂ§êÂ£o, proxy com endereêÂ§o antigo dando 502). Teste e valide: o serviêÂ§o subiu, responde, faz o que fazia e os dados estêÂ£o lêÂ¡ (mesmas contagens). SêÂ³ dêÂª por encerrado quando estiver ok **e no ar**.

## O script `audita.sh` (nêÂ£o altera nada)

Testa a **conexêÂ£o real** (nêÂ£o sêÂ³ lista certificados) com curl, wget, cada Node, Deno e Bun do disco (inclusive os embutidos), o Python do sistema, cada venv e ambiente conda com o certifi dele e cada container Docker em execuêÂ§êÂ£o. Confere tambêÂ©m a lista do Java (`cacerts`, pelo `keytool`), a versêÂ£o do PHP no servidor e nos containers (PHP2Shell) e os processos que precisam ser reiniciados. No fim, agrupa o que achou por tipo com a correêÂ§êÂ£o sugerida.

Estados: `EXPOSTO` (conectou), `protegido` (o certificado foi recusado, com cêÂ³digo ou mensagem de verificaêÂ§êÂ£o), `SEM TESTE` (o teste nêÂ£o terminou ou nêÂ£o prova nada: rede, DNS, timeout, container sem shell ou sem ferramenta, saêÂ­da cortada, SSH que falhou, busca no disco interrompida, programa que nêÂ£o êÂ© seguro executar ê¢â¬â nunca conta como protegido), `VERIFIQUE` (PHP em versêÂ£o de teste, ou de distribuiêÂ§êÂ£o abaixo da versêÂ£o corrigida: confira o backport) e `REINICIE` (processo rodando com o programa ou a lista antiga).

```bash
curl -fsSLO https://raw.githubusercontent.com/linnoff88-dev/auditoria-seguranca/main/audita.sh
less audita.sh                              # leia antes de rodar
chmod +x audita.sh
./audita.sh                                 # esta mêÂ¡quina (atêÂ© 3 min)
./audita.sh --rapido                        # sem busca no disco
./audita.sh --comandos                      # lista os comandos de correêÂ§êÂ£o (nêÂ£o executa)
./audita.sh --go                            # teste real do Go (compila em pasta temporêÂ¡ria, ~100 MB, apagada no fim)
./audita.sh --ssh root@servidor1 --ssh deploy@servidor2
./audita.sh --chave ~/.ssh/minha_chave --ssh root@servidor1
./audita.sh --hosts servidores.txt          # um destino SSH por linha
./audita.sh --raiz /opt --raiz /srv         # busca no disco sêÂ³ nessas pastas
```

SaêÂ­da: `0` as verificaêÂ§êÂµes feitas passaram, **dentro do escopo impresso no fim** (`--rapido`, `--sem-docker`, `--raiz`, `--php-ok` e o usuêÂ¡rio aparecem lêÂ¡) êÂ· `1` hêÂ¡ EXPOSTO êÂ· `2` hêÂ¡ SEM TESTE êÂ· `3` falta reiniciar processos ou conferir o PHP.

> **O script aponta problemas; nêÂ£o êÂ© certificado de "tudo protegido".** SaêÂ­da `0` nêÂ£o quer dizer que a mêÂ¡quina inteira estêÂ¡ segura, e nêÂ£o deve liberar deploy sozinha. Ele nêÂ£o instala, nêÂ£o altera e nêÂ£o corrige nada, mas executa as ferramentas que testa. Com `sudo`, um programa achado no disco sêÂ³ roda se o arquivo, cada link e cada pasta do caminho forem do root ou do dono e ninguêÂ©m mais puder gravar neles; o de um usuêÂ¡rio roda como esse usuêÂ¡rio (`runuser`), nunca como root. O que nêÂ£o passa vira `SEM TESTE`.

Testes do prêÂ³prio script (sem rede, sem containers de verdade): `bash testes/roda.sh`.

## VersêÂµes corrigidas (eMudhra)

| Camada | VersêÂ£o |
|---|---|
| Ubuntu | `20260816ubuntu0.<versêÂ£o do Ubuntu>` (ex.: `20260816ubuntu0.24.04.1`) |
| Debian | `20250419~deb12u2` (12) êÂ· `20250419+deb13u1` (13) |
| Alpine | `20261020-r0` |
| Python | `certifi 2026.10.19` êÂ· `pip 26.2.2` êÂ· `uv 0.13.5` êÂ· o prêÂ³prio Python `3.15.1` êÂ· `3.14.9` êÂ· `3.13.17` |
| Node | `22.23.4` êÂ· `24.22.1` êÂ· `26.12.1` (Node 20 sem correêÂ§êÂ£o) |
| Go | `1.27.3` êÂ· `1.26.10` + recompilar (no Linux segue a lista do sistema) |
| Java | tirar as duas raêÂ­zes do `cacerts` com `keytool -delete` (o `update-ca-certificates -f` sozinho nêÂ£o tira) ou JDK novo |
| Deno êÂ· Bun | recusaram no nosso teste: `2.9.8` êÂ· `1.4.4` |
| Firefox / NSS | `158.0.1` êÂ· `3.131.1` |
| Electron | `44.9.1` êÂ· `43.8.1` êÂ· `42.11.16` |
| Rust | `rustls-webpki 0.103.16` êÂ· `webpki-roots 1.0.10` |
| FreeBSD | `ca_root_nss 1.131.1` (ports) êÂ· base `15.1-RELEASE-p6` êÂ· `14.5-RELEASE-p3` êÂ· `14.4-RELEASE-p12` (FreeBSD-SA-26:73) |

## PHP2Shell

`CVE-2026-109618` e `CVE-2026-109619`, execuêÂ§êÂ£o remota sem login. Corrigido em **PHP 8.5.12 êÂ· 8.4.27 êÂ· 8.3.36 êÂ· 8.2.35**. Verificador: [openai/php2shell-checker](https://github.com/openai/php2shell-checker). Detalhes, mitigaêÂ§êÂµes temporêÂ¡rias e sinais de invasêÂ£o no guia.

**Aviso novo do PHP (23/10/2026, `CVE-2026-115560`):** mantenha `session.upload_progress.enabled = 0` mesmo depois de atualizar, atêÂ© a prêÂ³xima versêÂ£o regular. SêÂ³ afeta apps que trocam o `session.serialize_handler` para `php` em tempo de execuêÂ§êÂ£o (com `ini_set()` antes do `session_start()`); quem nunca troca pode deixar o recurso ligado.

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Teste rêÂ¡pido com curl nas duas cadeias | `curl https://dv-g3b-emudhra.we-have-a-problem.com/` | ê°Å¸Â§Â  vocêÂª |
| 2 | Auditoria completa da mêÂ¡quina, com a lista de correêÂ§êÂµes | `./audita.sh --comandos` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | Auditoria dos servidores | `./audita.sh --hosts servidores.txt` | ê¢Å¡â¢ê¯Â¸Â script |
| 4 | Backup (banco, volumes, imagem antiga com tag de reserva, configuraêÂ§êÂ£o) e saêÂºde ANTES | `pg_dumpall` êÂ· `docker tag <img> <img>:pre-update` êÂ· `docker inspect > x.json` êÂ· `curl -fsS ê¢â¬Â¦/health` | ê°Å¸Â§Â  vocêÂª |
| 5 | PHP2Shell primeiro (ataques em curso): testar, atualizar, reiniciar workers (servidor e containers) | `node phpcheck.js https://seusite` êÂ· `sudo apt install --only-upgrade $(dpkg -l 'php*' \| awk '/^ii/{print $2}')` | ê°Å¸Â§Â  vocêÂª |
| 6 | Atualizar o sistema (e o `cacerts` do Java) | `sudo apt install --only-upgrade ca-certificates` êÂ· `sudo keytool -delete -alias ê¢â¬Â¦ -keystore /etc/ssl/certs/java/cacerts` | ê°Å¸Â§Â  vocêÂª |
| 7 | Atualizar o certifi de cada venv / conda | `<venv>/bin/python -m pip install -U certifi` êÂ· `uv pip install --python <venv>/bin/python -U certifi` | ê°Å¸Â§Â  vocêÂª |
| 8 | Trocar o Node (20 ê¢â â 22/24), atualizar Deno e Bun | `nvm install 22` êÂ· `sudo apt install --only-upgrade nodejs` êÂ· `deno upgrade` êÂ· `bun upgrade` | ê°Å¸Â§Â  vocêÂª |
| 9 | Containers por grupo: A puxar e recriar êÂ· B camada por cima êÂ· C subir a versêÂ£o / Supabase | `docker compose up -d --pull always <svc>` êÂ· `FROM <img>:pre-emudhra` êÂ· `pg_dumpall` + `npx -y supabase@latest stop && npx -y supabase@latest start` | ê°Å¸Â§Â  vocêÂª |
| 10 | Achar e reiniciar serviêÂ§os (fora de job/upload/live) | seêÂ§êÂ£o `processos a reiniciar` do script êÂ· `systemctl restart ê¢â¬Â¦` êÂ· `pm2 restart all` | ê°Å¸Â§Â  vocêÂª |
| 11 | Testar e validar: subiu, responde, faz o que fazia, dados iguais (contagens); sêÂ³ encerra ok e no ar | `docker compose ps` êÂ· `curl -fsS ê¢â¬Â¦/health` êÂ· `select count(*)` | ê°Å¸Â§Â  vocêÂª |
| 12 | Auditar de novo atêÂ© zerar (passada completa, escopo sem nada importante de fora) | `./audita.sh` ê¢â â `0 EXPOSTO êÂ· 0 SEM TESTE êÂ· 0 VERIFIQUE êÂ· 0 REINICIE` (saêÂ­da 0; PHP de pacote conferido: `--php-ok`) | ê¢Å¡â¢ê¯Â¸Â script |
| 13 | Rotina mensal | checklist da seêÂ§êÂ£o Rotina do guia | ê°Å¸Â§Â  vocêÂª |

O histêÂ³rico de versêÂµes estêÂ¡ no [CHANGELOG.md](CHANGELOG.md).

## Fontes

- https://emudhra.we-have-a-problem.com/
- https://bugzilla.mozilla.org/show_bug.cgi?id=2083449
- https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/
- https://socradar.io/blog/emudhra-ca-key-compromise-weak-keys-risks-and-fixes/
- https://www.php.net/archive/2026.php#2026-10-21-5
- https://www.php.net/archive/2026.php (aviso de 23/10/2026, CVE-2026-115560)
- https://github.com/openai/php2shell-checker

## LicenêÂ§a

MIT. Aberto e gratuito ê¢â¬â [ARCKHê AI](https://ARCKHê AI).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>