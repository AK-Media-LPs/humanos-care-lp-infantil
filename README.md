# Humanos Care · LP de vacinação infantil

Landing page aprovada, público de mães e pais de crianças. Repositório de UMA página.

## Sobre os arquivos deste pacote

`index.html` é **referência de design construída em HTML** — um protótipo que mostra
aparência e comportamento finais, não código de produção para copiar cru. Abre direto no
navegador e funciona como página estática (pode ser publicado como está para validação),
mas a implementação definitiva deve **recriar este design no ambiente do projeto**
(Next.js, Astro, React…), usando os padrões já estabelecidos ali. Sem ambiente definido,
recomendamos **Next.js (App Router)** ou **Astro** — a página é 100% estática, sem back-end.

**Fidelidade: alta (hi-fi).** Cores, tipografia, espaçamentos, animações e copy são finais.

```
lp-infantil/
├── index.html      LP infantil (design aprovado)
├── support.js      runtime que renderiza o template do arquivo acima
├── vercel.json     clean URLs + cache de assets
└── assets/         logos, símbolo da marca, fotos reais da clínica, mapa
```

O HTML tem três partes: `<helmet>` (fontes, GTM, reset, keyframes), o template do corpo
(marcação com estilos **inline**) e um `<script type="text/x-dc">` no fim com toda a lógica
de animação em JS vanilla. Na reimplementação, o template vira componentes e o script vira
hooks/efeitos.

> **A LP de adultos e idosos vive em repositório separado.** Este README descreve as duas
> paletas porque elas compartilham estrutura; aqui vale a coluna "LP infantil".
> A abelha animada (§5) é exclusiva desta página.

---

## 1. Dados reais do cliente (usar exatamente)

- **Clínica:** Humanos Care Saúde — atendimento **particular**, complementar ao SUS
- **Endereço:** R. Ver. Manoel Brito, 583 — Setor Sul II, Barra do Garças/MT · CEP 78600-108
- **Horário:** 09h às 18h
- **WhatsApp (todos os CTAs):** `https://wa.me/5566992623735?text=Ol%C3%A1!%20Vim%20pelo%20site%20e%20quero%20agendar.%20Pode%20me%20ajudar%3F`
- **Cidades atendidas:** Barra do Garças, Pontal do Araguaia e Aragarças
- **GTM:** `GTM-N5VM6CQM` (snippet no `<head>` + `<noscript>` no início do body)

### Regras de compliance — obrigatórias

Estas regras foram definidas com o cliente e valem para qualquer alteração futura:

1. Nenhuma afirmação de ausência de dor, promessa de resultado ou garantia de proteção.
2. Nenhum número ou estatística não confirmada pelo cliente.
3. Nenhum nome comercial de vacina em nenhum ponto da página.
4. Nenhuma imagem de frasco, ampola, seringa ou agulha.
5. Nenhuma informação sobre responsável técnico (decisão do cliente).
6. "Atendimento particular" sempre visível.

### Pendências antes de publicar

- **Depoimentos são fictícios** (Camila R. / Aragarças, Juliana M. / Barra do Garças,
  Daniele S. / Pontal do Araguaia). Substituir por depoimentos reais e autorizados **ou
  remover a seção inteira**. Depoimento fictício com cidade real em publicidade de saúde
  é risco jurídico.
- **Raio do atendimento domiciliar** não informado — a copy atual fala que a equipe
  combina endereço e horário na conversa, sem citar distância.

---

## 2. Design tokens

### Cores — LP infantil

| Uso | Hex |
|---|---|
| Azul de bloco (hero, CTA final, rodapé) | `#0B57C7` |
| Azul primário (botões, ícones de traço, kickers, links) | `#1466DC` |
| Azul de destaque (grifos, pontos, estampa, símbolo) | `#3A86FF` |
| Azul suave (blocos claros, chips, ícones de fundo) | `#EAF2FF` |
| Creme de fundo (`main`) | `#FAF8F4` |
| Tinta de texto | `#1E2450` |
| Branco (cartões) | `#FFFFFF` |
| Estampa de bichinhos sobre azul | `#8FBAFF` a 13% |

Textos claros sobre azul: `rgba(238,241,252,0.88–0.94)`.
Textos secundários sobre creme: `rgba(20,25,58,0.6–0.76)`.

### Cores — LP adultos e idosos

Mesma estrutura, azul mais sóbrio (transmite confiança e autoridade):

| Uso | Hex |
|---|---|
| Azul de bloco | `#0E4C8F` |
| Azul primário | `#1465B0` |
| Azul de destaque | `#4A90D9` |
| Azul suave | `#EAF1F8` |
| Neutro de fundo | `#F5F7FA` |
| Tinta de texto | `#16283F` |
| Estampa sobre azul | `#A9CBE8` |

