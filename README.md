# Contas a Pagar — Gestão Partilhada

App de rateio mensal das contas da casa entre **Eliel, Gisele, Vitória e
Ezequiel**: cada conta é dividida entre os quatro, com a parte de cada um, os
adiantamentos recebidos e o que ainda falta pagar.

Usar no navegador: https://elieldoscorreios-maker.github.io/Contas-a-Pagar-/

## Separadores

- **Resumo** — total do mês, parte de cada pessoa, adiantamentos e o que
  ainda falta receber.
- **Contas** — acrescentar ou editar contas e ver o detalhe do mês.
- **Evolução** — gráfico do total mensal ao longo dos meses.

## Como usar

- **Acrescentar uma conta:** no separador Contas, preencher Descrição, Valor
  Total (€) e Divisão (igual ÷ 4, Netflix em partes iguais, ou valores
  manuais) e, se quiser, o dia do Vencimento. Tocar em “Adicionar Conta”.
- **Editar ou apagar:** cada linha da tabela tem Editar e Remover.
- **Novo mês:** botão “+ Novo Mês” no cabeçalho (copia as contas do mês
  atual, por pagar). O mês também pode ser apagado.
- **Vencimentos:** as contas por pagar com o dia vencido ficam marcadas
  como em atraso.
- **Adiantamentos:** no separador Resumo, registar cada adiantamento com
  pessoa, valor e data. O histórico do mês mostra todos os adiantamentos de
  cada pessoa (cada um pode ser apagado), e o cartão de cada um mostra o
  total adiantado, o que falta e “Quitado” quando a parte está coberta.
- **Relatório do mês:** no separador Resumo, partilhar o relatório do mês
  selecionado pelo menu de partilha do telemóvel (WhatsApp, etc.), ou copiar
  o texto. Em PDF ou imagem sai em formato de planilha — colunas Descrição,
  Valor, Eliel, Gisele, Vitória e Ezequiel, uma linha por conta e Total no
  fim; o texto traz também adiantamentos e saldo.
- **Exportar:** botão “Exportar JSON” no separador Contas (guarda uma cópia
  de segurança de todos os meses).

## Dados e sincronização

Os dados ficam guardados no dispositivo (`localStorage`) e o app funciona
offline. Quando há internet, sincroniza em tempo real com o Firebase
(configurável em “Sincronização (Nuvem)”).

O APK para Android é distribuído à parte (não está neste repositório).
