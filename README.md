# Amigo Fiel — Landing page

Landing page estática (HTML + CSS + JavaScript puro, sem dependências) para pet shop de
bairro com banho e tosa, com foco em agendamento pelo WhatsApp e no leva-e-traz gratuito.

## Estrutura

```
index.html
assets/
  css/style.css     estilos + responsividade
  js/main.js        menu mobile, scroll suave, reveal, FAQ, WhatsApp flutuante
  img/*.svg         ilustrações placeholder (trocar por fotos reais)
```

Seções na ordem do briefing: hero → faixa de selos → sobre → serviços → diferenciais →
depoimentos → FAQ → CTA final → rodapé, mais o botão fixo de WhatsApp.

## Como rodar

Basta abrir o `index.html` no navegador. Para servir localmente:

```bash
python -m http.server 5530
```

## O que trocar antes de publicar

| Item | Onde |
|---|---|
| Número do WhatsApp | `assets/js/main.js` → constante `WHATSAPP` (formato `5511999999999`) |
| Telefone do link `tel:` | `index.html` → seção `#agendar` e rodapé |
| Endereço, horário, e-mail e CNPJ | seção `#agendar` e rodapé |
| Área de atendimento do leva-e-traz | FAQ (`#duvidas`) e card "Leva-e-traz gratuito" |
| Depoimentos | seção `#depoimentos` (usar avaliações reais, com autorização) |
| Números do hero (prazo, "desde 2012") | `.hero__facts` e `.sobre__stamp` no `index.html` |
| Dados do negócio para o Google | bloco `application/ld+json` no `<head>` |

As mensagens pré-preenchidas do WhatsApp ficam no atributo `data-msg` de cada link — o
hero, a seção de serviços, o CTA final e o botão fixo mandam textos diferentes, para
você saber de onde veio o contato.

### Placeholders que precisam de dado real

`(11) 99999-9999`, `contato@amigofiel.com.br`, `Rua dos Ipês, 128`, `CNPJ 00.000.000/0001-00`,
`desde 2012` e os três depoimentos são **fictícios**, só para dar forma ao layout. Publique
apenas os dados verdadeiros da loja — e depoimentos só com autorização dos tutores citados.

## Imagens

Os arquivos em `assets/img/` são **ilustrações provisórias** em SVG, no estilo colorido e
arredondado do manifesto visual. Substitua pelas fotos reais mantendo os mesmos nomes (ou
atualizando o `src`), em `.webp` ou `.jpg`:

- `hero-pet` — pet feliz sendo cuidado (banho ou tosa) ou a recepção da loja
  (retrato, ~900×960)
- `sobre-equipe` — equipe com algum pet, ambiente da loja (~880×820)

Os serviços usam **ícones de traço inline** (SVG dentro do HTML, herdando `currentColor`),
não fotos — mantém a seção leve e sem download extra. Para usar fotos por serviço, troque
o `.card__icon` por um `<img>` e ajuste o `border-radius` no CSS.

Os `<img>` já têm `width`/`height`, `loading="lazy"` (exceto o hero, que usa
`fetchpriority="high"`) e `decoding="async"`, para não quebrar o layout nem atrasar o
carregamento no celular.

## Paleta

| Token | Valor | Uso |
|---|---|---|
| `--teal` | `#4A9B8E` | primária: CTAs, faixa de selos, CTA final |
| `--teal-600` / `--teal-700` | `#3A7E73` / `#2C6259` | hover e textos de apoio |
| `--teal-050` | `#EAF5F3` | fundo de ícones, chips e avatares |
| `--yellow` | `#FFC857` | secundária: destaques, grifo do título, selo |
| `--yellow-050` | `#FFF6E2` | fundo do card em destaque e do hero |
| `--ink` / `--muted` | `#23342F` / `#5F7069` | texto principal e de apoio |

Tipografia: **Baloo 2** 600–800 (títulos, arredondada e alegre) + **Nunito** 400–700
(texto), via Google Fonts. Raios de borda vão de 14px a 34px, e o botão principal é pill —
é o que dá o ar amigável do manifesto. Patinhas de fundo (`.paw`) e o carimbo "desde 2012"
são os elementos lúdicos; ficam escondidos no celular para não poluir.

## Acessibilidade e performance

- Skip link, foco visível, `aria-expanded`/`aria-controls` no menu e no FAQ, `role="region"`
  nos painéis, um único `h1` e hierarquia de títulos sem pulos.
- Animações respeitam `prefers-reduced-motion`; sem JS, as seções aparecem normalmente
  (a classe `js` no `<html>` é quem habilita o efeito de entrada).
- O botão fixo de WhatsApp só surge depois do hero, para não competir com o CTA principal;
  no celular ele fica só com o ícone.
- Sem framework e sem imagem raster: 1 CSS, 1 JS e 2 SVGs.