### Tipografia

```html
<link href="https://fonts.googleapis.com/css2?family=Gabarito:wght@400..900&family=Hanken+Grotesk:ital,wght@0,300..800;1,400..600&display=swap" rel="stylesheet">
```

- **Gabarito** — títulos e números. Pesos 500/700/800, `letter-spacing: -0.025em`,
  `line-height: 1.04–1.24`.
- **Hanken Grotesk** — corpo, rótulos e botões. Pesos 400/600/700; itálico 500 na
  assinatura "Vacinar é cuidar — e cuidado não se adia."

Escala fluida (todos os tamanhos são `clamp`):

| Elemento | Tamanho |
|---|---|
| H1 linha 1 (peso 500) | `clamp(1.38rem, 3.2vw, 2.45rem)` |
| H1 linha 2 (peso 800) | `clamp(1.9rem, 5.2vw, 3.95rem)` |
| H2 de seção (peso 700) | `clamp(1.95rem, 4.2vw, 3.15rem)` |
| H3 de card (peso 700) | `clamp(1.3rem, 1.9vw, 1.6rem)` |
| Parágrafo do hero | `clamp(0.98rem, 1.3vw, 1.24rem)` / `line-height 1.65` |
| Corpo | `1rem–1.16rem` / `line-height 1.6–1.7` |
| Kicker (uppercase, 700) | `0.84rem`, `letter-spacing 0.15em` |
| Números grandes (01/02/03) | até `clamp(3rem, 7vw, 6rem)`, `letter-spacing -0.04em` |

Os títulos multiplicam o tamanho por `var(--hc-scale, 1)` — ver §6 (tweak de escala).

### Grid, espaçamento e forma

- Container: `max-width: 1240px; margin: 0 auto;` padding lateral `clamp(22px, 4vw, 48px)`.
- Padding vertical de seção: `clamp(72px, 9vw, 124px)`.
- Blocos coloridos flutuantes: `border-radius: clamp(28px, 4vw, 48px)`, margem lateral
  `clamp(10px, 2vw, 24px)` e margem vertical própria (respiro maior onde bloco claro
  encontra bloco escuro).
- Raios: cartões `22–26px`; cartões pequenos/boxes `16px`; botões `14px`; chips `999px`.
- Sombras: cartão `0 4px 22px rgba(20,25,58,0.07)`; cartão elevado
  `0 6px 30px rgba(20,25,58,0.08)`; box flutuante `0 14px 30px rgba(10,14,34,0.22)`;
  botão primário `0 14px 30px rgba(20,102,220,0.34)`.
- Grades de card: `repeat(auto-fit, minmax(min(100%, 280–300px), 1fr))`, gap
  `clamp(16px, 2vw, 26px)`.
- Alvo de toque mínimo: 48px (botões do hero têm `min-height: 56px`).

---

## 3. Seções, na ordem

Mesma sequência nas duas páginas (`data-screen-label` marca cada uma no HTML):

1. **Hero** — logo branco (`clamp(186px, 40vw, 252px)`), assinatura em itálico à direita,
   kicker "Clínica de vacinação infantil · Particular", H1 em duas linhas com contraste
   de peso, parágrafo de apoio, CTA de WhatsApp e redutor de fricção
   ("Atendimento particular · Resposta rápida, sem compromisso"). À direita, a cena
   ilustrada da caderneta (SVG, 88% da coluna) com três boxes flutuantes ao redor e a
   pílula "Antes · Durante · Depois" abaixo. Na base, **faixa horizontal em loop**
   (marquee) que serve de divisor entre o hero e a seção seguinte — é filha direta do
   `<section>`, full-bleed.
2. **Dores** — "Três coisas fazem a vacinação atrasar. Nenhuma delas é culpa sua." Três
   cards (um deles azul escuro) acolhendo sem culpar.
3. **Antes, durante e depois** — o arco do cuidado em três tempos, com números 01/02/03
   em escala dominante que reagem ao scroll.
4. **Quem a gente atende** — faixas de idade (recém-nascido → adolescente na infantil;
   adulto → idoso na de adultos), sem citar nome de vacina.
5. **Manifesto** — bloco centralizado, tipografia grande: "Vacinar com acolhimento — pro
   filho e pra mãe."
6. **Por dentro da clínica** — grid assimétrico com **fotos reais** (consultório,
   acolhimento, fachada, refrigeração) e legendas sobre gradiente.
7. **Atendimento domiciliar** — cartão branco largo, três passos (contato no WhatsApp,
   combinação de dia e horário, equipe chega com as doses em caixa térmica validada).
8. **Além da aplicação** — bloco azul: aviso da próxima dose no WhatsApp, atendimento em
   casa, pagamento facilitado.
