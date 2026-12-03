# ê°Å¸âºÂ¡ê¯Â¸Â auditoria-seguranca

[![GRAVE: actualiza tus sistemas](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-auditoria-seguranca/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

**GuêÂ­a v1.1.2 êÂ· actualizada el 23/10/2026** <!-- versao: ferramentas/versao.py -->

## QuêÂ© es

Esta es una guêÂ­a de seguridad para quien tiene un servidor, un sitio, una automatizaciêÂ³n o un agente de IA en funcionamiento. En octubre de 2026 llegaron juntas dos noticias graves: se filtraron las claves secretas de 8 certificados de la certificadora eMudhra (una de ellas era literalmente el nêÂºmero 4), y una falla en PHP, llamada PHP2Shell, permite invadir sitios sin contraseêÂ±a. La guêÂ­a muestra cêÂ³mo comprobar si cada herramienta sigue expuesta, con un script que no instala ni altera nada (solo ejecuta las pruebas), y cêÂ³mo actualizar cada capa. Solo necesitas una terminal en la mêÂ¡quina que quieres revisar.

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (quêÂ© pasêÂ³, cêÂ³mo auditar, cêÂ³mo actualizar, caso real, PHP2Shell, rutina): **https://linnoff88-dev.github.io/arckhe-auditoria-seguranca/

## Prueba en 10 segundos

```bash
curl https://dv-g3b-emudhra.we-have-a-problem.com/
curl https://dv-g3b-aaa-emudhra.we-have-a-problem.com/
# "SSL certificate problem" = protegido êÂ· mostrou a pêÂ¡gina = EXPOSTO
```

El navegador ya estêÂ¡ protegido. curl antiguo, Python (certifi), Node, Deno, Bun, Java, Go, Docker, n8n y agentes de IA tienen una lista propia de certificados (o siguen la del sistema/contenedor) y necesitan una correcciêÂ³n propia.

## ê¢Å¡Â  Antes y despuêÂ©s de actualizar

> **Antes de actualizar cualquier cosa:** haz una copia de seguridad (base de datos, volêÂºmenes, imagen antigua con etiqueta de respaldo, configuraciêÂ³n) y comprueba que el sistema estêÂ¡ sano **antes**.
>
> ```bash
> docker exec meu-postgres pg_dumpall -U postgres > backup-$(date +%F).sql   # base de datos
> docker tag meuapp:latest meuapp:pre-update                              # imagen antigua de respaldo
> docker inspect meuapp > meuapp.inspect.json                             # puertos, env, volêÂºmenes
> curl -fsS https://meusite/health && echo OK                             # salud antes
> docker exec meu-postgres psql -U postgres -d app -c "select count(*) from clientes"   # anota los nêÂºmeros
> ```
>
> **DespuêÂ©s de actualizar:** muchas cosas que funcionaban pueden volverse incompatibles con la versiêÂ³n nueva (vimos una dependencia sin versiêÂ³n fija romper una app, un venv resincronizarse y deshacer la correcciêÂ³n, un proxy con direcciêÂ³n antigua dando 502). Prueba y valida: el servicio arrancêÂ³, responde, hace lo que hacêÂ­a y los datos estêÂ¡n ahêÂ­ (mismos conteos). Da por terminado solo cuando estêÂ© ok **y en lêÂ­nea**.

## El script `audita.sh` (no altera nada)

Prueba la **conexiêÂ³n real** (no solo lista certificados) con curl, wget, cada Node, Deno y Bun del disco (incluidos los embebidos), el Python del sistema, cada venv y entorno conda con su certifi y cada contenedor Docker en ejecuciêÂ³n. TambiêÂ©n revisa la lista de Java (`cacerts`, con `keytool`), la versiêÂ³n de PHP en el servidor y en los contenedores (PHP2Shell) y los procesos que necesitan reiniciarse. Al final, agrupa lo que encontrêÂ³ por tipo con la correcciêÂ³n sugerida.

Estados: `EXPOSTO` (expuesto: conectêÂ³), `protegido` (protegido: el certificado fue rechazado, con cêÂ³digo o mensaje de verificaciêÂ³n), `SEM TESTE` (sin prueba: la prueba no terminêÂ³ o no prueba nada: red, DNS, timeout, contenedor sin shell o sin la herramienta, salida cortada, SSH que fallêÂ³, bêÂºsqueda en el disco interrumpida, programa que no es seguro ejecutar ê¢â¬â nunca cuenta como protegido), `VERIFIQUE` (verifica: PHP en versiêÂ³n de prueba, o de distribuciêÂ³n por debajo de la versiêÂ³n corregida, comprueba el backport) y `REINICIE` (reinicia: proceso ejecutêÂ¡ndose con el programa o la lista antigua).

```bash
curl -fsSLO https://raw.githubusercontent.com/linnoff88-dev/arckhe-auditoria-seguranca/main/audita.sh
less audita.sh                              # lee antes de ejecutar
chmod +x audita.sh
./audita.sh                                 # esta mêÂ¡quina (hasta 3 min)
./audita.sh --rapido                        # sin bêÂºsqueda en el disco
./audita.sh --comandos                      # lista los comandos de correcciêÂ³n (no los ejecuta)
./audita.sh --go                            # prueba real de Go (compila en carpeta temporal, ~100 MB, borrada al final)
./audita.sh --ssh root@servidor1 --ssh deploy@servidor2
./audita.sh --chave ~/.ssh/minha_chave --ssh root@servidor1
./audita.sh --hosts servidores.txt          # un destino SSH por lêÂ­nea
./audita.sh --raiz /opt --raiz /srv         # busca en el disco solo en esas carpetas
```

Salida: `0` las verificaciones hechas pasaron, **dentro del alcance impreso al final** (`--rapido`, `--sem-docker`, `--raiz`, `--php-ok` y el usuario aparecen ahêÂ­) êÂ· `1` hay EXPOSTO êÂ· `2` hay SEM TESTE êÂ· `3` falta reiniciar procesos o comprobar PHP.

> **El script seêÂ±ala problemas; no es un certificado de "todo protegido".** La salida `0` no quiere decir que toda la mêÂ¡quina estêÂ© segura, y no debe liberar un deploy por sêÂ­ sola. No instala, no altera y no corrige nada, pero ejecuta las herramientas que prueba. Con `sudo`, un programa encontrado en el disco solo se ejecuta si el archivo, cada enlace y cada carpeta del camino son del root o del dueêÂ±o y nadie mêÂ¡s puede escribir en ellos; el de un usuario se ejecuta como ese usuario (`runuser`), nunca como root. Lo que no pasa queda como `SEM TESTE`.

Pruebas del propio script (sin red, sin contenedores reales): `bash testes/roda.sh`.

## Versiones corregidas (eMudhra)

| Capa | VersiêÂ³n |
|---|---|
| Ubuntu | `20260816ubuntu0.<versiêÂ³n de Ubuntu>` (ej.: `20260816ubuntu0.24.04.1`) |
| Debian | `20250419~deb12u2` (12) êÂ· `20250419+deb13u1` (13) |
| Alpine | `20261020-r0` |
| Python | `certifi 2026.10.19` êÂ· `pip 26.2.2` êÂ· `uv 0.13.5` êÂ· el propio Python `3.15.1` êÂ· `3.14.9` êÂ· `3.13.17` |
| Node | `22.23.4` êÂ· `24.22.1` êÂ· `26.12.1` (Node 20 sin correcciêÂ³n) |
| Go | `1.27.3` êÂ· `1.26.10` + recompilar (en Linux sigue la lista del sistema) |
| Java | quitar las dos raêÂ­ces del `cacerts` con `keytool -delete` (el `update-ca-certificates -f` solo no las quita) o un JDK nuevo |
| Deno êÂ· Bun | rechazaron en nuestra prueba: `2.9.8` êÂ· `1.4.4` |
| Firefox / NSS | `158.0.1` êÂ· `3.131.1` |
| Electron | `44.9.1` êÂ· `43.8.1` êÂ· `42.11.16` |
| Rust | `rustls-webpki 0.103.16` êÂ· `webpki-roots 1.0.10` |
| FreeBSD | `ca_root_nss 1.131.1` (ports) êÂ· base `15.1-RELEASE-p6` êÂ· `14.5-RELEASE-p3` êÂ· `14.4-RELEASE-p12` (FreeBSD-SA-26:73) |

## PHP2Shell

`CVE-2026-109618` y `CVE-2026-109619`, ejecuciêÂ³n remota sin login. Corregido en **PHP 8.5.12 êÂ· 8.4.27 êÂ· 8.3.36 êÂ· 8.2.35**. Verificador: [openai/php2shell-checker](https://github.com/openai/php2shell-checker). Detalles, mitigaciones temporales y seêÂ±ales de intrusiêÂ³n en la guêÂ­a.

**Nuevo aviso de PHP (23/10/2026, `CVE-2026-115560`):** mantêÂ©n `session.upload_progress.enabled = 0` incluso despuêÂ©s de actualizar, hasta la prêÂ³xima versiêÂ³n regular. Solo afecta a apps que cambian el `session.serialize_handler` a `php` en tiempo de ejecuciêÂ³n (con `ini_set()` antes de `session_start()`); quien nunca lo cambia puede dejar la funciêÂ³n activada.

## El proceso, de principio a fin

| # | Paso | Comando | QuiêÂ©n |
|---|---|---|---|
| 1 | Prueba rêÂ¡pida con curl en las dos cadenas | `curl https://dv-g3b-emudhra.we-have-a-problem.com/` | ê°Å¸Â§Â  têÂº |
| 2 | AuditorêÂ­a completa de la mêÂ¡quina, con la lista de correcciones | `./audita.sh --comandos` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | AuditorêÂ­a de los servidores | `./audita.sh --hosts servidores.txt` | ê¢Å¡â¢ê¯Â¸Â script |
| 4 | Copia de seguridad (base de datos, volêÂºmenes, imagen antigua con etiqueta de respaldo, configuraciêÂ³n) y salud ANTES | `pg_dumpall` êÂ· `docker tag <img> <img>:pre-update` êÂ· `docker inspect > x.json` êÂ· `curl -fsS ê¢â¬Â¦/health` | ê°Å¸Â§Â  têÂº |
| 5 | PHP2Shell primero (ataques en curso): probar, actualizar, reiniciar workers (servidor y contenedores) | `node phpcheck.js https://seusite` êÂ· `sudo apt install --only-upgrade $(dpkg -l 'php*' \| awk '/^ii/{print $2}')` | ê°Å¸Â§Â  têÂº |
| 6 | Actualizar el sistema (y el `cacerts` de Java) | `sudo apt install --only-upgrade ca-certificates` êÂ· `sudo keytool -delete -alias ê¢â¬Â¦ -keystore /etc/ssl/certs/java/cacerts` | ê°Å¸Â§Â  têÂº |
| 7 | Actualizar el certifi de cada venv / conda | `<venv>/bin/python -m pip install -U certifi` êÂ· `uv pip install --python <venv>/bin/python -U certifi` | ê°Å¸Â§Â  têÂº |
| 8 | Cambiar Node (20 ê¢â â 22/24), actualizar Deno y Bun | `nvm install 22` êÂ· `sudo apt install --only-upgrade nodejs` êÂ· `deno upgrade` êÂ· `bun upgrade` | ê°Å¸Â§Â  têÂº |
| 9 | Contenedores por grupo: A descargar y recrear êÂ· B capa por encima êÂ· C subir la versiêÂ³n / Supabase | `docker compose up -d --pull always <svc>` êÂ· `FROM <img>:pre-emudhra` êÂ· `pg_dumpall` + `npx -y supabase@latest stop && npx -y supabase@latest start` | ê°Å¸Â§Â  têÂº |
| 10 | Encontrar y reiniciar servicios (fuera de job/upload/live) | secciêÂ³n `processos a reiniciar` del script êÂ· `systemctl restart ê¢â¬Â¦` êÂ· `pm2 restart all` | ê°Å¸Â§Â  têÂº |
| 11 | Probar y validar: arrancêÂ³, responde, hace lo que hacêÂ­a, datos iguales (conteos); solo se cierra ok y en lêÂ­nea | `docker compose ps` êÂ· `curl -fsS ê¢â¬Â¦/health` êÂ· `select count(*)` | ê°Å¸Â§Â  têÂº |
| 12 | Auditar de nuevo hasta dejar en cero (pasada completa, alcance sin nada importante afuera) | `./audita.sh` ê¢â â `0 EXPOSTO êÂ· 0 SEM TESTE êÂ· 0 VERIFIQUE êÂ· 0 REINICIE` (salida 0; PHP de paquete comprobado: `--php-ok`) | ê¢Å¡â¢ê¯Â¸Â script |
| 13 | Rutina mensual | checklist de la secciêÂ³n Rutina de la guêÂ­a | ê°Å¸Â§Â  têÂº |

El historial de versiones estêÂ¡ en [CHANGELOG.md](CHANGELOG.md).

## Fuentes

- https://emudhra.we-have-a-problem.com/
- https://bugzilla.mozilla.org/show_bug.cgi?id=2083449
- https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/
- https://socradar.io/blog/emudhra-ca-key-compromise-weak-keys-risks-and-fixes/
- https://www.php.net/archive/2026.php#2026-10-21-5
- https://www.php.net/archive/2026.php (aviso del 23/10/2026, CVE-2026-115560)
- https://github.com/openai/php2shell-checker

## Licencia

MIT. Abierto y gratuito ê¢â¬â [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ai/).
