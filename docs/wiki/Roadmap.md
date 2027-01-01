A implementação começa pelo contrato declarativo. Painel e integrações adicionais podem evoluir depois que o ciclo básico estiver validado. Os marcos não têm datas prometidas.

## [1. MVP declarativo](https://github.com/wilgnne/zfs-nfs/milestone/1)

### [#1 Inventariar o ambiente e validar a escolha do driver](https://github.com/wilgnne/zfs-nfs/issues/1)

Registrar versões de Docker, Compose, Swarm, OpenZFS, NFS, SELinux, CoreOS, rede, pools e limites de delegação em laboratório. Comparar driver local, plugin ZFS local, Democratic CSI zfs-generic-nfs e plugin Go.

- Publicar matriz anonimizada e decisão arquitetural
- Provar que driver_opts chega ao plugin em Compose e stack deploy, incluindo o nome efetivo e dois nós
- Mapear instalação, propagação de mounts e dependências do cliente NFS sem tocar em produção

### [#2 Especificar o contrato Compose e a identidade dos volumes](https://github.com/wilgnne/zfs-nfs/issues/2)

Definir como nome efetivo, namespace, classe e política identificam um volume. Resolver size e quota sem ambiguidade.

- Testar opções válidas, desconhecidas, caminhos inválidos e colisões entre stacks
- Definir precedência das políticas, unidades e defaults
- Incluir exemplos mínimos e de modelos somente leitura

### [#3 Construir o controlador Go e a API autenticada](https://github.com/wilgnne/zfs-nfs/issues/3)

Separar operações administrativas do tráfego NFS. Implementar consulta, garantia idempotente de existência e liberação lógica.

- Validar certificado de nó e autorização por namespace
- Testar certificado revogado, rotação, repetição e concorrência
- Isolar executor privilegiado sem aceitar comandos arbitrários

### [#4 Provisionar datasets OpenZFS com limites e retenção](https://github.com/wilgnne/zfs-nfs/issues/4)

Criar filhos somente em raízes autorizadas e persistir identidade e revisão em propriedades ZFS.

- Validar quota, compressão, recordsize, atime e permissões iniciais
- Repetir criação concorrente sem duplicar ou sobrescrever dados
- Recusar dataset preexistente sem marca e preservar dados após Remove

### [#5 Gerenciar exports NFS 4.2 restritos por cliente](https://github.com/wilgnne/zfs-nfs/issues/5)

Dar acesso apenas aos nós autorizados e manter identificadores de export estáveis.

- Validar root_squash, UID, GID e isolamento de clientes
- Reaplicar exports após reinício sem alterar exports alheios
- Testar revogação, falha parcial e recuperação

### [#6 Implementar Docker Managed Volume Plugin em Go](https://github.com/wilgnne/zfs-nfs/issues/6)

Implementar Create, Remove, Get, List, Path, Mount, Unmount e Capabilities. Validar escopo global e PropagatedMount.

- Contar referências por ID e desmontar somente na última liberação
- Falhar sem diretório local substituto se o NFS estiver indisponível
- Recuperar estado após reinício do Engine e do plugin

### [#7 Validar o MVP em Compose e Swarm com dois nós](https://github.com/wilgnne/zfs-nfs/issues/7)

Empacotar e instalar o plugin em cada nó elegível. Usar um dataset descartável para o teste completo.

- Gravar marcador em A e conferir hash após reagendamento em B
- Remover e recriar a stack preservando o marcador
- Automatizar testes Go e de integração com evidências e procedimento de reversão

## [2. Reconciliação e GitOps](https://github.com/wilgnne/zfs-nfs/milestone/2)

### [#8 Implementar classes e reconciliação das propriedades](https://github.com/wilgnne/zfs-nfs/issues/8)

Comparar estado declarado e efetivo mesmo quando Docker não repetir Create. Usar especificação do serviço quando disponível e avaliar leitura do manifesto no deploy.

- Simular plano antes de aplicar e demonstrar aumento de 20G para 50G
- Bloquear redução insegura, mudança de pool e revisões obsoletas
- Garantir convergência sem ciclos e reportar conflito entre serviços

### [#9 Integrar Arcane e GitOps ao fluxo de deploy](https://github.com/wilgnne/zfs-nfs/issues/9)