9. **Perguntas frequentes** — lista de perguntas com respostas curtas.
10. **Cobertura regional** — Barra do Garças, Pontal do Araguaia e Aragarças; quem vem de
    fora resolve tudo em uma visita.
11. **Onde fica a clínica** — duas colunas: endereço completo + horário + CTA à esquerda;
    **mockup de iPhone** com mapa (imagem) e HUD branco à direita.
12. **CTA final** — bloco azul com estampa suave, headline, parágrafo e botão.
13. **Depoimentos** — três cards (ver pendência acima).
14. **Rodapé** — logo branco, endereço reduzido, WhatsApp, cidades atendidas, atendimento
    particular. **Sem responsável técnico.**

---

## 4. Interações e animação

Biblioteca: **Motion** (vanilla) — `https://cdn.jsdelivr.net/npm/motion@11.11.17/dist/motion.min.js`.
Regra geral: animar **apenas `transform` e `opacity`**; `prefers-reduced-motion: reduce`
desliga tudo e entrega a página estática e legível.

| Efeito | Comportamento |
|---|---|
| Barra de progresso | `position: fixed`, 3px, `scaleX` conforme o scroll (z-index 60) |
| Entrada de blocos | IntersectionObserver + `opacity/y`, com stagger de ~0,07s em grades |
| Títulos | wipe vertical via `clip-path: inset(0 0 108% 0) → inset(0 0 -12% 0)` + `y 18→0`, 0,72s; **com trava de segurança de 950ms** que libera o título caso a animação não dispare |
| Números 01/02/03 | escala e opacidade acompanham a passagem pelo centro da tela (piso de opacidade 0,82) |
| Fotos | parallax contínuo dentro da moldura (`scale(1.14)` + `translateY`) |
| Texto do hero | sobe mais rápido que a ilustração ao rolar (scrub) |
| Faixa (marquee) | `x: 0 → -50%` em loop linear de 36s, conteúdo duplicado |
| Cena da caderneta | entrada em spring, marcadores de confirmação em stagger de ~0,08s, flutuação lenta em loop |
| Balão de conversa | 4 mensagens em rotação a cada 3s — saída 0,28s, entrada 0,34s com 0,2s de atraso (nunca duas visíveis ao mesmo tempo). Mensagens ficam sobrepostas em `display: grid` (mesma célula) para a altura ser automática |
| Boxes flutuantes | `position: absolute` com coordenada própria em % + flutuação `y` |
| Mockup de iPhone | inclina em 3D acompanhando o ponteiro (`rotateX/rotateY` em spring) e volta suave ao sair; entrada em spring no scroll |
| Abelha (só LP infantil) | ver §5 |

### Boxes flutuantes do hero (LP infantil)

Três cartões orbitando a ilustração, **sem eixo compartilhado** (alturas distintas),
mesma largura, mesmo raio, mesma sombra, mesmo padding (`12px 16px 14px`), título ao
lado do ícone (grid de 2 colunas) e linha de apoio na largura inteira:

| Box | Posição | Conteúdo |
|---|---|---|
| Balão da marca | superior esquerdo | "Humanos Care" + 4 mensagens em rotação: caderneta revisada dose por dose → aplicação sem pressa, com colo → aviso da próxima dose no WhatsApp → se preferir, a gente vai até você |
| Abelhinha | inferior esquerdo | "Abelhinha · alivia e distrai na hora da picada" |
| Brinquedoteca | lado direito, meia altura | "Brinquedoteca · ele brinca enquanto você resolve" |

Regras a preservar: nenhum box cobre a ilustração, nenhum box encosta em outro, altura
sempre automática (nunca `height` fixo — foi a causa de texto vazando), e a **ponta do
balão aponta para a ilustração** (borda direita no desktop; no mobile ela vira para o
lado em que a ilustração ficar após o empilhamento).

### Responsivo

Breakpoint de comportamento: **700px**, tratado em JS (`applyMobile()`), o que deve virar
media query na reimplementação:

- `data-mob-hide` some no celular (pílula, boxes laterais, apoios longos).
- `data-mob-full` / `data-mob-short`: o parágrafo do hero tem versão curta no celular
  (menos texto, leitura mais leve).
- O balão sai do posicionamento absoluto e entra no fluxo, junto da ilustração.
- A ilustração vai a 100% da coluna.
- Nenhuma rolagem horizontal; alvos de toque ≥ 48px.

---

## 5. Abelha animada (exclusiva da LP infantil)

Personagem em camada `position: fixed` sobre a página (`z-index: 45`), desenhada em SVG
(sem dependência externa), com asas em `@keyframes`.

