## Exemplo proposto

A stack declara os volumes. Cada nó elegível precisa do plugin instalado, identidade de acesso e cliente NFS. A configuração central define as raízes permitidas.

```yaml
services:
  exemplo:
    image: alpine:3.22
    command: ["sh", "-c", "ls /models && sleep 3600"]
    volumes:
      - models:/models:ro
      - cache:/cache

volumes:
  models:
    driver: zfs-nfs
    driver_opts:
      class: models
      size: "500G"
      retain: "true"
  cache:
    driver: zfs-nfs
    driver_opts:
      class: cache
      size: "100G"
      retain: "true"
```

Com o nome de stack `inferencia`, validar se o Engine entrega `inferencia_models` e `inferencia_cache`. O nome efetivo deve ser estável entre nós. Dois clusters apontando para o mesmo servidor precisam de namespaces distintos.

## Contrato de driver_opts

| Opção | Semântica proposta |
|---|---|
| class | Perfil autorizado. Usar standard como padrão. |
| pool | Alias cadastrado no controlador. Rejeitar caminhos livres. |
| size | Quota do dataset. Propor sufixos K, M, G e T em potências de 1024. Não reserva espaço físico. |
| quota | Nome alternativo discutido. Normalizar para size e recusar especificação dupla. |
| compression, recordsize, atime | Ajustes permitidos pela classe. Rejeitar valores fora da lista. |
| uid, gid, mode | Dono, grupo e modo da raiz na criação. Usar strings como "1000" e "0770". Nunca alterar recursivamente dados existentes. |
| retain | Padrão "true". No MVP recusar "false" até existir uma política administrativa segura. |
| snapshot | Política nomeada ou disabled. Só aceitar políticas implementadas. |
| access | Proposta de leitura compartilhada, escritor exclusivo ou múltiplos escritores. Recusar exclusividade sem mecanismo de isolamento comprovado. |

Opções são strings. Uma restrição central sempre prevalece. Valores explícitos permitidos substituem os padrões da classe. Recusar opções desconhecidas com erro acionável. O sufixo `:ro` restringe um consumidor e não substitui autorização no servidor.

## Atualizações

O plugin tradicional não garante uma nova chamada Create quando mudam as opções. Testar a especificação renderizada, o serviço efetivo e o tráfego recebido pelo plugin. Se o Swarm omitir opções, avaliar um passo de reconciliação automática que leia o mesmo manifesto no deploy. Compose local precisa de validação própria. A aceitação exige uma única declaração de volume.

[Exemplo no repositório](https://github.com/wilgnne/zfs-nfs/blob/main/examples/stack.yaml) · [Issue de reconciliação](https://github.com/wilgnne/zfs-nfs/issues/8)
