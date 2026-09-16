# Claude Instructions

## Leitura obrigatória

Antes de trabalhar neste repositório, lê os ficheiros nesta ordem:

1. `AGENTS.md` para comportamento, raciocínio e limites;
2. `AI_INSTRUCTIONS.md` para o protocolo de sessão;
3. este ficheiro para a integração específica deste fornecedor.

## Âmbito

Este ficheiro contém apenas contexto necessário para a utilização com Claude. Não duplica regras universais, não define contexto do projecto e não substitui `AGENTS.md`, `AI_INSTRUCTIONS.md` ou [docs/authority.md](docs/authority.md).

Usa as capacidades específicas do fornecedor apenas quando forem compatíveis com as regras universais e com o pedido actual. Se uma capacidade não estiver disponível, continua com o processo genérico documentado no repositório.

## Projectos derivados

Ao reutilizar este template:

- mantém este wrapper apenas se Claude for suportado;
- adapta-o apenas para integrações específicas que sejam necessárias;
- coloca o contexto do projecto em `docs/project_context.md`;
- não copies para este ficheiro credenciais, identidades, caminhos locais ou regras de uma organização.

## Precedência

Se este ficheiro entrar em conflito com `AGENTS.md` ou `AI_INSTRUCTIONS.md`, prevalecem os ficheiros universais dentro do âmbito do repositório.
