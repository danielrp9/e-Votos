# e-Votos

Sistema web para realização de eleições acadêmicas remotas e em trânsito, desenvolvido em Django para viabilizar a participação de estudantes da Educação a Distância (EaD), da Licenciatura em Educação do Campo (LEC) e demais eleitores que não se encontram presencialmente na universidade no período do pleito.

---

## Contexto e Motivação

Em processos eleitorais universitários realizados exclusivamente de forma presencial, parcelas expressivas da comunidade acadêmica enfrentam barreiras geográficas ou de calendário para exercer o direito ao voto — caso de estudantes matriculados em polos EaD, discentes da LEC em período de alternância fora do campus e integrantes em viagem, estágio externo ou afastamento temporário.

O **e-Votos** foi projetado para atender a esse cenário sem abrir mão das garantias formais de uma eleição institucional:

* **Acesso remoto autenticado:** cada eleitor apto recebe um convite individual por e-mail e confirma sua identidade cadastral (matrícula) antes de acessar a cédula.
* **Sigilo do voto:** a arquitetura separa fisicamente o registro de comparecimento do registro do voto depositado na urna, impedindo o rastreamento da escolha de qualquer participante.
* **Auditabilidade pública:** zerésima imprimível antes da abertura, encadeamento criptográfico (SHA-256) entre cédulas e Boletim de Urna público após o encerramento.

---

## Principais Funcionalidades

### Para o Eleitor (Cabina Pública)
* Acesso por link exclusivo enviado ao e-mail institucional ou cadastrado (`token_convite` UUID v4).
* Confirmação de identidade via matrícula, com normalização de zeros à esquerda e bloqueio após 5 tentativas incorretas (HTTP 429).
* Cédula eletrônica com opções de chapas homologadas, voto em branco e voto nulo.
* Emissão imediata de **Recibo de Votação** imprimível (PDF via navegador) contendo apenas o código anônimo do comprovante (`codigo_comprovante` de 12 caracteres), data/hora e identificação do pleito.

### Para a Comissão Eleitoral (Painel Administrativo)
* Gestão de eleições com janelas oficiais de abertura e encerramento e cadastro nominal da comissão eleitoral.
* Cadastro de chapas com validação de imagem (`PNG`, `JPG` ou `WEBP`, até 2 MB).
* Importação em lote de eleitores via arquivo `.csv` (UTF-8), planilha `.xlsx` ou colagem direta de texto, com deduplicação por e-mail/matrícula e proteção contra *CSV/Formula Injection*.
* Disparo em lotes e reenvio individual de convites via SMTP, com acompanhamento de status (`pendentes`, `enviados`, `erros`, `votaram`).
* Emissão de **Zerésima** antes do início da votação, comprovando urna vazia (`0 == 0`) com quadro para assinaturas da comissão.
* **Apuração** liberada apenas após o encerramento oficial, com totalização por chapa, conferência de paridade, lista nominal de comparecimento em CSV e Boletim de Urna com assinatura SHA-256.

### Para Fiscalização e Comunidade (Auditoria Pública)
* Portal aberto (`/auditoria/`) com histórico de eleições encerradas agrupadas por ano.
* Linha do tempo cronológica e criptográfica da urna, exibindo a sequência de elos SHA-256 desde a abertura (hash gênese) até o encerramento.
* Verificador interativo para conferência do hash SHA-256 do Boletim de Urna ou de códigos de comprovante individuais.
* Referência direta ao commit Git em execução e ao repositório público do código-fonte.

---

## Fluxo do Processo Eleitoral

```mermaid
flowchart TD
    subgraph P["1. Preparação e Zerésima (AGENDADA)"]
        A["Comissão cria eleição, chapas e importa eleitores"] --> B["Disparo de convites individuais via SMTP"]
        B --> C["Emissão da Zerésima: 0 votos e 0 votantes"]
    end

    subgraph V["2. Votação Remota (ABERTA)"]
        D["Eleitor acessa link exclusivo (/votar/token/)"] --> E["Armazena token na sessão e redireciona (/votar/cabina/)"]
        E --> F["Confirmação da matrícula (máx. 5 tentativas)"]
        F --> G{"Transação Atômica\n(select_for_update)"}
        G -->|"Eleitor"| H["Marca ja_votou = True"]
        G -->|"Voto"| I["Grava opção + codigo_comprovante + elo SHA-256"]
        I --> J["Exibe Recibo de Votação anônimo"]
    end

    subgraph A_PUB["3. Apuração e Auditoria (ENCERRADA)"]
        K["Encerramento automático no horário limite"] --> L["Apuração por chapa e exportação de comparecimento (CSV)"]
        L --> M["Verificação da cadeia SHA-256 e paridade (Votos == Votantes)"]
        M --> N["Publicação do Boletim de Urna e auditoria pública"]
    end

    C --> D
    J --> K
```

---

## Arquitetura e Estrutura do Repositório

