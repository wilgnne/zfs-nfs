# zfs-nfs

O **zfs-nfs** propõe criar um dataset OpenZFS por volume Docker, exportá-lo por NFS e montá-lo no nó que executar o serviço.

**Fase atual · planejamento.** Ainda não existe um driver instalável. O primeiro objetivo é provar que dois nós conseguem usar o mesmo volume em momentos distintos, preservando os dados após remover e recriar a stack.

- [Arquitetura, stack e alternativas](https://github.com/wilgnne/zfs-nfs/wiki/Arquitetura)
- [Contrato declarativo e exemplos](https://github.com/wilgnne/zfs-nfs/wiki/Compose)
- [Classes e propriedades ZFS](https://github.com/wilgnne/zfs-nfs/wiki/Classes)
- [Ciclo de vida, segurança e recuperação](https://github.com/wilgnne/zfs-nfs/wiki/Operacao)
- [Roadmap e critérios de aceite](https://github.com/wilgnne/zfs-nfs/wiki/Roadmap)
- [Handoff para desenvolvimento](https://github.com/wilgnne/zfs-nfs/wiki/Handoff)

Comece pela [issue #1](https://github.com/wilgnne/zfs-nfs/issues/1). Acompanhe as entregas nos [seis marcos](https://github.com/wilgnne/zfs-nfs/milestones).

## Exemplo de interface proposta

```yaml
volumes:
  data:
    driver: zfs-nfs
    driver_opts:
      class: standard
      size: "20G"
```

[Stack de exemplo](examples/stack.yaml) · [Documentação versionada](docs/wiki/Home.md) · [Handoff](docs/wiki/Handoff.md) · [Issues](https://github.com/wilgnne/zfs-nfs/issues)
