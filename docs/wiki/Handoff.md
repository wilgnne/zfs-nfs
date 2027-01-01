## Próxima sessão

O projeto está em planejamento. A prioridade é declarar volumes diretamente no Compose e no stack.yaml. O painel fica na fase 5. Nenhum componente foi implantado.

1. Ler [Arquitetura](https://github.com/wilgnne/zfs-nfs/wiki/Arquitetura), [Compose](https://github.com/wilgnne/zfs-nfs/wiki/Compose) e a [issue #1](https://github.com/wilgnne/zfs-nfs/issues/1).
2. Fazer inventário somente leitura de dois hosts Linux, um com OpenZFS e outro com Fedora CoreOS. Registrar versões, conectividade, NFS, SELinux, propagação de montagens, restrições de plugins e capacidade de laboratório. Manter detalhes privados fora do repositório.
3. Produzir uma decisão técnica com alternativas, riscos e matriz de compatibilidade. Provar em laboratório quais opções chegam ao driver no primeiro deploy e na atualização. Registrar dados observados separadamente das hipóteses.
4. Especificar o contrato da [issue #2](https://github.com/wilgnne/zfs-nfs/issues/2). Depois implementar o menor fluxo de criação, exportação e montagem com retenção. Planejar testes com um executor simulado antes de integrar um pool descartável.
5. A primeira demonstração termina quando a mesma stack relê um marcador após mudar de nó e ser recriada. Falha de NFS deve impedir uma montagem falsa.

Manter a documentação em docs/wiki e sincronizar com o repositório Git da Wiki. Usar as issues para registrar evidências e decisões. Não migrar dados reais durante a prova de conceito.
