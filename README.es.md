[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# ai-crawler-log-parser

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg) [![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](#licencia)

`ai-crawler-log-parser` es una herramienta gratuita y de código abierto que
lee un log de servidor (formato combined log de Apache o Nginx) y muestra
cuántas veces cada bot de IA conocido accedió al sitio: número de accesos,
primer y último acceso y una muestra de las rutas visitadas. Separa los
resultados por categoría: bots de búsqueda con IA (recuperación) y bots de
entrenamiento y recolección. Se ejecuta localmente y ningún dato sale de tu
máquina.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, con código bajo la licencia MIT y datos bajo CC BY 4.0. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Analizador de logs de servidor para crawlers de IA, en línea de comandos |
| Para quién es | Profesionales de SEO y propietarios de sitios con acceso al log bruto del servidor |
| Problema que resuelve | Una auditoría de SEO tradicional mira la SERP y Search Console, no si los bots de IA realmente rastrean el sitio |
| Qué verifica | Accesos por bot de IA conocido, primer y último acceso, muestra de rutas visitadas, separación entre bots de búsqueda con IA y de entrenamiento, filtros por categoría y ruta |
| Entrada | Archivo de log combined de Apache o Nginx, o entrada estándar (logs comprimidos con `zcat`) |
| Salida | Informe en la terminal agrupado por categoría |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sin conexión, ningún dato sale de tu máquina |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | ChatGPT, Claude, Perplexity |
| Limitaciones | Solo el formato combined, y prueba la lectura por el bot, no la cita en una respuesta de IA |
| Licencia | Código MIT, datos de bots en `ai_bots.json` CC BY 4.0 |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

"¿ChatGPT, Claude, Perplexity y los demás realmente rastrean mi sitio?"
Una auditoría de SEO tradicional no cubre esto, porque mira la SERP y Search
Console, no el log bruto del servidor.

**Salvaguarda importante: esto es prueba de lectura, no prueba de
citación.** El log muestra que el bot descargó la página. No muestra, ni
puede mostrar, si ese contenido pasó a formar parte de una respuesta
generada por IA. Esa información no existe en ningún log.

## Instalación

Python 3.9 o superior, solo biblioteca estándar. Sin dependencias externas.

```bash
git clone https://github.com/LucasFerrazSEO/ai-crawler-log-parser.git
cd ai-crawler-log-parser
```

## Uso

**1. Ejecútala sobre tu archivo de log.**

```bash
python ai_crawler_log_parser.py access.log
```

**2. O procesa directamente un log comprimido**, sin descomprimirlo antes:

```bash
zcat access.log.gz | python ai_crawler_log_parser.py -
```

**3. Lee el resultado.** Salida real de un log de tres líneas con dos
accesos de bots. La herramienta imprime su informe en portugués de Brasil.

```
=== ai-crawler-log-parser: access.log ===
3 linha(s) lida(s), 0 fora do formato combined log

-- TREINAMENTO E COLETA --
  GPTBot                   Coleta para treinamento               1 hit(s)  24/Sep/2026:10:05:00 +0000 -> 24/Sep/2026:10:05:00 +0000
      /
  ClaudeBot                Coleta para treinamento               1 hit(s)  24/Sep/2026:10:00:00 +0000 -> 24/Sep/2026:10:00:00 +0000
      /blog/post-x/

(Prova de leitura pelo bot, não prova de citação em uma resposta de IA.)
```

**4. Filtra por categoría** si solo quieres los bots de búsqueda
(recuperación en tiempo real) o solo los bots de entrenamiento:

```bash
python ai_crawler_log_parser.py access.log --categoria busca
```

**5. Filtra por ruta** para saber si un bot está leyendo una sección
específica del sitio (el blog, por ejemplo):

```bash
python ai_crawler_log_parser.py access.log --caminho-contem /blog/
```

**6. Muestra más rutas de ejemplo por bot** (por defecto: 3):

```bash
python ai_crawler_log_parser.py access.log --amostra 10
```

## Preguntas frecuentes

**¿ai-crawler-log-parser es realmente gratuito?**
Sí. Es de código abierto con licencia MIT. Los datos de bots
(`ai_bots.json`) tienen licencia CC BY 4.0.

**¿Dónde encuentro el log de mi servidor?**
Depende de tu hosting. En un VPS con Apache o Nginx suele estar en
`/var/log/apache2/access.log` o `/var/log/nginx/access.log`. En hosting
compartido o administrado, busca "access logs" o "raw logs" en el panel de
control.

**¿Necesito conexión a internet para usarla?**
No. La herramienta solo lee el archivo de log local; ningún dato sale de tu
máquina.

**¿Un bot puede mentir en su user agent?**
Sí. La detección es una coincidencia de subcadena en el user agent
declarado, y un cliente malicioso puede falsificar ese encabezado. No es una
verificación de IP ni de ASN, es una lectura de lo que recibió el servidor.

## Limitaciones

Cubre el formato combined log estándar de Apache/Nginx. Los logs en otros
formatos (JSON estructurado, CloudFront, Cloudflare Logpush) deben
convertirse antes de usarlos aquí.

## Metodología

La lista de bots (`ai_bots.json`) es una copia sincronizada manualmente del
repositorio
[`ai-bots-list`](https://github.com/LucasFerrazSEO/ai-bots-list). Si ya
usas ese repositorio, puedes apuntar `--bots-json` a su versión en lugar de
esta copia.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Como identificar crawlers de IA no log do servidor](https://lucasferraz.com/blog/crawlers-de-ia-no-log-do-servidor/) (artículo en lucasferraz.com): el user agent de cada crawler de IA en el log, cuáles respetan robots.txt y cómo confirmar la IP.
- [Como saber se as IAs conseguem ler o seu site](https://lucasferrazseo.com/blog/presenca-digital/como-saber-se-as-ias-leem-seu-site/) (artículo del blog de Lucas Ferraz SEO): cómo revisar robots.txt, el log, el código de respuesta y los bloqueos del firewall, el hosting o la CDN.
- [JavaScript e crawlers de IA e o HTML que cada robô lê](https://lucasferraz.com/blog/javascript-e-crawlers-de-ia/) (artículo en lucasferraz.com): qué crawlers de IA ejecutan JavaScript y cómo probarlo en el servidor.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): Informe de GA4 con sesiones y conversiones que llegan desde asistentes de IA, por la fuente real.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).
- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.
- [anti-citation-directives-check](https://github.com/LucasFerrazSEO/anti-citation-directives-check): CLI que busca en el HTML las directivas nosnippet, max-snippet:0, noarchive y data-nosnippet.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/ai-crawler-log-parser/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE). Los datos de bots en `ai_bots.json` tienen
licencia CC BY 4.0, consulta
[ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list).
