## Perfis iniciais para benchmark

| Classe | Uso | recordsize | Compressão | Snapshots sugeridos |
|---|---|---|---|---|
| standard | Dados gerais | 128K | lz4 | Diários |
| database | Banco compatível após validação | 16K | lz4 | Horários, coordenados com a aplicação |
| models | Pesos de inferência | 1M | off | Desativados |
| cache | KV cache e temporários | 1M | lz4 | Desativados |
| documents | Projetos e documentos | 128K | lz4 | Horários |
| backup | Cópias de segurança | 1M | lz4 | Diários |

Os valores são hipóteses. Medir antes de adotar em produção. Bancos críticos seguem em armazenamento local até testar escrita síncrona, locks, falhas e recuperação.

## Exemplo de política do controlador

```yaml
classes:
  standard:
    pool: tank
    parent: swarm/standard
    compression: lz4
    recordsize: 128K
    atime: "off"
    snapshot: daily
    retain: true
  models:
    pool: tank
    parent: swarm/models
    compression: "off"
    recordsize: 1M
    atime: "off"
    snapshot: disabled
    retain: true
  cache:
    pool: tank
    parent: swarm/cache
    compression: lz4
    recordsize: 1M
    atime: "off"
    snapshot: disabled
    retain: true
```

Um destino ilustrativo é `tank/swarm/cache/lab/inferencia_cache`. O controlador valida o namespace e o nome como componentes separados. O caminho real fica fora da stack.

## Retenção e desempenho

Testar janelas de 90 dias para documentos, 60 para projetos, 30 para aplicações e até 7 para versões de modelos quando necessário. Reservar cópia independente fora do pool. Expiração de KV cache em 24 horas exige mecanismo específico da aplicação ou limpeza coordenada. Desativar snapshots não expira arquivos.

Para Basalt, separar pesos, dados de entrada, resultados e KV cache. Comparar SSD local, NFS e cópia local de pesos com origem ZFS. Medir leitura aleatória, latência p95, tempo até o primeiro token, reutilização após reinício e troca de modelo. Comparar a rede disponível com um enlace dedicado de 10 GbE antes de recomendar compra.
