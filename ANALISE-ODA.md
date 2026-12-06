# Análise — ODA «Acessibilidade desde o início»

Base: o PDF «Orientações para desenvolver o ODA» (Profa. Dra. Marcia Kniphoff da Cruz), o `index.html` do [PR #1](https://github.com/lucsauer/computacaoroboticaufrgs/pull/1) (1.503 linhas) e o pedido novo: um painel central (palco) que mostra o jeito comum e o jeito acessível lado a lado, para cada tipo de deficiência, abrindo sem dependências no computador e no celular.

---

## 1. O que o enunciado exige (e só isso)

| # | Exigência do PDF | Natureza |
|---|---|---|
| E1 | Apresentar **habilidade(s), conteúdo, recursos e avaliação** | obrigatório, dentro do ODA |
| E2 | **Navegação intuitiva**, incentivando a **autonomia** do usuário | obrigatório |
| E3 | O ODA é **o próprio conteúdo**, não um plano de aula | obrigatório |
| E4 | A **avaliação é descrita para o usuário** | obrigatório |
| E5 | Arquivo explicativo com Título, Objetivo, Problema/Desafio, Público-alvo, Conteúdo, Recursos, Avaliação, **enfatizando as funcionalidades de acessibilidade**, com **o link colado** | entrega |
| E6 | Analisar os sites (Kidsheaven, EV.G, Arezzo, Serasa) e **avaliar** a Escola Digital do Paraná | atividade de base, aparece no ODA |
| C-a | Temática aderente ao contexto | critério de nota |
| C-b | **Conteúdo disponibilizado on-line** | critério de nota |
| C-c | Layout | critério de nota |
| C-d | Navegabilidade | critério de nota |

O enunciado **não** pede: barra de acessibilidade, VLibras, quiz, prompts para agentes de IA. São escolhas nossas. Elas valem enquanto servem a E1–E4 e a C-c/C-d.

---

## 2. O que já está feito — diagnóstico honesto

### Pontos fortes (manter)
- E1, E3, E4 atendidos. Cartões «Habilidades / Conteúdo / Recursos / Avaliação» na abertura.
- Base técnica sólida: `lang`, um `h1`, títulos sem pular nível, `aria-live`, `aria-pressed`, `prefers-reduced-motion`, `prefers-contrast`, formulário com `label`/`aria-invalid`, quiz que funciona sem JavaScript (`<details>`). axe-core sem violações (segundo o handover).
- Conteúdo textual correto e cauteloso (VLibras pode errar, dislexia não tem «fonte que cura», etc.).

### Pontos fracos frente ao pedido novo
1. **Formato:** página longa de rolagem com 9 seções. O pedido é um painel/palco. Hoje o «antes e depois» existe só em 4–5 blocos pequenos, cada um com botões Antes/Depois que **trocam** o conteúdo — nunca se vê os dois ao mesmo tempo.
2. **Cobertura por deficiência é desigual.** Visão, Libras, dislexia e teclado estão. **Faltam**: deficiência de fala, deficiência motora além do teclado (alvo de toque, arrastar, controle por voz, switch), daltonismo, fotossensibilidade/epilepsia, deficiência auditiva além de Libras (legenda, transcrição, alerta visual), deficiência intelectual (linguagem simples).
3. **Dependência externa.** O VLibras carrega `https://vlibras.gov.br/app/vlibras-plugin.js` ao abrir. Isso contradiz «abrir direto sem dependência» e envia dados a um serviço sem a pessoa pedir.
4. **A página reforça um padrão discutível.** O centro do ODA é uma barra de acessibilidade — o mesmo modelo dos «overlays» (EqualWeb na Arezzo, por exemplo). Especialistas e pessoas com deficiência criticam overlays porque **não corrigem o código** (ver Overlay Fact Sheet, overlayfactsheet.com). Uma barra é camada de preferência; acessibilidade real é estrutura, nome, contraste, teclado. O ODA precisa deixar isso explícito, senão ensina o atalho errado.
5. **Escola Digital do Paraná não foi avaliada** (E6). A frase atual não fala de acessibilidade.
6. **C-b pendente:** sem link público.

---

## 3. Conceito proposto: «Palco» comparativo

### 3.1 Estrutura da tela (sem rolagem longa)

```
┌──────────────────────────────────────────────────────────────┐
│ Topo: título · Sobre (E1) · Avaliação (E4) · Preferências     │
├────────────┬─────────────────────────────────┬───────────────┤
│ PERFIS     │           PALCO                 │  ANOTAÇÕES    │
│ Visão      │  ┌─────────────┬─────────────┐  │  ① O que muda │
│ Audição    │  │ Como costuma│ Como deve   │  │  ② Quem afeta │
│ Fala       │  │ ser feito   │ ser feito   │  │  ③ Critério   │
│ Motora     │  │  ①  ②  ③    │  ①  ②  ③    │  │  ④ Código     │
│ Cognição   │  └─────────────┴─────────────┘  │               │
│ Fotossens. │  [Experimentar como: …]         │               │
└────────────┴─────────────────────────────────┴───────────────┘
```

- **A mesma mini-página nos dois lados.** Proposta: uma tela de «Matrícula na oficina de robótica» (título, imagem, texto, vídeo curto simulado, formulário, botão, aviso). Mesmo conteúdo, duas implementações. A comparação só é justa se o objeto for o mesmo.
- **Anotação textual numerada** (o ponto de design que mais melhora o entendimento): marcadores ①②③ aparecem no mesmo elemento dos dois lados. Selecionar uma anotação destaca o elemento nas duas versões. Cada anotação traz quatro linhas fixas:
  1. **Comum:** o que se faz no dia a dia.
  2. **Correto:** o que deve ser feito.
  3. **Quem fica de fora:** perfil concreto.
  4. **Referência:** critério WCAG 2.2 / eMAG, e o trecho de código.
- **«Experimentar como»**: simulações no palco (seção 5). É o que transforma comparação em vivência.
- **Endereço por perfil** (`#visao`, `#fala/voz`…): botão Voltar funciona, link compartilhável, professora abre direto num perfil.

### 3.2 Desktop × celular

| | Desktop (≥ 64rem) | Celular (≈ 390px) |
|---|---|---|
| Perfis | coluna à esquerda | botão «Perfil: Visão ▾» no topo do palco |
| Palco | duas colunas lado a lado | uma versão por vez, alternador «Comum / Acessível» fixo; anotação ① no mesmo lugar ao alternar |
| Anotações | coluna à direita | painel abaixo do palco, expansível |

Lado a lado em 390px não cabe legível. Forçar isso pioraria C-c.

### 3.3 Cuidado: «sem rolagem» não pode virar barreira
Travar a tela em `100vh` com `overflow: hidden` **reprova** o critério 1.4.10 (Reflow) e 1.4.4 (texto a 200%): quem amplia perde conteúdo. Regra: o painel ocupa a tela em condições normais, mas cada área rola por dentro quando precisa, e com zoom alto o layout vira uma coluna só. O palco é organização, não trava.

### 3.4 A versão «comum» precisa ser contida
Ela vai ter barreiras de verdade. Riscos e regras:
- **Nunca** criar armadilha de teclado real (2.1.2) nem conteúdo piscando (2.3.1, risco de crise convulsiva). Esses dois aparecem descritos/desenhados, nunca funcionando.
- A versão comum fica marcada como exemplo («Exemplo com barreiras — veja a versão acessível ao lado»), e quem usa leitor de tela recebe um resumo das barreiras em vez de ficar preso nela.
- A auditoria automática (axe) exclui só o contêiner da versão comum; todo o resto tem que passar limpo.

---

## 4. Matriz por perfil — como se faz no dia a dia × como deve ser feito

Terminologia: o PDF e o pedido usam «mudo». O termo é considerado inadequado; a Lei Brasileira de Inclusão (Lei 13.146/2015) usa «pessoa com deficiência». Use **pessoa com deficiência de fala** ou **pessoa não oralizada**. «Surdo-mudo» é incorreto: a maioria das pessoas surdas não tem impedimento de fala. Vale uma nota no próprio ODA.

### 4.1 Pessoas cegas
| Comum | Correto | Referência |
|---|---|---|
| Imagem sem `alt` ou `alt="imagem"` | `alt` descreve a função; decorativa com `alt=""` | 1.1.1 |
| `<div onclick>` como botão | `<button>` | 4.1.2, 2.1.1 |
| Ícone sem texto (lupa, X) | nome acessível (`aria-label` ou texto oculto) | 4.1.2 |
| Títulos só visuais (texto em negrito grande) | `h1–h3` reais, landmarks (`header`, `nav`, `main`) | 1.3.1, 2.4.1 |
| Link «clique aqui» | link que diz o destino | 2.4.4 |
| Mensagem de sucesso só visual | `aria-live`/`role="status"` | 4.1.3 |

**Simulação no palco:** «Tela apagada» — o palco escurece e aparece a **transcrição do que um leitor de tela anunciaria** em cada versão (comum: «botão, botão, imagem, link clique aqui»; acessível: «Matrícula, título nível 1… botão Enviar matrícula»). Transcrições escritas à mão, rotuladas como aproximação (NVDA, VoiceOver e TalkBack variam). Junto, como ligar o leitor real: VoiceOver no Mac (Cmd+F5), Narrador no Windows (Ctrl+Win+Enter), NVDA (gratuito), TalkBack no Android, VoiceOver no iPhone.

### 4.2 Baixa visão e daltonismo
| Comum | Correto | Referência |
|---|---|---|
| Cinza claro sobre branco | contraste ≥ 4,5:1 (texto), 3:1 (componentes) | 1.4.3, 1.4.11 |
| Erro só em vermelho; status só por cor | cor + texto + ícone | 1.4.1 |
| Zoom bloqueado (`user-scalable=no`), layout quebra a 200% | zoom livre, reflow em 320px | 1.4.4, 1.4.10 |
| Foco removido (`outline: none`) | foco visível e não encoberto | 2.4.7, 2.4.11 |

**Simulação:** filtros de daltonismo (protanopia, deuteranopia, tritanopia) e de baixa visão (desfoque) aplicados ao palco com SVG embutido — sem biblioteca. Mostra na hora o erro «só em vermelho» sumindo na versão comum e continuando legível na acessível.

### 4.3 Pessoas surdas e com deficiência auditiva
| Comum | Correto | Referência |
|---|---|---|
| Vídeo sem legenda | legenda sincronizada + transcrição | 1.2.2, 1.2.1 |
| Aviso só sonoro («bip» de erro) | aviso visual e textual | 1.3.3 / 1.4.1 por analogia |
| Áudio que toca sozinho | sem autoplay, ou controle de pausa | 1.4.2 |
| Só português escrito | Libras (intérprete humano é o ideal; VLibras como recurso automático) | 1.2.6 (AAA) |
| Atendimento só por telefone | canal por texto/chat | — |

**Simulação:** um «vídeo» simulado (animação + texto cronometrado, sem arquivo de mídia) com áudio desligado: versão comum sem legenda, versão acessível com legenda e transcrição. Libras: botão **«Ativar VLibras (precisa de internet)»** — carrega o script só sob demanda. Sem internet, a página explica e segue funcionando. Isso resolve a contradição «sem dependência» e a privacidade de uma vez.

### 4.4 Pessoas com deficiência de fala (não oralizadas)
WCAG 2.2 não tem critério específico para isso. A referência europeia EN 301 549 trata comunicação por texto em tempo real (seção 6). A barreira real do dia a dia:
| Comum | Correto |
|---|---|
| «Ligue para nosso 0800» como único canal | chat, e-mail, WhatsApp, formulário |
| Assistente que só aceita voz; validação de identidade por voz | sempre uma alternativa por texto/toque |
| Formulário exige falar com atendente para concluir | concluir sozinho, por escrito |

**Simulação:** um assistente «Fale seu pedido» na versão comum (só microfone) × versão acessível com o mesmo assistente aceitando texto, botões de resposta rápida e uma prancha de símbolos simples (CAA — comunicação aumentativa e alternativa). Esse perfil quase nunca aparece em material de acessibilidade web; é um diferencial do ODA.

### 4.5 Deficiência motora / nos membros superiores
| Comum | Correto | Referência |
|---|---|---|
| Só mouse; menu abre no hover | tudo por teclado, ordem lógica | 2.1.1, 2.4.3 |
| Alvos pequenos (ícone de 16px) | alvo ≥ 24×24 px CSS (ideal 44) | 2.5.8 |
| Só arrastar (slider, reordenar) | alternativa com clique/botões | 2.5.7 |
| Gestos de vários dedos, chacoalhar | ação simples equivalente | 2.5.1, 2.5.4 |
| Tempo esgotado no formulário | tempo ajustável ou sem limite | 2.2.1 |
| Redigitar dados já informados | reaproveitar, `autocomplete` | 3.3.7, 1.3.5 |
| Atalho de uma letra só | atalho com modificador ou desligável | 2.1.4 |

**Simulação «Só teclado»:** desliga o mouse no palco (cursor some, clique ignorado) e a pessoa tenta concluir a matrícula com Tab/Enter nos dois lados. Na comum, o `div` botão não recebe foco — a tarefa não fecha.

### 4.6 Acesso só por voz (motora grave, LER, mãos ocupadas)
É como pessoas usam Controle por Voz (iPhone/Mac), Acesso por Voz (Android) e Dragon (Windows). A regra que decide se funciona: **o nome falado tem que bater com o texto visível** (2.5.3 Label in Name). Botão escrito «Enviar» com `aria-label="submit-btn-2"` não responde a «clique Enviar».

**Simulação:** campo de comando + botão de microfone. A pessoa diz ou digita «clique Enviar matrícula». Na comum, não acha; na acessível, aciona. Fatos técnicos:
- Reconhecimento de voz no navegador (`SpeechRecognition`): Chrome e Edge usam serviço on-line; Safari suporta; **Firefox não suporta**. Precisa de permissão de microfone.
- Por isso o campo de texto é o caminho principal e o microfone é extra. A lição (nome visível = nome acessível) não depende do microfone.
- Aviso de privacidade igual ao do VLibras.

### 4.7 Cognição, dislexia, TDAH, autismo, deficiência intelectual
| Comum | Correto | Referência |
|---|---|---|
| Texto longo, jargão, caixa alta, justificado | linguagem simples, frases curtas, alinhado à esquerda | 3.1.5 (AAA), 1.4.8 |
| Carrossel e animação automáticos | pausar/parar; respeitar `prefers-reduced-motion` | 2.2.2 |
| Menu muda de lugar entre telas | navegação consistente | 3.2.3 |
| Erro genérico «dados inválidos» | erro diz o campo e como corrigir | 3.3.1, 3.3.3 |
| CAPTCHA de quebra-cabeça | autenticação sem teste cognitivo | 3.3.8 |
| Espaçamento rígido que quebra se o usuário aumentar | suporta espaçamento ampliado | 1.4.12 |

**Simulação:** «Ler como» — a versão comum com o texto embaralhando levemente (ilustração da experiência relatada por algumas pessoas com dislexia; rotulada como ilustração, não diagnóstico) × versão acessível em linguagem simples, com espaçamento e modo foco.

### 4.8 Fotossensibilidade e distúrbios vestibulares
| Comum | Correto | Referência |
|---|---|---|
| Banner piscando, parallax, zoom automático | nada pisca mais de 3×/s; animação desligável | 2.3.1, 2.3.3 |

**No palco:** só descrição e um desenho estático. **Nunca** demonstrar pisca-pisca real.

### 4.9 Transversal: «um corte na calçada ajuda todo mundo»
Legenda serve no ônibus sem fone; contraste serve no sol; alvo grande serve com uma mão ocupada; texto simples serve para quem lê em segunda língua. Uma tela de abertura com isso ajuda C-a (temática aderente).

---

## 5. Simulações — o que dá e o que não dá para fazer num HTML sem dependência

| Simulação | Viável offline? | Como |
|---|---|---|
| Transcrição do leitor de tela | sim | texto escrito à mão por cenário |
| Leitura em voz | sim (vozes do sistema) | `speechSynthesis` — já existe no código |
| Daltonismo / desfoque | sim | filtros SVG `feColorMatrix` / CSS `filter` |
| Só teclado | sim | bloquear eventos de ponteiro no palco |
| Controle por voz | parcial | campo de texto offline; microfone depende de navegador e rede |
| Legenda | sim | vídeo simulado (animação + texto), sem arquivo de mídia |
| Libras | **não** offline | VLibras sob demanda, com aviso |
| Fala / CAA | sim | prancha de símbolos em SVG/emoji com nome textual |
| Fotossensibilidade | não demonstrar | descrição |

O que **não** pode ser prometido: simular fielmente um leitor de tela ou a experiência de uma deficiência. O ODA deve dizer isso. Simulação gera empatia e entendimento técnico, não substitui testar com pessoas com deficiência.

---

## 6. Como o novo formato atende o enunciado

| Exigência | Onde fica no palco |
|---|---|
| E1 Habilidades, conteúdo, recursos, avaliação | aba «Sobre» no topo (mesmos 4 cartões de hoje) |
| E2 Navegação intuitiva / autonomia | perfis à esquerda, qualquer ordem; endereço por perfil; progresso visível («4 de 7 perfis vistos») |
| E3 É o conteúdo | o palco é o conteúdo |
| E4 Avaliação para o usuário | aba «Avaliação»: **desafio no palco** — uma versão comum nova, a pessoa aponta as barreiras e escolhe a correção; mais o quiz e a checklist atuais |
| E6 Sites da disciplina | aba «Sobre» ou um perfil extra «Na prática», com o que cada site oferece e o que um overlay **não** resolve |
| C-b On-line | GitHub Pages (ainda pendente) |
| C-c Layout | palco com anotação numerada, tipografia e grid revistos |
| C-d Navegabilidade | atalhos, endereço por perfil, teclado completo, celular |

A avaliação em formato de desafio é a mudança que mais sobe o valor pedagógico: o quiz pergunta; o desafio faz a pessoa **aplicar**.

---

## 7. Design — melhorias concretas

1. **Anotação numerada sincronizada** entre as duas versões (seção 3.1). Padrão de documentação de design (redline/spec annotation) aplicado ao ensino.
2. **Rótulos fixos e honestos** nas duas colunas: «Como costuma ser feito» / «Como deve ser feito». Evita «ruim/bom» — o foco é a prática, não a pessoa.
3. **Cor não é a única marca** da versão comum × acessível: rótulo, ícone e borda diferentes (coerente com 1.4.1).
4. **Escala tipográfica** com poucos tamanhos; linha de 60–70 caracteres nas anotações; fontes do sistema (zero download).
5. **Preferências** (fonte, contraste, dislexia, movimento) saem do protagonismo: viram um botão «Preferências» no topo, aplicadas ao ODA inteiro. A lição «barra não substitui código» fica explícita.
6. **Um gesto por perfil**: cada perfil abre já com a primeira anotação selecionada e um botão «Experimentar como…». Sem tela vazia.

---

## 8. Riscos e decisões

| Item | Posição |
|---|---|
| Reescrever × evoluir | O palco muda a arquitetura da página. Recomendo **reescrever o `index.html`**, reaproveitando textos, formulário, quiz, checklist, preferências e o código de leitura em voz. Um HTML único continua (estimativa: 2.500–3.500 linhas). |
| Tamanho | Cabe num arquivo; sem imagens externas (SVG embutido). |
| `file://` | Abrir com duplo clique funciona para HTML/CSS/JS. Microfone e alguns recursos de armazenamento variam por navegador em `file://` — testar no Chrome, Firefox e Safari antes de prometer. A versão on-line (Pages) é a que vale para C-b. |
| Testes | Daqui consigo: Chromium (Playwright), axe-core, teclado automatizado, 390px, zoom 200/400%. **Não** consigo: NVDA/VoiceOver/TalkBack reais nem Safari/iOS. Precisa de um teste manual seu com pelo menos um leitor de tela real. |
| Escola Digital do Paraná | Exige olhar o site e registrar fatos. Não escrever avaliação sem verificar. |
| Prazo | Não informado. Define o escopo: com pouco tempo, fazer palco + 4 perfis (visão, audição, motora/voz, cognição); fala e fotossensibilidade em seguida. |

---

## 9. Plano de execução proposto

1. Fechar decisões (seção 10).
2. Construir o esqueleto do palco (layout, perfis, alternador, anotações, endereços) com a mini-página «Matrícula» nas duas versões.
3. Perfis na ordem: Visão → Motora/Voz → Audição → Cognição → Fala → Daltonismo/Baixa visão → Fotossensibilidade.
4. Aba Sobre (E1 + sites) e aba Avaliação (desafio + quiz + checklist).
5. Testes: axe (fora do contêiner da versão comum), teclado completo, 390px, zoom 400%, offline sem VLibras, Firefox sem microfone.
6. Atualizar `explicativo-oda.md` (itens 1–7 refletindo o palco) e gerar `.docx`/`.pdf` para a entrega.
7. Merge, repositório público, Pages, colar o link.

---

## 10. Decisões que dependem de você

1. **Reescrever o `index.html` no formato palco** (recomendado) ou adaptar o atual?
2. **Mini-página do palco:** «Matrícula na oficina de robótica» serve, ou prefere outro cenário (loja, portal escolar, banco)?
3. **VLibras sob demanda** (botão, recomendado) ou sempre carregado como hoje?
4. **Prazo de entrega** — define se entram os 7 perfis ou 4 primeiro.
5. **Formato do explicativo** para a tarefa: `.docx`, `.pdf` ou `.md`.