- **Voo de borda:** ela ocupa só os corredores de respiro — as faixas laterais fora do
  container de 1240px. Os corredores são medidos a partir do `getBoundingClientRect()` do
  container, não por fórmula de viewport.
- **Movimento próprio:** a oscilação roda no relógio dela (soma de senos com períodos
  diferentes e tempo deformado, que gera acelerações, desacelerações e pausas curtas), de
  modo que ela continua viva com a página parada. O scroll apenas reposiciona a base
  vertical, com atraso suave.
- **Troca de lado:** decidida por três ondas lentas e desiguais (a cada ~15–25s), com
  travessia de ~6s que sobe pela faixa de ar do topo, serpenteia e desce do outro lado.
- **Desvio:** a cada 3 frames ela testa três pontos ao longo do próprio corpo; se houver
  título, parágrafo, botão, imagem, box ou faixa embaixo, recebe um empurrão para fora do
  bloco — nunca atravessa texto.
- **Fallback (autorizado pelo cliente):** quando não existe corredor livre (telas abaixo
  de ~1270px, inclusive celular), ela **estaciona** num canto discreto escolhido entre
  seis candidatos, testando o retângulo dela contra os retângulos reais do conteúdo até
  achar interseção zero, e desaparece suavemente quando a hero sai de cena.
- `prefers-reduced-motion`: estática, discreta.

Leitura de scroll: nesta página quem rola é o `body`, então todo cálculo usa
`document.body.scrollTop || document.documentElement.scrollTop` e
`Math.max(body.scrollHeight, documentElement.scrollHeight)`. Manter essa robustez.

---

## 6. Estado e configuração

Nenhum estado de aplicação, nenhuma requisição de dados — as páginas são estáticas e todo
o CTA é um link externo para o WhatsApp. O que existe:

- `--hc-scale` (padrão `1`): multiplicador de escala tipográfica dos títulos, exposto
  como controle de ajuste (faixa 0,9–1,15). Na implementação pode virar uma constante CSS.
- Flags de layout por largura (`applyMobile`) → media queries.
- Observers de scroll para reveals, scrub e barra de progresso.

## 7. Assets

Todos em `assets/`, todos originais do cliente ou gerados para a marca:

| Arquivo | Uso |
|---|---|
| `logo-humanoscare-branco-total.svg` | logo do topo (todos os elementos em branco) |
| `logo-humanoscare-branco.svg` | logo do rodapé (variante com símbolo em azul claro) |
| `logo-humanoscare.svg` | logo em fundo claro (reserva) |
| `marca-simbolo.svg` | símbolo da marca — ícone do balão e marca d'água a 11% |
| `marca-figura.svg`, `marca-figura-azul.svg` | figura do símbolo isolada (reserva) |
| `foto-consultorio.jpg` | consultório com a parede estampada |
| `foto-acolhimento.jpg` | poltrona de aplicação |
| `foto-fachada.jpg` | fachada da clínica |
| `foto-vacinas-refrigeradas.jpg` | refrigerador científico com registro de temperatura |
| `mapa-clinica.png` | mapa exibido dentro do mockup de iPhone (imagem estática — **não** usar captura de serviço de mapas em produção; substituir por mapa licenciado ou embed autorizado) |

A estampa de bichinhos dos fundos é um SVG inline em `background-image` (silhuetas chapadas,
opacidade aplicada no grupo para não criar manchas de sobreposição).

## 8. Deploy (fluxo do cliente)

1. Subir esta pasta no repositório próprio desta LP (Claude Code).
2. Importar no Vercel como **projeto estático** — sem build step, sem framework preset.
3. `vercel.json` já entrega clean URLs, cache imutável para `assets/` e
   `must-revalidate` para o HTML.
4. Conferir GTM disparando e o clique do WhatsApp como conversão.
5. Antes de anunciar: resolver as pendências do §1 (depoimentos e mapa).

> As duas LPs são repositórios e projetos Vercel independentes. Cada uma responde na raiz
> do próprio domínio/subdomínio — não há rota `/infantil` ou `/adultos`.
## 9. Checklist de aceite

- [ ] Nenhum título quebrando em menos de 4 palavras por linha no desktop
- [ ] Contraste mínimo AA em todo texto
- [ ] Nenhuma imagem cortada ou deformada
- [ ] Nenhum elemento decorativo sobre texto
- [ ] Faixa horizontal na base do hero, full-bleed, nas duas páginas
- [ ] Boxes do hero sem sobreposição entre si e sem cobrir a ilustração
- [ ] Ponta do balão apontando para a ilustração (desktop e mobile)
- [ ] Abelha nunca sobre texto; estática com `prefers-reduced-motion`
- [ ] Sem rolagem horizontal em 390px
- [ ] Página legível com JavaScript desativado
