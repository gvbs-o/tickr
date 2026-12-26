# Instruções para agentes de desenvolvimento

Esta política vale para todo o repositório, em todas as tarefas futuras, independentemente do agente utilizado.

**Toda alteração relevante de código, arquitetura, funcionalidade ou configuração deve ser acompanhada da atualização da documentação correspondente, dentro da mesma tarefa.**

Ao finalizar qualquer implementação, correção ou refatoração, siga esta lista.

1. Verifique se o comportamento ou a arquitetura mudou.
2. Atualize `docs/SPEC.md` se houver mudanças de escopo, requisitos, decisões ou funcionalidades.
3. Atualize `docs/ARCHITECTURE.md` se houver mudanças estruturais ou tecnológicas.
4. Atualize `README.md` se mudarem as instruções de instalação, execução ou configuração.
5. Registre mudanças relevantes em `docs/CHANGELOG.md`.
6. Confira os documentos afetados contra o código efetivamente implementado. Identifique planos como futuros e mantenha os textos concisos, sem duplicação.

Uma tarefa com impacto documental só está concluída quando todos os documentos correspondentes estão atualizados.
