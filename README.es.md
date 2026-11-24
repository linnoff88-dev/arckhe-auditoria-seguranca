# ðŸ›¡ï¸ auditoria-seguranca

[![GRAVE: actualiza tus sistemas](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

**GuÃ­a v1.1.2 Â· actualizada el 23/10/2026** <!-- versao: ferramentas/versao.py -->

## QuÃ© es

Esta es una guÃ­a de seguridad para quien tiene un servidor, un sitio, una automatizaciÃ³n o un agente de IA en funcionamiento. En octubre de 2026 llegaron juntas dos noticias graves: se filtraron las claves secretas de 8 certificados de la certificadora eMudhra (una de ellas era literalmente el nÃºmero 4), y una falla en PHP, llamada PHP2Shell, permite invadir sitios sin contraseÃ±a. La guÃ­a muestra cÃ³mo comprobar si cada herramienta sigue expuesta, con un script que no instala ni altera nada (solo ejecuta las pruebas), y cÃ³mo actualizar cada capa. Solo necesitas una terminal en la mÃ¡quina que quieres revisar.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (quÃ© pasÃ³, cÃ³mo auditar, cÃ³mo actualizar, caso real, PHP2Shell, rutina): **https://linnoff88-dev.github.io/

## Prueba en 10 segundos

```bash
curl https://dv-g3b-emudhra.we-have-a-problem.com/
curl https://dv-g3b-aaa-emudhra.we-have-a-problem.com/
# "SSL certificate problem" = protegido Â· mostrou a pÃ¡gina = EXPOSTO
```

El navegador ya estÃ¡ protegido. curl antiguo, Python (certifi), Node, Deno, Bun, Java, Go, Docker, n8n y agentes de IA tienen una lista propia de certificados (o siguen la del sistema/contenedor) y necesitan una correcciÃ³n propia.

## âš  Antes y despuÃ©s de actualizar

> **Antes de actualizar cualquier cosa:** haz una copia de seguridad (base de datos, volÃºmenes, imagen antigua con etiqueta de respaldo, configuraciÃ³n) y comprueba que el sistema estÃ¡ sano **antes**.
>
> ```bash
> docker exec meu-postgres pg_dumpall -U postgres > backup-$(date +%F).sql   # base de datos
> docker tag meuapp:latest meuapp:pre-update                              # imagen antigua de respaldo
> docker inspect meuapp > meuapp.inspect.json                             # puertos, env, volÃºmenes
> curl -fsS https://meusite/health && echo OK                             # salud antes
> docker exec meu-postgres psql -U postgres -d app -c "select count(*) from clientes"   # anota los nÃºmeros
> ```
>
> **DespuÃ©s de actualizar:** muchas cosas que funcionaban pueden volverse incompatibles con la versiÃ³n nueva (vimos una dependencia sin versiÃ³n fija romper una app, un venv resincronizarse y deshacer la correcciÃ³n, un proxy con direcciÃ³n antigua dando 502). Prueba y valida: el servicio arrancÃ³, responde, hace lo que hacÃ­a y los datos estÃ¡n ahÃ­ (mismos conteos). Da por terminado solo cuando estÃ© ok **y en lÃ­nea**.

## El script `audita.sh` (no altera nada)

Prueba la **conexiÃ³n real** (no solo lista certificados) con curl, wget, cada Node, Deno y Bun del disco (incluidos los embebidos), el Python del sistema, cada venv y entorno conda con su certifi y cada contenedor Docker en ejecuciÃ³n. TambiÃ©n revisa la lista de Java (`cacerts`, con `keytool`), la versiÃ³n de PHP en el servidor y en los contenedores (PHP2Shell) y los procesos que necesitan reiniciarse. Al final, agrupa lo que encontrÃ³ por tipo con la correcciÃ³n sugerida.

Estados: `EXPOSTO` (expuesto: conectÃ³), `protegido` (protegido: el certificado fue rechazado, con cÃ³digo o mensaje de verificaciÃ³n), `SEM TESTE` (sin prueba: la prueba no terminÃ³ o no prueba nada: red, DNS, timeout, contenedor sin shell o sin la herramienta, salida cortada, SSH que fallÃ³, bÃºsqueda en el disco interrumpida, programa que no es seguro ejecutar â€” nunca cuenta como protegido), `VERIFIQUE` (verifica: PHP en versiÃ³n de prueba, o de distribuciÃ³n por debajo de la versiÃ³n corregida, comprueba el backport) y `REINICIE` (reinicia: proceso ejecutÃ¡ndose con el programa o la lista antigua).

```bash
curl -fsSLO https://raw.githubusercontent.com/linnoff88-dev/auditoria-seguranca/main/audita.sh
less audita.sh                              # lee antes de ejecutar
chmod +x audita.sh
./audita.sh                                 # esta mÃ¡quina (hasta 3 min)
./audita.sh --rapido                        # sin bÃºsqueda en el disco
./audita.sh --comandos                      # lista los comandos de correcciÃ³n (no los ejecuta)
./audita.sh --go                            # prueba real de Go (compila en carpeta temporal, ~100 MB, borrada al final)
./audita.sh --ssh root@servidor1 --ssh deploy@servidor2
./audita.sh --chave ~/.ssh/minha_chave --ssh root@servidor1
./audita.sh --hosts servidores.txt          # un destino SSH por lÃ­nea
./audita.sh --raiz /opt --raiz /srv         # busca en el disco solo en esas carpetas
```

Salida: `0` las verificaciones hechas pasaron, **dentro del alcance impreso al final** (`--rapido`, `--sem-docker`, `--raiz`, `--php-ok` y el usuario aparecen ahÃ­) Â· `1` hay EXPOSTO Â· `2` hay SEM TESTE Â· `3` falta reiniciar procesos o comprobar PHP.

> **El script seÃ±ala problemas; no es un certificado de "todo protegido".** La salida `0` no quiere decir que toda la mÃ¡quina estÃ© segura, y no debe liberar un deploy por sÃ­ sola. No instala, no altera y no corrige nada, pero ejecuta las herramientas que prueba. Con `sudo`, un programa encontrado en el disco solo se ejecuta si el archivo, cada enlace y cada carpeta del camino son del root o del dueÃ±o y nadie mÃ¡s puede escribir en ellos; el de un usuario se ejecuta como ese usuario (`runuser`), nunca como root. Lo que no pasa queda como `SEM TESTE`.

Pruebas del propio script (sin red, sin contenedores reales): `bash testes/roda.sh`.

## Versiones corregidas (eMudhra)

| Capa | VersiÃ³n |
|---|---|
| Ubuntu | `20260816ubuntu0.<versiÃ³n de Ubuntu>` (ej.: `20260816ubuntu0.24.04.1`) |
| Debian | `20250419~deb12u2` (12) Â· `20250419+deb13u1` (13) |
| Alpine | `20261020-r0` |
| Python | `certifi 2026.10.19` Â· `pip 26.2.2` Â· `uv 0.13.5` Â· el propio Python `3.15.1` Â· `3.14.9` Â· `3.13.17` |
| Node | `22.23.4` Â· `24.22.1` Â· `26.12.1` (Node 20 sin correcciÃ³n) |
| Go | `1.27.3` Â· `1.26.10` + recompilar (en Linux sigue la lista del sistema) |
| Java | quitar las dos raÃ­ces del `cacerts` con `keytool -delete` (el `update-ca-certificates -f` solo no las quita) o un JDK nuevo |
| Deno Â· Bun | rechazaron en nuestra prueba: `2.9.8` Â· `1.4.4` |
| Firefox / NSS | `158.0.1` Â· `3.131.1` |
| Electron | `44.9.1` Â· `43.8.1` Â· `42.11.16` |
| Rust | `rustls-webpki 0.103.16` Â· `webpki-roots 1.0.10` |
| FreeBSD | `ca_root_nss 1.131.1` (ports) Â· base `15.1-RELEASE-p6` Â· `14.5-RELEASE-p3` Â· `14.4-RELEASE-p12` (FreeBSD-SA-26:73) |

## PHP2Shell

`CVE-2026-109618` y `CVE-2026-109619`, ejecuciÃ³n remota sin login. Corregido en **PHP 8.5.12 Â· 8.4.27 Â· 8.3.36 Â· 8.2.35**. Verificador: [openai/php2shell-checker](https://github.com/openai/php2shell-checker). Detalles, mitigaciones temporales y seÃ±ales de intrusiÃ³n en la guÃ­a.

**Nuevo aviso de PHP (23/10/2026, `CVE-2026-115560`):** mantÃ©n `session.upload_progress.enabled = 0` incluso despuÃ©s de actualizar, hasta la prÃ³xima versiÃ³n regular. Solo afecta a apps que cambian el `session.serialize_handler` a `php` en tiempo de ejecuciÃ³n (con `ini_set()` antes de `session_start()`); quien nunca lo cambia puede dejar la funciÃ³n activada.

## El proceso, de principio a fin

| # | Paso | Comando | QuiÃ©n |
|---|---|---|---|
| 1 | Prueba rÃ¡pida con curl en las dos cadenas | `curl https://dv-g3b-emudhra.we-have-a-problem.com/` | ðŸ§  tÃº |
| 2 | AuditorÃ­a completa de la mÃ¡quina, con la lista de correcciones | `./audita.sh --comandos` | âš™ï¸ script |
| 3 | AuditorÃ­a de los servidores | `./audita.sh --hosts servidores.txt` | âš™ï¸ script |
| 4 | Copia de seguridad (base de datos, volÃºmenes, imagen antigua con etiqueta de respaldo, configuraciÃ³n) y salud ANTES | `pg_dumpall` Â· `docker tag <img> <img>:pre-update` Â· `docker inspect > x.json` Â· `curl -fsS â€¦/health` | ðŸ§  tÃº |
| 5 | PHP2Shell primero (ataques en curso): probar, actualizar, reiniciar workers (servidor y contenedores) | `node phpcheck.js https://seusite` Â· `sudo apt install --only-upgrade $(dpkg -l 'php*' \| awk '/^ii/{print $2}')` | ðŸ§  tÃº |
| 6 | Actualizar el sistema (y el `cacerts` de Java) | `sudo apt install --only-upgrade ca-certificates` Â· `sudo keytool -delete -alias â€¦ -keystore /etc/ssl/certs/java/cacerts` | ðŸ§  tÃº |
| 7 | Actualizar el certifi de cada venv / conda | `<venv>/bin/python -m pip install -U certifi` Â· `uv pip install --python <venv>/bin/python -U certifi` | ðŸ§  tÃº |
| 8 | Cambiar Node (20 â†’ 22/24), actualizar Deno y Bun | `nvm install 22` Â· `sudo apt install --only-upgrade nodejs` Â· `deno upgrade` Â· `bun upgrade` | ðŸ§  tÃº |
| 9 | Contenedores por grupo: A descargar y recrear Â· B capa por encima Â· C subir la versiÃ³n / Supabase | `docker compose up -d --pull always <svc>` Â· `FROM <img>:pre-emudhra` Â· `pg_dumpall` + `npx -y supabase@latest stop && npx -y supabase@latest start` | ðŸ§  tÃº |
| 10 | Encontrar y reiniciar servicios (fuera de job/upload/live) | secciÃ³n `processos a reiniciar` del script Â· `systemctl restart â€¦` Â· `pm2 restart all` | ðŸ§  tÃº |
| 11 | Probar y validar: arrancÃ³, responde, hace lo que hacÃ­a, datos iguales (conteos); solo se cierra ok y en lÃ­nea | `docker compose ps` Â· `curl -fsS â€¦/health` Â· `select count(*)` | ðŸ§  tÃº |
| 12 | Auditar de nuevo hasta dejar en cero (pasada completa, alcance sin nada importante afuera) | `./audita.sh` â†’ `0 EXPOSTO Â· 0 SEM TESTE Â· 0 VERIFIQUE Â· 0 REINICIE` (salida 0; PHP de paquete comprobado: `--php-ok`) | âš™ï¸ script |
| 13 | Rutina mensual | checklist de la secciÃ³n Rutina de la guÃ­a | ðŸ§  tÃº |

El historial de versiones estÃ¡ en [CHANGELOG.md](CHANGELOG.md).

## Fuentes

- https://emudhra.we-have-a-problem.com/
- https://bugzilla.mozilla.org/show_bug.cgi?id=2083449
- https://blog.google/security/protecting-chrome-and-android-users-from-compromised-emudhra-intermediate-ca-certificates/
- https://socradar.io/blog/emudhra-ca-key-compromise-weak-keys-risks-and-fixes/
- https://www.php.net/archive/2026.php#2026-10-21-5
- https://www.php.net/archive/2026.php (aviso del 23/10/2026, CVE-2026-115560)
- https://github.com/openai/php2shell-checker

## Licencia

MIT. Abierto y gratuito â€” [ARCKHÉ AI](https://ARCKHÉ AI).
