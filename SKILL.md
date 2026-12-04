---
name: wordpress-plugin-testing-basics
description: Planeja, executa e documenta testes de regressão de plugins WordPress para pacotes distribuídos, hooks e jornadas de usuário.
metadata:
  version: "1.0.0"
---

# Fundamentos de testes de plugins WordPress

1. Registre a revisão exata do código ou do ZIP e as versões efetivas do WordPress, PHP, banco de dados e dependências do plugin. Use um site descartável com conteúdo fictício.
2. Escolha casos para o comportamento afetado. Priorize o ambiente mínimo suportado e o ambiente afetado pela mudança.
3. Use testes unitários para lógica isolada, testes de integração com WordPress para hooks e persistência e testes de navegador para ações na interface. Registre o resultado esperado e o papel do usuário em cada caso.
4. Quando a distribuição estiver no escopo, instale o ZIP exato e verifique a ativação e o fluxo principal. Teste atualização, desativação e desinstalação quando houver alterações de comportamento ou retenção de dados.
5. Registre o estado de cada caso por ambiente, com comandos ou evidências da interface. Após uma correção autorizada, repita o caso que falhou e as regressões pertinentes.

## Exemplo

Instale o pacote em um site novo, publique uma página com o shortcode do plugin e abra-a como visitante. Registre a ativação, os controles exibidos e o resultado da ação principal.

## Autoria e fontes

- Autoria e adaptação: Lívia Bettero (Voxiferum), conforme o [README](README.md). A edição básica deriva da skill WordPress Plugin Testing, da HumanitasTech, identificada no mesmo arquivo.
- O [padrão editorial](https://github.com/lbettero/padronizar-skills/tree/v1.0.1) orientou esta revisão, preparada com o Codex.
