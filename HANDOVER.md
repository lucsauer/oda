# HANDOVER — ODA Acessibilidade e Inclusão (UFRGS)

Texto para a próxima pessoa ou o próximo agente continuar sem refazer o que já existe.

## Contexto

- Licenciatura em Computação e Robótica, UFRGS. Orientação: Profa. Dra. Marcia Kniphoff da Cruz.
- Repositório `lucsauer/oda` (branch `main`), dedicado ao ODA. O trabalho começou em `lucsauer/computacaoRoboticaUFRGS` (PRs #1 e #2, já mesclados) e foi trazido para cá.
- Título: **Acessibilidade desde o início**.
- Enunciado (PDF): o ODA mostra habilidades, conteúdo, recursos e avaliação, com navegação intuitiva e autonomia. Não é plano de aula; a avaliação é descrita para quem estuda. Entrega: explicativo com os itens 1–7 e o link. A correção olha: (a) tema, (b) conteúdo on-line, (c) layout, (d) navegabilidade.
- Análise completa do enunciado e da proposta: `ANALISE-ODA.md`.

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | O ODA. HTML, CSS e JS num arquivo só, sem dependência externa (o VLibras só carrega quando a pessoa clica). |
| `explicativo-oda.md` | Texto da tarefa. A primeira linha espera o link público. |
| `ANALISE-ODA.md` | Análise do enunciado, diagnóstico da versão anterior, matriz por perfil. |
| `README.md` | Aponta os arquivos. |

## Estrutura do `index.html` (versão palco)

- Três vistas, com rota pelo endereço: `#sobre` (Comece aqui), `#palco` (último perfil aberto), `#avaliacao`. Cada perfil tem endereço próprio: `#visao`, `#baixa-visao`, `#audicao`, `#fala`, `#motora`, `#cognicao`, `#fotossensibilidade`.
- Sem JavaScript, tudo aparece empilhado e continua legível.
- Desktop ≥ 64rem: lista de perfis à esquerda; o painel ocupa a tela e cada coluna rola por dentro. ≥ 86rem: anotações numa terceira coluna. Celular: uma versão por vez, com o botão «Como costuma ser / Como deve ser» (container query de 46rem no `.palco`).
- Simulações: o bloco `.experimentar` («Experimente») fica no topo do palco, antes das versões, e gruda no alto ao rolar (desktop/tablet com altura ≥ 40rem). Explicações longas ficam em `details.exp-mais`. Resultados aparecem dentro das versões: a transcrição do leitor de tela (só com «Apagar a tela») e o resultado do comando de voz (`.saida-voz`). `scroll-padding-top` é ajustado por JS para o foco não ficar escondido atrás do bloco.
- Visualização: recolher perfis (só ícones), ocultar anotações, recolher «Experimente»; anotações com expandir/recolher todas. Chave `oda-layout`. Barras de rolagem visíveis nas colunas que rolam.
- Cada perfil: `.palco` com `.versao-comum` e `.versao-ok` (mini-páginas `.mini-comum` e `.mini-ok`), `.experimentar` (simulações) e `aside.notas` (anotações). A anotação aberta define `data-nota` no `.palco`; o CSS destaca `.pino[data-n]` e `[data-alvo]` com o mesmo número nas duas versões.
- Preferências no botão do topo: fonte 90–160%, contraste, dislexia, movimento, restaurar. Chave `oda-a11y` no `localStorage`. Outras chaves: `oda-vistos`, `oda-ultimo`, `oda-checklist`.
- Avaliação: desafio (10 frases sobre um código; 7 são barreiras reais), quiz de 8 questões (uma por vez, com link de revisão para o perfil) e checklist de 12 itens.

## Regras que valem para mudanças

- A versão «comum» tem barreiras de propósito. A auditoria automática exclui só `.mini-comum`; todo o resto precisa passar sem violações.
- Nunca reproduzir conteúdo piscando nem armadilha de teclado: só desenho e descrição.
- Timers e carrosséis do exemplo só rodam com o perfil visível e sempre têm botão para parar (o ODA precisa cumprir a WCAG 2.2.1 e 2.2.2, mesmo quando o exemplo não cumpre).
- Não travar a página em altura fixa abaixo de 64rem de largura: com zoom alto, a página volta ao fluxo normal (WCAG 1.4.10).

## O que foi conferido (Chromium, Playwright, axe-core 4)

- As 9 vistas sem violações do axe (excluindo `.mini-comum`), também com alto contraste, dislexia e fonte 110%.
- Sem erros de JavaScript. Sem rolagem lateral em 390 px e 320 px.
- Comando de voz por texto: na versão comum, «clique Enviar» falha e explica o motivo (`btn_submit_02`); na correta, aciona «Enviar matrícula». «clique Tarde» marca o rádio.
- Legenda do vídeo simulado, erro visível, chat e prancha, desafio, quiz (referência de 6 de 8), modo «só teclado» (bloqueia o mouse e o teclado continua funcionando), ampliação de 200%.

## Não conferido

- VLibras: o domínio `vlibras.gov.br` está bloqueado neste ambiente. O carregamento sob demanda está implementado (com um `load` sintético de reserva, caso o widget dependa desse evento), mas precisa ser testado num navegador com internet.
- Leitor de tela real (NVDA, VoiceOver, TalkBack), Safari e iOS, Firefox.
- Reconhecimento de voz pelo microfone: depende do navegador (Chrome, Edge e Safari têm; Firefox não tem).
- Escola Digital do Paraná: o domínio não resolve neste ambiente. A página pede que o estudante avalie esse site com a checklist; nenhuma avaliação foi inventada.

## Pendente para a entrega

1. Ligar o GitHub Pages (`main`, pasta raiz). O endereço previsto é `https://lucsauer.github.io/oda/`.
2. Conferir o link na primeira linha de `explicativo-oda.md` e gerar `.docx` ou `.pdf`, se a tarefa pedir.
3. Testar no celular e com um leitor de tela real.
