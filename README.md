<p align="center"><img src="assets/capa.png" width="100%" alt="TH Promoções Gamer: preço de verdade em setup gamer"></p>

# Tbot

Robô que encontra ofertas de setup gamer, confere se o desconto é real e publica sozinho. Funciona todos os dias desde dezembro de 2026 no canal **TH Promoções Gamer**.

**[Abrir o site do canal](https://th-promocoes-gamer.vercel.app/)**

> Esta página mostra como o projeto funciona. O código fica em um repositório privado, porque a automação está em uso.

## O que ele faz

- **Ofertas:** de hora em hora, das 9h às 23h, busca produtos no AliExpress e publica uma oferta no Telegram.
- **Vídeos:** 3 vezes por dia, monta um vídeo curto com roteiro, narração, legenda e música, e publica no YouTube.
- **Avisos:** se uma rodada de ofertas falha, manda uma mensagem para o meu Telegram pessoal.

## Como funciona

```mermaid
flowchart TD
    A[Busca no AliExpress] --> B{Nota e vendas boas?}
    B -- não --> X[Descarta]
    B -- sim --> C[Compara com o histórico de preço]
    C --> D[Estima o imposto de importação]
    D --> E[Publica no Telegram]
    C --> F[Escolhe 3 produtos para o vídeo]
    F --> G[Roteiro, voz e animação]
    G --> H[Publica no YouTube]
```

## Problemas que ele resolve

**Desconto que não é desconto.** Quase tudo na loja aparece com cerca de 50% OFF. O robô guarda os preços que já viu e só chama de promoção o que caiu de verdade ou está bem acima do desconto normal da categoria.

**Imposto escondido.** O preço da loja nem sempre é o que se paga. Cada oferta sai com uma estimativa do imposto, calculada com a cotação mais recente do dólar.

**Falta de energia no meio de um envio.** Todo envio é anotado no banco antes de acontecer. Quando o computador volta, o robô sabe onde parou e não publica a mesma coisa duas vezes.

## Tecnologias

| Parte | Ferramentas |
|---|---|
| Robô | Python, SQLite |
| Vídeo | Remotion, React, TypeScript |
| Voz | ElevenLabs |
| Publicação | APIs do AliExpress, do Telegram e do YouTube |
| Site | Vercel |

## Quem faz

Projeto de [Thalyson Luiz](https://github.com/thalysonluizfernandes), estudante de Engenharia de Software. Eu decido o que construir, defino as regras e aprovo o que muda. O código é escrito com o Claude Code.

Alguns links de produtos publicados no canal são de afiliado.
