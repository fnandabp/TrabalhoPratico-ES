# Trabalho Prático: Software Archaeology

## Integrantes
- Fernanda Peixoto Bergami
- Wendel Cassimiro Salgado

## Software analisado
Xournal++

**Link para o projeto original:** [xournalpp/xournalpp](https://github.com/xournalpp/xournalpp)

## Objetivo do trabalho
Investigar e compreender o Xournal++ a partir de evidências reais do projeto (código-fonte, documentação, issues, pull requests, commits e releases), reconstruir parte dos seus requisitos e propor uma pequena evolução.

## Resumo da proposta de evolução
**Problema:** Para entender o que acontece quando o usuário clica em "Thick", é preciso seguir o código por seis pacotes (`gui`, `actions`, `control`, `tools`, `undo`, `model`) e cinco camadas de chamadas. O fluxo pode ser confuso para alguém que não possui familiaridade com o código e não há documento explicando isso.

**Solução proposta:** Criar `development/documentation/pen-thickness/README-PenThickness.md` com a descrição do fluxo, citando funções e arquivos; os 5 diagramas; tabela dos valores de espessura padrão (conferidos em `ToolHandler::initTools`); tabela "conceito -> arquivo"; nota de simplificações dos diagramas.

**O que foi desenvolvido:** [Pull Request #7981](https://github.com/xournalpp/xournalpp/pull/7981)
  - `README-PenThickness.md` com a descrição do fluxo, a tabela de valores e a tabela de arquivos.
  - Pasta `development/documentation/pen-thickness/` com os 5 arquivos `.puml` e as imagens exportadas em `.png`.

## Conteúdo do repositório
- [Descrição do software](01-discovery/descricao.md)
- [Personas e JTBD](01-discovery/JTBD.md)
- [Evolução do software](02-processo/evolucao.md)
- [Requisitos](03-requisitos/requisitos.md)
- [Histórias de usuário](03-requisitos/historias.md)
- [UML e compreensão do sistema](04-uml/descricoes.md)
- [Evolução proposta e MVP](05-evolucao/proposta.md)
- [Implementação experimental](06-implementacao/finalizacao.md)
- [Questões éticas](07-etica/questoes.md)
- [Uso de IA](08-ia/ia.md)
