# gow-garage-plataforma

Recursos de **plataforma** de cada módulo do Gow Garage, aplicados pelo **Argo CD**
(Application `plataforma`). Os grupos não mexem aqui: o código de cada módulo fica no repo
`gow-garage-<modulo>`.

## Criar um módulo

Pelo **Backstage** → *Create* → **Criar novo módulo Gow Garage**. O template:
1. cria o repo `gow-garage-<modulo>` (API .NET, front, CI, manifestos);
2. abre um **PR aqui** com `modulos/<modulo>.yaml`.

Com o **merge** do PR, o Argo CD cria:

| Recurso | Nome |
|---|---|
| Namespace (`gow-garage/modulo=true`, `gow-garage/tipo`) | `<modulo>` |
| ResourceQuota / LimitRange | `limite` / `padrao` |
| NetworkPolicy | `isola-modulo` |
| Banco PostgreSQL (CloudNativePG) | `gow-garage-<modulo>-db` (pod `gow-garage-<modulo>-db-1`) |
| ConfigMap com JWT e endereços dos outros módulos | `plataforma` |
| Projeto do Argo CD | `<modulo>` |

Em seguida o ApplicationSet acha o repo do módulo (até 15 min) e o Argo CD sobe a aplicação.

## Formato

```yaml
# modulos/agenda.yaml
nome: agenda                 # = nome do arquivo; minúsculas e números
descricao: Agenda — grupo 5
tipo: grupo                  # grupo | plataforma
dono: group:grupo-5          # entidade do catálogo do Backstage
# opcional: sobrescreve a cota padrão do values.yaml
# quota:
#   limitsMemory: 6Gi
```

`tipo: grupo` entra nos endereços `Servicos__<Modulo>` de todos os módulos e no assistente
do portal (consulta somente leitura).

## Segredos

Nada aqui é segredo (a chave do JWT em `values.yaml` é a **pública**). Senhas são criadas
**dentro do cluster** pelo gerador de segredos (CronJob em `gow-garage-plataforma`).

## Remover um módulo

Apagar o arquivo remove cota, rede, ConfigMap e projeto, mas **não** o namespace nem o
banco (`Prune=false`), de propósito. Para apagar de vez: `kubectl delete namespace <modulo>`.
