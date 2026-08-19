# Humanos Care — LP 1 · Vacinação infantil

**Cliente:** Humanos Care Saúde — clínica de vacinação particular
**Cidade:** Barra do Garças/MT (atende também Pontal do Araguaia e Aragarças)
**Público desta LP:** mães e pais de crianças, do recém-nascido ao adolescente

Landing page única, tráfego pago. A LP de adultos e idosos vive em repositório
separado (https://github.com/AK-Media-LPs/humanos-care-lp-adultos).

## Stack

HTML e CSS puros. O JavaScript é escrito à mão e serve apenas às animações
(biblioteca Motion via CDN). **Sem framework, sem bundler, sem etapa de build.**

```
index.html      página (design aprovado no Claude Design)
support.js      runtime que renderiza o template do index.html
vercel.json     clean URLs + cache de assets
assets/         logos, símbolo da marca, fotos da clínica, mapa e favicon
                (favicon.svg, favicon-512.png, apple-touch-icon.png)
README.md       documentação de design que veio da exportação
```

## Deploy — Vercel

1. Importar este repositório no Vercel.
2. Framework Preset: **Other**.
3. Root Directory: **raiz do repositório** (o `index.html` está na raiz).
4. Sem Build Command, sem Install Command, sem Output Directory.

O `vercel.json` já entrega clean URLs, cache imutável para `assets/` e
`must-revalidate` para o HTML.

## Rastreamento

GTM `GTM-N5VM6CQM` — snippet no head e `<noscript>` no início do body.
Conferir o disparo e o clique de WhatsApp como conversão após publicar.

## Pendências sinalizadas na exportação

- Depoimentos são fictícios: substituir por reais e autorizados, ou remover a seção.
- `assets/mapa-clinica.png` é imagem estática: trocar por mapa licenciado ou embed
  autorizado antes de anunciar.

Última atualização: 19/08/2026
