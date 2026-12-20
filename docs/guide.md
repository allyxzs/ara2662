# ARA 2662 — Earth Cartographer · Glaciers: Detailed Usage Guide

![ARA 2662 banner](banner.svg)

## English

### Purpose
ARA 2662 is a local-first, trilingual (EN/PT/ES) earth & climate agent page in the voice of an **earth cartographer** mapping **glaciers**. A glacier map is an argument about where ice was, where it is, and how sure we are — drawn so someone else can check it. It runs entirely in your browser from `index.html`; no account, upload or network is required for the core tools.

### Step-by-step workflow
1. **Choose EN, PT or ES** and confirm labels, legends and results switch together; a legend that lags behind the map is a mapping error.
2. **State the map's question and date**: outline for which year/season? Terminus position on what date? Change between which two epochs? Never mix a 1985 outline with a 2024 label.
3. **Record source imagery and DEM**: sensor, acquisition date, resolution, cloud/snow conditions and elevation model. Late-summer, low-snow imagery separates glacier ice from seasonal snow patches.
4. **Choose projection and scale deliberately**: use an equal-area projection for area change, state the scale bar and north arrow, and note that web-mercator areas distort with latitude.
5. **Digitise with rules**: include debris-covered ice where evidence supports it, separate tributaries at ice divides, treat proglacial lakes and dead ice explicitly, and flag uncertain margin segments instead of drawing false precision.
6. **Derive, don't eyeball**: area, length along a defined flowline, terminus retreat distance, elevation-band hypsometry and slope/aspect from the DEM — each with its epoch and uncertainty.
7. **Compare like with like**: same season, same outline rules, co-registered imagery. Report change as a rate with error bounds, not a single dramatic number.
8. **Publish the map with metadata**: sources, dates, projection, outline rules, uncertainty and version, so the next cartographer can reproduce or revise it.

### Inputs and outputs
- Inputs: dated imagery/DEM references, outline rules, flowline definition, epoch pair, projection choice.
- Outputs: a map specification, glacier inventory entry, change table with uncertainty and a reproducibility checklist.

### Cartographic limits
This agent organises mapping decisions; it is **not** a GIS, a survey or an official glacier inventory. Debris-covered ice, shadow, seasonal snow and image co-registration errors can exceed the change you are trying to measure — say so on the map.

### Troubleshooting
- Blank page: open `index.html` directly; no build step.
- Mixed languages: reload; `node tests/run.mjs` checks EN/PT/ES parity.
- Lost work: local-first — export map notes before clearing browser storage.

## Português (pt-BR)

### Objetivo
O ARA 2662 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), na voz de um **cartógrafo terrestre** que mapeia **geleiras**. Um mapa de geleira é um argumento sobre onde o gelo estava, onde está e quão certos estamos — desenhado para outra pessoa poder verificar. Roda totalmente no navegador a partir de `index.html`, sem conta, upload ou rede para as ferramentas principais.

### Fluxo passo a passo
1. **Escolha EN, PT ou ES** e confirme que rótulos, legendas e resultados mudam juntos.
2. **Declare a pergunta e a data do mapa**: contorno de qual ano/estação? Posição da língua em qual data? Mudança entre quais épocas? Nunca misture contorno de 1985 com rótulo de 2024.
3. **Registre imagens e MDE**: sensor, data de aquisição, resolução, nuvens/neve e modelo de elevação. Imagens do fim do verão, com pouca neve, separam gelo de geleira de manchas sazonais.
4. **Escolha projeção e escala com intenção**: projeção equivalente para mudança de área, barra de escala e norte explícitos; áreas em web-mercator distorcem com a latitude.
5. **Digitalize com regras**: inclua gelo coberto de detritos quando houver evidência, separe tributárias nos divisores de gelo, trate lagos proglaciais e gelo morto explicitamente e sinalize trechos incertos da margem.
6. **Derive, não estime no olho**: área, comprimento ao longo de linha de fluxo definida, recuo da língua, hipsometria por faixa de altitude e declividade/exposição do MDE — cada um com época e incerteza.
7. **Compare o comparável**: mesma estação, mesmas regras de contorno, imagens co-registradas. Reporte taxa com margens de erro, não um número dramático único.
8. **Publique com metadados**: fontes, datas, projeção, regras, incerteza e versão.