O sistema adota uma arquitetura monolítica modular em Django, separando camadas de apresentação (templates), regras de domínio e persistência (`models.py`), serviços especializados (`services/`), comandos de rotina (`management/commands/`) e testes automatizados.

```text
e-Votos/
├── config/                     # Configuração Django, roteamento raiz e middleware CSRF
│   ├── middleware.py           # Tratamento de Origin: null com verificação de Referer
│   ├── settings.py             # Variáveis de ambiente, segurança HTTP, SMTP e banco
│   └── urls.py                 # Rotas /admin/ e inclusão do app eleicao
├── docs/                       # Documentação técnica de engenharia de software
│   ├── arquitetura.md          # Modelo de dados, cadeia criptográfica e decisões técnicas
│   ├── operacao-eleitoral.md   # Guia operacional da comissão, SMTP e implantação
│   ├── requisitos.md           # Requisitos funcionais, não funcionais e regras de negócio
│   └── seguranca-e-auditoria.md# Modelo de ameaças, controles de sigilo e auditoria
├── eleicao/                    # Aplicação principal do domínio eleitoral
│   ├── management/commands/    # Comando disparar_convites para lotes SMTP
│   ├── migrations/             # Histórico de migrações de schema
│   ├── services/               # Lógica de apuração, auditoria SHA-256 e envio de e-mail
│   ├── templatetags/           # Filtros de apresentação (percentual_legivel)
│   ├── admin.py                # Restrições de imutabilidade no Django Admin
│   ├── forms.py                # Formulários do painel e validação de imagens/arquivos
│   ├── models.py               # Eleicao, Chapa, Eleitor, Voto e QuerySets protegidos
│   ├── painel_views.py         # Fluxo administrativo da comissão eleitoral
│   ├── views.py                # Cabina pública, urna, comprovante e auditoria
│   ├── tests.py                # Testes do fluxo de votação e auditoria
│   ├── test_painel.py          # Testes do painel administrativo e segurança
│   └── test_email_service.py   # Testes do serviço e comando de disparo SMTP
├── static/img/                 # Ativos estáticos (favicon SVG)
├── templates/                  # Templates HTML (cabina pública e painel)
├── .env.example                # Modelo de configuração de ambiente
├── manage.py
└── requirements.txt
```

Para detalhamento técnico completo, consulte os documentos em [`docs/`](docs/):
* [Especificação de Requisitos e Regras de Negócio](docs/requisitos.md)
* [Arquitetura e Modelo de Dados](docs/arquitetura.md)
* [Segurança, Sigilo e Auditoria](docs/seguranca-e-auditoria.md)
* [Manual de Operação Eleitoral e Implantação](docs/operacao-eleitoral.md)

---

## Requisitos e Execução Local

### Pré-requisitos
* **Python 3.11+** (desenvolvido e validado em Python 3.12)
* **SQLite 3** (padrão para desenvolvimento local) ou **MySQL / MariaDB** (com headers de desenvolvimento para `mysqlclient` em produção)
* Servidor **SMTP** com credenciais válidas para disparo de convites (opcional para testes locais com banco de dados)

### Passo a passo

1. **Clonar o repositório e criar o ambiente virtual:**
   ```bash
   git clone https://github.com/danielrp9/e-Votos.git
   cd e-Votos
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Instalar as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configurar as variáveis de ambiente:**
   ```bash
   cp .env.example .env
   ```
   Edite o arquivo `.env` definindo pelo menos `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=True` (apenas em ambiente local) e as credenciais SMTP quando for testar o envio de convites.

4. **Aplicar as migrações e criar um usuário administrador (`staff`):**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

5. **Iniciar o servidor de desenvolvimento:**
   ```bash
   python manage.py runserver
   ```
   * Painel da comissão: `http://127.0.0.1:8000/painel/`
   * Auditoria pública: `http://127.0.0.1:8000/auditoria/`

---

## Testes Automatizados

A suíte de testes cobre o fluxo completo da cabina de votação, bloqueio de tentativas, concorrência e integridade na apuração, painel administrativo, importação de planilhas, proteção CSRF/OWASP e disparo SMTP:

```bash
python manage.py test
```

Durante a execução de `manage.py test`, o sistema utiliza automaticamente uma chave secreta temporária em memória caso `DJANGO_SECRET_KEY` não esteja definida e desabilita redirecionamentos HTTPS forçados para isolar o ambiente de teste.

---

## Disparo de Convites em Lote

Além do disparo automático acionado após a importação de eleitores no painel, é possível processar convites pendentes via linha de comando (útil para agendamento via `cron` ou tratamento de grandes colégios eleitorais respeitando limites do provedor SMTP):

```bash
python manage.py disparar_convites --limite 80
python manage.py disparar_convites --eleicao 1 --limite 80
```

---

## Licença e Uso Institucional

Código-fonte aberto para inspeção pública durante e após os pleitos. Consulte o repositório oficial em [`danielrp9/e-Votos`](https://github.com/danielrp9/e-Votos) para acompanhar o histórico de versões auditado na página de auditoria.
