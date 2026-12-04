# Digital Clock Circuit

Relógio digital desenvolvido com circuitos integrados da família TTL 74LS, utilizando contadores binários **74LS93** e decodificadores/acionadores BCD para display de sete segmentos **74LS47**.

O projeto é montado em protoboards e utiliza displays de sete segmentos para apresentar os dígitos do relógio. As imagens deste repositório documentam a montagem dos estágios de contagem e da etapa de decodificação/visualização.

## Visão geral

O circuito está organizado, visualmente, em dois conjuntos principais:

1. **Contagem — 74LS93:** os circuitos integrados 74LS93 são contadores binários de 4 bits. Em conjunto com as ligações de clock, encadeamento e reset, podem formar os estágios de contagem necessários ao relógio.
2. **Exibição — 74LS47:** os circuitos 74LS47 recebem valores em BCD e convertem esses valores nos sinais correspondentes aos segmentos `a` a `g` do display de sete segmentos.

> **Atenção:** o 74LS93 é um contador binário de 4 bits; ele não é, por si só, um contador decimal de 0 a 9. A sequência desejada depende das conexões entre CKA/CKB e das entradas de reset. A configuração exata de cada estágio deve ser conferida no esquema completo do circuito.

## Imagens do projeto

### Estágios de contagem com 74LS93

![Montagem dos contadores 74LS93](images/circuito-contadores-74ls93.png)

### Decodificação com 74LS47 e displays de sete segmentos

![Montagem dos decodificadores 74LS47 e displays](images/display-74ls47.png)

## Componentes identificados

| Componente | Função no projeto | Documento técnico |
|---|---|---|
| 74LS93 | Contador binário de 4 bits | [Datasheet oficial SN74LS93 — Texas Instruments (PDF)](https://www.ti.com/lit/ds/symlink/sn74ls93.pdf) |
| 74LS47 | Decodificador/driver BCD para display de sete segmentos | [Datasheet oficial SN74LS47 — Texas Instruments (PDF)](https://www.ti.com/lit/ds/symlink/sn74ls47.pdf) |

Os PDFs oficiais também estão referenciados em [`datasheets/README.md`](datasheets/README.md). Os links apontam para a documentação do fabricante.

## Informações técnicas importantes

### 74LS93 — contador binário

- Contador ripple de 4 bits.
- Possui entradas de clock separadas (`CKA` e `CKB`).
- Possui saídas `QA`, `QB`, `QC` e `QD`.
- Possui entradas de reset que devem ser conectadas conforme a sequência de contagem desejada.
- A alimentação recomendada para a família SN74LS93 é nominalmente **5 V**; consulte os limites do datasheet do componente utilizado.

### 74LS47 — decodificador para sete segmentos

- Recebe uma entrada BCD de quatro bits.
- Disponibiliza saídas para os segmentos `a` a `g`.
- Possui saídas de coletor aberto e saídas ativas em nível baixo.
- Foi projetado para displays de **ânodo comum**.
- O dimensionamento dos resistores limitadores de corrente deve respeitar as especificações do display e do CI.

Consulte os datasheets antes de montar ou alterar as ligações, especialmente para conferir pinagem, alimentação, níveis lógicos e limites de corrente.

## Alimentação e montagem

A família 74LS normalmente opera com alimentação de 5 V. Utilize uma fonte regulada e mantenha o GND comum entre os módulos do circuito. Não exceda os limites elétricos indicados nos datasheets.

As imagens mostram uma representação da montagem em protoboard. Elas não substituem um diagrama elétrico completo: antes de energizar o circuito, confira individualmente a pinagem de cada CI, a orientação dos displays, as conexões de clock/reset e os resistores limitadores de corrente.

## Estrutura do repositório

```text
digital-clock-circuit/
├── README.md
├── images/
│   ├── circuito-contadores-74ls93.png
│   └── display-74ls47.png
└── datasheets/
    └── README.md
```

## Estado atual

Este repositório documenta a montagem apresentada nas imagens. Detalhes como a tabela completa de ligações, a origem do sinal de clock, a lógica de ajuste de cada dígito e os procedimentos de teste ainda podem ser acrescentados quando o esquema elétrico completo e os valores finais forem definidos.

## Referências

- Texas Instruments — [SN74LS93: 4-Bit Binary Counters](https://www.ti.com/product/SN74LS93)
- Texas Instruments — [SN74LS47: BCD-to-Seven-Segment Decoders/Drivers](https://www.ti.com/product/SN74LS47)
