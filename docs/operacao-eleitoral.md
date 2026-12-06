# Manual de Operação Eleitoral e Implantação

Guia prático destinado à comissão eleitoral e à equipe de infraestrutura responsável por colocar o **e-Votos** em produção para eleições remotas e em trânsito.

---

## 1. Configuração de Variáveis de Ambiente (`.env`)

Todas as configurações sensíveis e de ambiente são carregadas a partir do arquivo `.env` na raiz do projeto (use `.env.example` como base):

| Variável | Obrigatória | Descrição |
| :--- | :---: | :--- |
| `DJANGO_SECRET_KEY` | Sim | Chave criptográfica do Django. A aplicação recusa iniciar sem ela fora do modo de teste. |
| `DJANGO_DEBUG` | Não | Padrão `False`. Mantenha `False` em produção. |
| `DJANGO_ALLOWED_HOSTS` | Sim (prod) | Domínios/IPs autorizados separados por vírgula (ex.: `votacao.universidade.br`). |
| `DJANGO_SECURE_SSL_REDIRECT` | Não | Padrão `true` quando `DEBUG=False`. Defina `false` apenas se o proxy reverso já redirecionar HTTPS e não encaminhar o cabeçalho esperado. |
| `DJANGO_SECURE_HSTS_SECONDS` | Não | Padrão `31536000` (1 ano) quando `DEBUG=False`. |
| `DB_ENGINE` | Não | `sqlite` (padrão) ou `mysql`. |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Se MySQL | Parâmetros de conexão ao banco MySQL/MariaDB (charset `utf8mb4`). |
| `SQLITE_PATH` | Não | Caminho customizado para o arquivo SQLite quando `DB_ENGINE=sqlite`. |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS` | Sim (SMTP) | Endereço, porta e uso de TLS do servidor SMTP institucional. |
| `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | Sim (SMTP) | Credenciais de autenticação no servidor SMTP. |
| `DEFAULT_FROM_EMAIL` | Sim (SMTP) | Remetente oficial exibido nos convites (ex.: `"Comissão Eleitoral <eleicoes@universidade.br>"`). |
| `SITE_BASE_URL` | Sim (SMTP) | URL pública completa usada na composição dos links de votação (ex.: `https://votacao.universidade.br`). |

---

## 2. Preparação do Ambiente de Produção

Recomenda-se executar a aplicação atrás de um proxy reverso (como Nginx ou Caddy) com TLS ativo e servidor WSGI (como Gunicorn):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python manage.py migrate
python manage.py collectstatic --noinput
python manage.py createsuperuser
```

Para acesso ao painel administrativo (`/painel/`), cada integrante da comissão precisa de uma conta com a flag `is_staff=True` atribuída via Django Admin (`/admin/`) ou shell administrativo.

---

## 3. Roteiro Operacional da Comissão Eleitoral

### Etapa 1 — Criação da Eleição
1. Acesse `/painel/eleicoes/nova/`.
2. Preencha título, descrição, janela oficial de votação (`Início` e `Encerramento`), marque `Eleição ativa` e informe os nomes dos membros da comissão (um por linha) que constarão na Zerésima e na Apuração.
3. **Atenção:** defina o horário de início para depois da etapa de cadastro de chapas e importação de eleitores. Após o início, edições estruturais são bloqueadas pelo sistema.

### Etapa 2 — Cadastro de Chapas
1. Na página de detalhes da eleição ou em **Chapas**, cadastre cada chapa com número único, nome, slogan e foto opcional.
2. Caso ocorra voto em branco ou nulo, o sistema já disponibiliza essas opções automaticamente na urna eletrônica; não é necessário cadastrá-las como chapas.

### Etapa 3 — Preparação e Importação do Colégio Eleitoral
Prepare uma planilha `.csv` (UTF-8), `.xlsx` ou bloco de texto com as colunas obrigatórias:

```csv
nome,email,matricula
Ana Maria Souza,ana.souza@universidade.br,202400123
Carlos Eduardo Lima,carlos.lima@universidade.br,0045198
```

Observações operacionais importantes:
* E-mails e matrículas devem ser únicos dentro da mesma eleição; registros duplicados ou com formato inválido são contabilizados e ignorados sem interromper a importação dos demais.
* Valores iniciados por caracteres interpretáveis como fórmula de planilha (`=`, `+`, `-`, `@`, `\t`, `\r`, `\n`) são bloqueados por segurança.
* Ao concluir a importação, o painel dispara automaticamente até 80 convites pendentes.

### Etapa 4 — Disparo de Convites para Grandes Listas
Caso o colégio eleitoral possua mais de 80 eleitores, ou se algum lote apresentar instabilidade temporária de SMTP:
* Utilize o botão **Enviar convites pendentes** na aba **Eleitores** (processa até 80 por acionamento), ou
* Agende o comando de gerenciamento no servidor:
  ```bash
  .venv/bin/python manage.py disparar_convites --eleicao <ID> --limite 80
  ```
  O comando mantém intervalo de `0,4 s` entre mensagens e registra eventual erro por eleitor em `erro_envio`, interrompendo o processamento diante de falha de autenticação ou limite de cota SMTP.

### Etapa 5 — Zerésima e Acompanhamento
1. Antes do horário de abertura, gere e imprima a **Zerésima** (`/painel/zeresima/?eleicao=<ID>`) para assinatura presencial ou eletrônica da comissão e fiscais.
2. Durante a votação, utilize **Eleitores** com os filtros `Erros` ou `Pendentes` para corrigir e-mails que retornaram erro de entrega (apenas para eleitores que ainda não votaram).

### Etapa 6 — Encerramento e Publicação
1. Ao atingir `data_fim`, a urna fecha automaticamente e passa a exibir o resultado público.
2. Acesse `/painel/apuracao/?eleicao=<ID>` para imprimir o Boletim de Urna oficial, colher assinaturas da comissão e baixar o CSV de comparecimento.
3. Compartilhe o link da **Auditoria Pública** (`/auditoria/<ID>/`) com os participantes para consulta do resultado, linha do tempo criptográfica e validação dos recibos de votação.
