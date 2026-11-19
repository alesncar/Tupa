# Tupã

**Varredura semanal de intimações e prazos para escritório de advocacia.**

*Tupã*, na tradição tupi-guarani, é associado ao trovão: o aviso que chega antes da tempestade. O projeto faz o mesmo com a pauta do escritório: antes da semana começar, mostra o que vence, o que chegou e quem cuida de cada item.

> Vitrine do projeto. A skill, os dados e o painel são privados. Esta página descreve o problema, a arquitetura e as decisões de projeto, sem expor dados, nomes, processos ou credenciais.

---

## O problema

Um escritório pequeno acompanha cerca de 150 processos em tribunais diferentes, cada um com seu sistema. A conferência era manual:

- intimações e prazos espalhados em vários sistemas judiciais;
- abrir um expediente no sistema do tribunal pode dar ciência e iniciar a contagem do prazo;
- o controle interno era alimentado à mão;
- os advogados não tinham uma pauta única da semana.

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

## Situação

| Parte | Situação |
|---|---|
| Implantação e treinamento da equipe | Concluídos (nov/2026) |
| Rotina semanal | Em uso |
| Robô de processos parados | Próxima etapa |

---

Desenvolvido por [Elias Alencar](https://github.com/alesncar).
