# Evolução proposta

**Problema:** Para entender o que acontece quando o usuário clica em "Thick", é preciso seguir o código por seis pacotes (gui, actions, control, tools, undo, model) e cinco camadas de chamadas. O fluxo pode ser confuso para alguém que não possui familiaridade com o código e não há documento explicando isso.

**Usuário afetado:** Quem quer contribuir com o projeto e que precisa descobrir sozinho por onde o fluxo passa, por exemplo para corrigir um bug de espessura ou adicionar um nível de espessura.

**Evidências:**
   1. development/README tem uma única frase que manda para a wiki do projeto.
   2. development/documentation/ contém só documentos de funcionalidades específicas. Isso já mostra o padrão aceito: um Markdown por funcionalidade, com imagens. Não há documento sobre espessura nem de arquitetura.
   3. Busca por "uml", "architecture", "plantuml" e "mermaid" nos .md/README/.txt do repositório não retorna documentação de arquitetura.
   4. CONTRIBUTING.md pede que mudanças venham com documentação, porque "many contributors come and go", e diz que contribuições à documentação são bem-vindas.
   5. A discussão #5181 (set/2023) relata a dificuldade de quem chega ao projeto sem um ponto único de referência.
   
**Solução proposta:** Criar development/documentation/PenThickness_Readme.md com a descrição do fluxo em 7 passos, citando funções e arquivos; os 5 diagramas; tabela dos valores de espessura padrão (conferidos em ToolHandler::initTools); tabela "conceito -> arquivo"; nota de simplificações dos diagramas.

**Benefício esperado:** Reduz o tempo para localizar onde mexer em tudo que envolve tamanho de ferramenta, mostra o padrão de ação do GTK usado em outras ferramentas (cor, preenchimento) e registra o conhecimento fora da cabeça dos mantenedores.

**Prioridade:** Média. Não corrige bug nem bloqueia usuário final, mas é de baixo risco e alto valor para a comunidade.

## MVP

**O que será desenvolvido**

   1. README-PenThickness.md com a descrição do fluxo, a tabela de valores e a tabela de arquivos.
   2. Pasta development/documentation/pen-thickness/ com os 5 .puml e as imagens exportadas (.png).

**Valor entregue:** Um mapa conferido do fluxo "clicar na espessura -> traço desenhado", que um novo contribuidor consegue seguir abrindo os arquivos citados.

**Justificativa:** Os diagramas cobrem esta funcionalidade, então anexá-los é o menor caminho para entregar valor sem mudar comportamento. Como só há documentação, não há risco de regressão e a revisão do colega pode ser concreta: cada linha da tabela é aberta no código.

**Análise de impacto:** A documentação será a principal parte do código afetada, havendo novo `README-PenThickness.md` e nova pasta `pen-thickness/`.