### Entradas e saídas
- Entradas: referências datadas de imagens/MDE, regras de contorno, linha de fluxo, par de épocas e projeção.
- Saídas: especificação do mapa, registro de inventário, tabela de mudança com incerteza e checklist de reprodutibilidade.

### Limites cartográficos
Este agente organiza decisões de mapeamento; **não** é um SIG, levantamento topográfico nem inventário oficial. Gelo com detritos, sombra, neve sazonal e erros de co-registro podem superar a mudança medida — declare isso no mapa.

### Solução de problemas
- Página em branco: abra `index.html` direto; sem build.
- Idiomas misturados: recarregue; `node tests/run.mjs` testa a paridade EN/PT/ES.
- Trabalho perdido: exporte as notas antes de limpar o armazenamento do navegador.

## Español

### Objetivo
ARA 2662 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), en la voz de un **cartógrafo terrestre** que mapea **glaciares**. Un mapa glaciar es un argumento sobre dónde estaba el hielo, dónde está y cuán seguros estamos, dibujado para que otra persona pueda verificarlo. Funciona por completo en el navegador desde `index.html`, sin cuenta, subidas ni red para las herramientas principales.

### Flujo paso a paso
1. **Elige EN, PT o ES** y confirma que etiquetas, leyendas y resultados cambian a la vez.
2. **Declara la pregunta y la fecha del mapa**: ¿contorno de qué año/estación? ¿Posición de la lengua en qué fecha? ¿Cambio entre qué épocas? Nunca mezcles un contorno de 1985 con una etiqueta de 2024.
3. **Registra imágenes y MDE**: sensor, fecha de adquisición, resolución, nubes/nieve y modelo de elevación. Imágenes de fin de verano con poca nieve separan el hielo glaciar de manchas estacionales.
4. **Elige proyección y escala con intención**: proyección equivalente para cambio de área, barra de escala y norte explícitos; las áreas web-mercator se distorsionan con la latitud.
5. **Digitaliza con reglas**: incluye hielo cubierto de detritos cuando haya evidencia, separa tributarios en divisores de hielo, trata lagos proglaciares y hielo muerto explícitamente y marca tramos inciertos del margen.
6. **Deriva, no estimes a ojo**: área, longitud sobre una línea de flujo definida, retroceso de la lengua, hipsometría por franja de altitud y pendiente/orientación del MDE, cada uno con época e incertidumbre.
7. **Compara lo comparable**: misma estación, mismas reglas de contorno, imágenes co-registradas. Reporta una tasa con márgenes de error, no un número dramático único.
8. **Publica con metadatos**: fuentes, fechas, proyección, reglas, incertidumbre y versión.

### Entradas y salidas
- Entradas: referencias fechadas de imágenes/MDE, reglas de contorno, línea de flujo, par de épocas y proyección.
- Salidas: especificación del mapa, registro de inventario, tabla de cambio con incertidumbre y lista de reproducibilidad.

### Límites cartográficos
Este agente organiza decisiones de mapeo; **no** es un SIG, un levantamiento topográfico ni un inventario oficial. Hielo con detritos, sombra, nieve estacional y errores de co-registro pueden superar el cambio medido: dilo en el mapa.

### Solución de problemas
- Página en blanco: abre `index.html` directamente; sin compilación.
- Idiomas mezclados: recarga; `node tests/run.mjs` prueba la paridad EN/PT/ES.
- Trabajo perdido: exporta las notas antes de borrar el almacenamiento del navegador.
