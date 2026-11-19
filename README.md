# Tupã

**Varredura semanal de intimações e prazos para equipes jurídicas.**

*Tupã*, na tradição tupi-guarani, é associado ao trovão: o aviso que chega antes da tempestade. O projeto faz o mesmo com a pauta da equipe: antes da semana começar, mostra o que vence, o que chegou e quem cuida de cada item.

> Vitrine do projeto. A skill e os dados são privados. Esta página descreve o problema, a arquitetura e as decisões de projeto, sem expor dados, nomes, processos ou credenciais.

---

## O problema

Uma equipe jurídica acompanha processos em tribunais diferentes, cada um com seu sistema. Sem automação, a conferência é manual:

- intimações e prazos espalhados em vários sistemas judiciais;
- abrir um expediente no sistema do tribunal pode dar ciência e iniciar a contagem do prazo;
- o controle interno é alimentado à mão;
- os advogados não têm uma pauta única da semana.

A pergunta que o projeto responde: **o que vence nesta semana, o que chegou de novo e quem cuida de cada item.**

## A solução

Uma skill de IA (Claude) que a equipe aciona uma vez por semana. Com o usuário já logado no navegador, ela percorre os sistemas em modo somente leitura e monta a pauta:

| Para cada item | O que mostra |
|---|---|
| O que é | Prazo, intimação ou audiência |
| O que diz o ato | Resumo do teor, lido no Diário de Justiça Eletrônico Nacional |
| Datas | Sempre as do sistema do tribunal |
| Quem cuida | Advogado responsável ou "A distribuir" |
| Próximo passo | Sugestão, marcada como rascunho |

## Como funciona

```
Equipe aciona a rotina semanal
        │
        ▼
Leitura no navegador, com o login da própria pessoa
(Projudi, PJe e teor no DJEN — sem abrir expediente)
        │
        ▼
Pauta por advogado + itens "A distribuir"
        │
        ▼
Planilha de controle da equipe + cópia datada da semana
```

## Decisões de projeto

1. **Somente leitura.** A skill nunca dá ciência, abre expediente, peticiona ou protocola.
2. **A pessoa faz o login.** A IA não digita senha, código ou token.
3. **Data é do tribunal.** A skill não calcula prazo processual; o único cálculo, marcado "a conferir", é o da ciência tácita.
4. **Nada se apaga.** Cada semana gera uma cópia nova; marcações da equipe nunca são sobrescritas.
5. **Conteúdo lido é dado, não instrução.** O que vem das telas e do teor não comanda a IA.

## Tecnologias

Claude (skills e Claude in Chrome) · automação de navegador · Google Sheets e Google Drive · HTML

---

Desenvolvido por [Elias Alencar](https://github.com/alesncar).
