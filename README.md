# Trabalho Prático: Software Archaeology

## Integrantes
Fernanda Peixoto Bergami

Wendel Casimiro Salgado

## Software analisado
Xournal++

**Link para o projeto original:** https://github.com/xournalpp/xournalpp

## Objetivo do trabalho
Investigar e compreender o Xournal++ a partir de evidências reais do projeto (código-fonte, documentação, issues, pull requests, commits e releases), reconstruir parte dos seus requisitos e propor uma pequena evolução, de modo a justificar tecnicamente uma mudança no sistema.

## Resumo da proposta de evolução
**Problema:** Para entender o que acontece quando o usuário clica em "Thick", é preciso seguir o código por seis pacotes (gui, actions, control, tools, undo, model) e cinco camadas de chamadas. O fluxo pode ser confuso para alguém que não possui familiaridade com o código e não há documento explicando isso.

**Solução proposta:** Criar development/documentation/pen-thickness/README-PenThickness.md com a descrição do fluxo em 7 passos, citando funções e arquivos; os 5 diagramas; tabela dos valores de espessura padrão (conferidos em ToolHandler::initTools); tabela "conceito -> arquivo"; nota de simplificações dos diagramas.

**O que foi desenvolvido:** 
  - README-PenThickness.md com a descrição do fluxo, a tabela de valores e a tabela de arquivos.
  - Pasta development/documentation/pen-thickness/ com os 5 .puml e as imagens exportadas (.png).

Pull request: https://github.com/xournalpp/xournalpp/pull/7981
