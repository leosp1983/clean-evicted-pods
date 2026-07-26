# clean-evicted-pods

## Objetivo

Remove os pods que não estão em execução (`Evicted`, `Error`, etc.) no OpenShift corporativo e de produção.

## Como funciona

O playbook (`ocp.yml`) roda em `jumphost2.example.local` e, para cada ambiente (`corp`, `prod`):

1. Autentica na API do OpenShift.
2. Lista todos os pods que não estão com `status.phase == Running`.
3. Deleta cada um deles.
4. Faz logout da API.

## Requisitos

- Ansible com acesso SSH a `jumphost2.example.local`.
- Acesso à API do OpenShift corporativo e de produção.

## Uso

```bash
ansible-playbook ocp.yml --vault-password-file .vault_pass
```

## Variáveis

- `userocp` / `passocp`: credencial de acesso à API do OpenShift (vault, `group_vars/all.yml`).

## Segurança

Hostnames internos (`oviedo03.orizon.local`, `openshift-corp.orizon.local`, `openshift.orizon.local`) foram substituídos por valores genéricos. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
