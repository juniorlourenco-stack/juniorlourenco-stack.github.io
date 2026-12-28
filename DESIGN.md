# Design system — Portfólio Junior Lourenço

Princípio: minimalismo e organização. Um padrão por tipo de conteúdo, repetido sem variação.

## Tokens
- Cor: bg `#FBFAF8`, panel `#F2EFEA`, ink `#241F21`, muted `#6B665F`, line `#E4E0D9`, accent (limão) `#E9E778` — usado só em Contato e hover do CTA primário.
- Espaço (8pt): 8 · 16 · 24 · 32 · 48 · 64 · 96 · 128.
- Tipo: Inter Tight (títulos, tracking -0.04em) e Inter (texto). Escala 13 / 16 / 20 / 28 / 56 / 88.
- Forma: card 16px, pílula 999px. Largura máxima 1120px.

## Componentes
- **Button** (primary, secondary, accent; sm 36px / md 44px).
- **Project card**: thumbnail da capa 4:3, título + ano, tags, descrição, CTA "Ver no Behance". Mesmo padrão nos 4 projetos.
- **Row**: título · descrição · categoria; usado em Sobre, Ferramentas e Experiência.
- **Section**: título 240px à esquerda, conteúdo à direita (empilha no mobile).

## Movimento
Um único momento: entrada suave (16px, 0.8s). Respeita prefers-reduced-motion.