Versionar classes e stacks de exemplo. Identificar como transmitir atualizações de opções ao controlador sem entregar o socket Docker aos workers.

- Demonstrar deploy, reaplicação e reversão via Git
- Evitar segredos no Compose e no histórico
- Documentar detecção de divergências e comportamento de volumes externos

### [#10 Adotar datasets existentes sem copiar dados](https://github.com/wilgnne/zfs-nfs/issues/10)

Planejar importação declarativa por identificador previamente autorizado, protegendo datasets externos.

- Exigir adesão explícita e verificar propriedade e montagens
- Comparar permissões e hashes antes e depois
- Desfazer apenas o vínculo administrativo

### [#11 Medir caminhos local e remoto com cargas de IA](https://github.com/wilgnne/zfs-nfs/issues/11)

Comparar NFS, SSD local e bind mount no servidor. Incluir Basalt com pesos e KV cache separados.

- Medir latência p95, throughput, tempo até primeiro token e pressão de I/O
- Testar concorrência, reinício e comportamento de locks
- Habilitar caminho local apenas com equivalência de permissões e coerência

## [3. Proteção e recuperação](https://github.com/wilgnne/zfs-nfs/milestone/3)

### [#12 Automatizar snapshots e retenção por classe](https://github.com/wilgnne/zfs-nfs/issues/12)

Versionar políticas de frequência e retenção, separando cache descartável e dados persistentes.

- Testar expiração com relógio controlado
- Preservar snapshots manuais e dependências de clones
- Medir uso e distinguir expiração de arquivos da retenção de snapshots

### [#13 Exercitar clones, recuperação e exclusão controlada](https://github.com/wilgnne/zfs-nfs/issues/13)

Restaurar em dataset novo antes de qualquer troca. Separar remoção lógica e destruição administrativa.

- Verificar checksum e documentar RPO e RTO
- Bloquear destruição com consumidores ativos
- Exigir ação administrativa auditada e testar reversão

## [4. Observabilidade](https://github.com/wilgnne/zfs-nfs/milestone/4)

### [#14 Instrumentar métricas Prometheus e auditoria](https://github.com/wilgnne/zfs-nfs/issues/14)

Instrumentar controlador e plugins sem expor caminhos privados ou credenciais.

- Medir capacidade, quotas, latência, falhas, montagens e divergências
- Limitar cardinalidade e correlacionar operações por ID
- Validar dados em falhas simuladas

### [#15 Criar dashboards Grafana e alertas operacionais](https://github.com/wilgnne/zfs-nfs/issues/15)

Versionar painéis e procedimentos de diagnóstico.

- Cobrir pool degradado, saturação, NFS indisponível e snapshots atrasados
- Verificar disparo e recuperação
- Documentar ação sugerida para cada alerta

## [5. Administração híbrida](https://github.com/wilgnne/zfs-nfs/milestone/5)

### [#16 Oferecer painel administrativo sobre a API existente](https://github.com/wilgnne/zfs-nfs/issues/16)

Começar por consulta. Preservar a autoridade do Compose para recursos gerenciados por Git.

- Distinguir recursos declarados e manuais
- Aplicar permissões por função e trilha de auditoria
- Propor alterações via Git sem sobrescrever a especificação

## [6. Expansão](https://github.com/wilgnne/zfs-nfs/milestone/6)

### [#17 Avaliar publicação seletiva de datasets via SMB](https://github.com/wilgnne/zfs-nfs/issues/17)

Permitir acesso de estações pessoais apenas a compartilhamentos autorizados.

- Testar ACLs, identidade, bloqueios e gravação concorrente com NFS
- Negar publicação automática de dados internos
- Documentar compatibilidade com macOS e Windows

### [#18 Projetar replicação e múltiplos servidores ZFS](https://github.com/wilgnne/zfs-nfs/issues/18)

Avaliar send/receive incremental, seleção de servidor e cópias independentes. Comparar S3 para objetos e iSCSI para bloco em decisões separadas.

- Simular perda do servidor e recuperação sem dois escritores
- Medir RPO, RTO e custo de replicação
- Documentar limites de disponibilidade e opções de backup externo
