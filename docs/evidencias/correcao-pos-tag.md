# Intervenções depois da tag `entrega-2` (30/11/2026)

O código da tag **não foi alterado**. Este registro documenta o que aconteceu ao religar o ambiente para gravar a demonstração.

## 1. Instâncias recriadas por imagem nova do Ubuntu

O código usa sempre a imagem Ubuntu 22.04 ARM64 mais recente (parâmetro público do SSM). A Canonical publicou uma imagem nova depois de 22/11, e o `terraform apply` **recriou o bastion e a instância da aplicação** (3 recursos substituídos). O banco não foi alterado. A aplicação foi reinstalada pelo `ansible-playbook` (`failed=0`).

**Limitação:** fixar o ID da imagem em variável evitaria a substituição inesperada.

## 2. Falha de login (HTTP 502) por rotação da senha do banco

- A senha do RDS é gerenciada pela AWS (`manage_master_user_password`) e **rotacionada a cada 7 dias**; a última rotação foi em 29/11.
- A senha nova contém o caractere `$`. O Docker Compose interpreta `$` em arquivos `env_file` sem aspas simples e entregava ao backend uma senha alterada (`password authentication failed` nos logs do RDS).

**Correção manual aplicada no sistema operacional da instância** (permitida pelo enunciado quando documentada), em `/opt/away/backend/backend.env`:

```bash
sudo sed -i -E "/^SPRING_DATASOURCE_PASSWORD='/! s/^(SPRING_DATASOURCE_PASSWORD=)(.*)\$/\1'\2'/" /opt/away/backend/backend.env
cd /opt/away && sudo docker compose up -d backend
```

Resultado: `/api/auth/health` voltou a responder 200, login dos dois usuários e listagem de assistidos funcionando, alvo do ALB `healthy`.

**Limitações conhecidas:**

- Executar o Ansible de novo desfaz a correção. A correção definitiva é colocar o valor entre aspas simples em `infra/ansible/templates/backend.env.j2`.
- A senha fica gravada na instância no momento da instalação; **na próxima rotação (7 dias) o backend volta a falhar**. A solução definitiva é a aplicação ler o segredo em tempo de execução, com um perfil de instância restrito a esse segredo (controle S5).

## 3. Ambiente ligado além do prazo e custo

O ambiente permaneceu ligado de 22/11 a 30/11. Em 30/11, o AWS Budgets registrava **US$ 44,46** de uso bruto, acima do alerta de US$ 30. O `destroy` deve ser executado logo após a gravação.
