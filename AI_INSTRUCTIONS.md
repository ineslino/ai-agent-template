# AI_INSTRUCTIONS.md

## Propósito

Este ficheiro define o protocolo de sessão, continuidade e execução que acompanha as regras de comportamento em `AGENTS.md`. Aplica-se a qualquer agente ou ferramenta que trabalhe neste repositório.

As regras de comportamento estão em `AGENTS.md`. A precedência entre instruções e documentação está descrita em [docs/authority.md](docs/authority.md).

## Início de sessão

### Leituras obrigatórias

Lê nesta ordem:

1. `AGENTS.md` para comportamento, decisões e limites;
2. `AI_INSTRUCTIONS.md` para este protocolo;
3. `README.md` para o propósito e o quick start;
4. `docs/project_context.md` para o âmbito e as fronteiras;
5. `docs/progress.md` para o estado actual;
6. `session_summary.md` para retomar a última sessão.

### Leituras condicionais

Lê também, quando forem relevantes para a tarefa:

- `docs/authority.md` para conflitos de precedência;
- `docs/architecture_decisions.md` para decisões técnicas;
- `docs/feature_specs/` para requisitos e critérios de aceitação;
- `docs/setup.md` para instalação, execução, testes ou troubleshooting;
- README, contratos, exemplos, configuração e testes do componente afectado.

### Resumo inicial

Antes de executar uma alteração, confirma de forma breve:

- o que está implementado;
- o que está em curso;
- o que está bloqueado;
- qual é a próxima acção imediata;
- quais são as restrições e os critérios de aceitação da tarefa.

Não dependas de contexto de conversas anteriores. Se a documentação não permitir reconstruir a realidade, identifica a lacuna antes de tomar decisões.

## Protocolo antes da implementação

Para trabalho com três ou mais passos, vários ficheiros, risco de segurança, alteração arquitectural ou âmbito ambíguo, define primeiro um plano curto com:

- objectivo e não objectivos;
- passos de execução;
- interfaces, invariantes, erros e edge cases relevantes;
- validação prevista;
- rollback;
- documentação a actualizar.

Antes de alterar:

1. verifica a documentação e a fonte de verdade do componente;
2. em Git, executa `git status --short --branch` e inspecciona o diff contra o destino relevante;
3. identifica paths permitidos e proibidos;
4. define a evidência que demonstrará o resultado;
5. confirma o alvo, o impacto, a autorização e o rollback da mutação.

Se a documentação estiver em falta, contraditória ou ambígua e isso puder mudar o âmbito, pára e pede clarificação. Se for uma correcção evidente incluída no pedido, actualiza primeiro a documentação dona da informação e regista a alteração.

## Execução

Faz a alteração mais pequena que resolva o problema. Preserva interfaces, dependências, configurações e integrações existentes quando não forem parte da alteração.

Durante a execução, descreve resumidamente cada fase, o que estás a verificar ou alterar, o comando utilizado e o resultado relevante. Mantém diagnóstico, mutação e validação distinguíveis.

Mantém diagnóstico, mutação e validação em passos distintos. Para comandos, APIs ou flags não confirmadas, consulta primeiro `--help` ou a documentação efectiva. Não confundas um exit code 0 com prova de que o estado esperado foi produzido.

Antes de acções destrutivas, externas ou difíceis de reverter, confirma o alvo e a autorização. Uma autorização para uma alteração não inclui publicação, merge, aprovação, auto-complete, force-push, eliminação ou alterações adjacentes.

Após cada edição:

- relê os ficheiros afectados;
- revê o diff completo;
- confirma que alterações preexistentes ficaram intactas;
- executa as validações relevantes.

Após uma mutação remota, relê o artefacto remoto e compara o estado observado com o resultado pedido. Se essa releitura ou comparação falhar, não declares a operação concluída.

## Verificação

Nunca declares sucesso sem evidência concreta. Executa o teste, comando ou verificação manual real, lê o resultado e distingue:

- validação estática;
- testes unitários ou com mocks;
- testes de integração;
- validação funcional do percurso real;
- validação remota ou de runtime.

Um build, health check, página acessível ou teste de configuração não prova sozinho que o comportamento funcional está correcto. Quando o comportamento mudar, reproduz o caso relevante, acrescenta ou actualiza um teste de regressão quando for viável e valida também os estados de erro aplicáveis.

Se uma validação real não puder ser executada, marca-a como `N/A`, explica o impedimento e entrega o resultado como parcialmente validado ou por resolver. Não relaxes validações para fabricar sucesso.

## Commits e pull requests

- Segue primeiro as convenções do repositório. Se não existirem, usa Conventional Commits para mensagens de commit, no idioma habitual do projecto.
- Escreve um assunto curto e fiel ao diff. Separa alterações sem relação quando isso facilitar a revisão ou a reversão. Acrescenta corpo quando o motivo, a compatibilidade ou a migração precisarem de contexto.
- Num PR, descreve o problema, o que muda e a validação executada para quem não acompanhou o trabalho. Menciona impacto, compatibilidade e rollback só quando forem relevantes.
- Antes de publicar um PR autorizado, confirma o destino e revê o título e a descrição face ao diff completo. Depois, relê o PR para verificar o resultado. Não apresentes checks ou integração por executar como concluídos.

## Documentação e continuidade

Actualiza o documento que é dono da informação:

- comportamento do agente: `AGENTS.md`;
- protocolo de sessão: `AI_INSTRUCTIONS.md`;
- propósito, âmbito ou realidade estável: `docs/project_context.md`;
- estado, bloqueios ou próximos passos: `docs/progress.md`;
- decisões técnicas significativas: `docs/architecture_decisions.md`;
- requisitos: `docs/feature_specs/`;
- setup, execução ou troubleshooting: `docs/setup.md`;
- resumo da sessão: `session_summary.md`.

Não cries documentos novos para alterações triviais nem dupliques informação. Qualquer mudança de comportamento, âmbito, arquitectura, operação ou instruções exige documentação relevante ou uma justificação explícita para não a actualizar.

## Fim de sessão

Antes de terminar uma sessão com trabalho, actualiza `session_summary.md` com:

1. data da sessão;
2. entregáveis concretos;
3. decisões e razões;
4. questões em aberto e bloqueios;
5. próximos passos exactos;
6. ficheiros modificados;
7. evidência de validação e limitações.

Actualiza também `docs/progress.md` e, quando aplicável, `docs/project_context.md` e `docs/architecture_decisions.md`. O estado deve ser factual, sem apresentar trabalho preparado ou pendente como concluído.

## Critérios de entrega técnica

O fecho deve incluir um resumo curto, copiável e agrupado por:

- diagnóstico;
- alteração;
- validação.

Lista os comandos efectivamente executados e marca cada resultado como `PASS`, `FAIL` ou `N/A`. Inclui falhas, correcções e validações pendentes, mas não exponhas credenciais, tokens ou logs extensos.

## Anti-padrões

Não:

- inventes ficheiros, comandos, resultados, versões ou fontes;
- afirmes que uma alteração foi feita sem reler o diff;
- afirmes que testes passaram sem os executar;
- prossigas perante ambiguidade material sem clarificação;
- introduzas dependências ou refactors sem benefício demonstrável;
- coloques regras específicas de um fornecedor nos ficheiros universais;
- copies credenciais, dados sensíveis ou caminhos locais para o template.
