## Decisão inicial

O Compose expressa o estado desejado desde o MVP. Um painel futuro poderá consultar a mesma API. A criação de um volume por uma stack jamais dependerá de um cadastro manual por volume.

```mermaid
flowchart TD
  Git[Git com stack.yaml] --> Arcane --> Swarm[Docker Swarm]
  Compose[Docker Compose] --> Engine[Docker Engine no nó]
  Swarm --> Engine
  Engine --> Plugin[Plugin Go por nó elegível]
  Plugin -->|HTTPS com mTLS| API[Controlador Go no servidor de armazenamento]
  API --> ZFS[Datasets OpenZFS]
  API --> Exports[Exports NFS]
  Plugin -->|mount| Cliente[Cliente NFS do nó]
  Cliente <-->|NFS 4.2| Exports
  Exports --> ZFS
```

## Responsabilidades

| Componente | Contrato proposto |
|---|---|
| Docker Managed Plugin | Executa em cada nó elegível. Fala a API VolumeDriver, valida montagens e devolve ao Engine um caminho sob PropagatedMount. |
| Controlador | Autentica o nó, resolve a classe, serializa operações por volume e verifica o estado do dataset e do export. Não transporta os arquivos. |
| OpenZFS | Guarda dados e propriedades de identidade, classe, política e revisão. Reconstruir o inventário após reinício antes de considerar um banco externo. |
| NFS 4.2 | Transporta leituras e escritas diretamente entre cliente e servidor. O servidor central é um ponto de falha. |
| Reconciliador | Compara especificações e estado observado. A fase 2 define a origem das atualizações em Swarm e Compose local. |
| Operação | GitOps com Arcane, métricas Prometheus, painéis Grafana e auditoria. Interface administrativa na fase 5. |

## Alternativas a validar na primeira decisão técnica

- [Driver local do Docker](https://docs.docker.com/engine/storage/volumes/) monta um export conhecido. O provisionamento do dataset ficaria em outro componente.
- Um plugin ZFS local atende o host que possui o pool. Para mobilidade entre hosts, ainda é preciso publicar o armazenamento.
- [Democratic CSI](https://github.com/democratic-csi/democratic-csi) oferece `zfs-generic-nfs`. Avaliar o empacotamento e a compatibilidade com [Cluster Volumes do Swarm](https://github.com/moby/moby/blob/master/docs/cluster_volumes.md), Compose e Arcane.
- A proposta principal usa Go e a [API Docker VolumeDriver](https://docs.docker.com/engine/extend/plugins_volume/). Validar manutenção, permissões mínimas e recuperação de estado antes de confirmar a escolha.

## Limites

Começar com um servidor e NFS para todos os nós. Um bind local só entra depois de comparar permissões, cache, locks e simultaneidade. O reagendamento de um container não fornece alta disponibilidade do pool. Replicação, SMB, objetos S3 e dispositivos iSCSI têm requisitos distintos e ficam para decisões posteriores.
