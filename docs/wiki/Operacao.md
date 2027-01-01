## Ciclo de vida proposto

1. **Create** valida identidade, classe e quota. Serializar por volume. Em repetição, confirmar propriedade, dataset e export. Se o export falhar, registrar estado incompleto e permitir recuperação sem destruir dados.
2. **Mount** verifica o servidor, a origem e o tipo de filesystem. Retornar erro se a montagem falhar. Nunca entregar o diretório local vazio. Associar cada consumidor ao seu ID.
3. **Get, List, Path e Capabilities** expõem recursos autorizados e estado real. Testar a semântica global do driver em mais de um Engine.
4. **Unmount** remove uma referência e desmonta na última liberação. Recuperar referências e montagens após reinício antes de conceder acesso conflitante.
5. **Remove** libera o vínculo lógico. Preservar o dataset, inclusive após remover a stack. Recriar pelo mesmo identificador reanexa os dados. Exclusão definitiva fica em operação administrativa separada, autenticada e auditada.

## Reconciliação

| Mudança | Política |
|---|---|
| 20G para 50G | Validar teto e capacidade, aplicar e reler quota |
| Redução | Bloquear por padrão, avaliar ocupação e snapshots |
| Compressão e recordsize | Informar efeito sobre novas gravações ou arquivos, sem reescrita automática |
| Política de snapshot | Atualizar agenda, protegendo snapshots manuais |
| Pool ou dataset pai | Planejar migração explícita, verificação e reversão |
| Dataset existente | Exigir adoção explícita, simular e comparar identidade, permissões e hashes |
| Serviço em outro nó | Autorizar o destino, validar política de escritores e remontar |
| Controlador fora do ar | Bloquear novos acessos sem autorização verificável, preservar montagens ativas quando possível |

## Fronteiras de segurança

mTLS identifica nós na API. O tráfego NFS exige proteção própria. Restringir exports e rede, manter root_squash, definir UID e GID e avaliar Kerberos ou transporte protegido onde necessário. Limitar a delegação ZFS às raízes cadastradas. Nunca publicar credenciais, endereços internos ou caminhos privados. Não conceder acesso geral ao socket Docker ao controlador.

O modo de escritor exclusivo precisa impedir um nó isolado de continuar gravando. Até validar esse mecanismo, rejeitar essa garantia. Não misturar bind local e NFS sem validar locks e coerência.

## Ensaio de recuperação

Usar um pool descartável. Criar a stack, gravar um marcador e registrar SHA-256. Reagendar, reiniciar o Engine, remover e recriar a stack, verificando o hash em cada etapa. Simular falha NFS antes do mount e export interrompido após Create. Confirmar que o diretório local segue vazio. Testar restauração em clone isolado antes de qualquer troca.
