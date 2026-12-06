# Arquitetura e Modelo de Dados

Este documento descreve a organização estrutural do **e-Votos**, o modelo entidade-relacionamento, o encadeamento criptográfico das cédulas e as decisões arquiteturais adotadas para garantir sigilo e auditabilidade.

---

## 1. Visão Arquitetural

O projeto segue o padrão MTV (*Model-Template-View*) do Django com isolamento explícito de regras de domínio e serviços:

* **Camada de Configuração (`config/`):** gerencia variáveis de ambiente (`.env`), política de cookies e cabeçalhos HTTP de segurança, seleção dinâmica de backend de banco (SQLite ou MySQL) e o middleware `NullOriginCsrfViewMiddleware`.
* **Camada de Domínio (`eleicao/models.py`):** concentra as entidades centrais e impõe invariantes de imutabilidade tanto em instância (`save()`, `delete()`) quanto em operações em lote (`QuerySet.update()`, `QuerySet.delete()`), garantindo proteção consistente mesmo fora das views (como scripts administrativos ou Django Admin).
* **Camada de Serviços (`eleicao/services/`):**
  * `email_service.py`: composição e envio MIME (`text/plain` + `text/html`) dos convites, adaptando a mensagem caso o pleito ainda esteja agendado ou já aberto.
  * `resultado_eleicao.py`: consolidação da contagem por chapa, votos brancos, votos nulos e verificação preliminar de paridade.
  * `auditoria_eleicao.py`: validação completa da cadeia SHA-256 (`verificar_integridade_votos`) e geração do Boletim de Urna com assinatura digital (`obter_dados_boletim`).
* **Camada de Interface Pública (`eleicao/views.py`):** controla o acesso via token em sessão, validação da matrícula, cabina de votação atômica, emissão do recibo e portal de auditoria pública.
* **Camada Administrativa (`eleicao/painel_views.py`):** provê o painel dedicado para usuários `staff` com dashboard, gestão de eleições/chapas, importação saneada de planilhas, gestão de convites, zerésima e apuração.

---

## 2. Modelo de Dados (Entidade-Relacionamento)

A decisão central do modelo é a **ausência de vínculo direto entre `Eleitor` e `Voto`**. Ambas as entidades referenciam `Eleicao`, mas não mantêm chave estrangeira ou identificador compartilhado entre si.

```mermaid
erDiagram
    ELEICAO ||--o{ CHAPA : possui
    ELEICAO ||--o{ ELEITOR : convida
    ELEICAO ||--o{ VOTO : recebe
    CHAPA ||--o{ VOTO : "recebe (se VALIDO)"

    ELEICAO {
        bigint id PK
        string titulo
        text descricao
        text membros_comissao
        datetime data_inicio
        datetime data_fim
        boolean ativa
        datetime criada_em
    }

    CHAPA {
        bigint id PK
        bigint eleicao_id FK
        int numero
        string nome
        string slogan
        string foto
    }

    ELEITOR {
        bigint id PK
        bigint eleicao_id FK
        string nome
        string email
        string matricula
        uuid token_convite UK
        boolean email_enviado
        datetime data_envio
        text erro_envio
        boolean ja_votou
    }

    VOTO {
        bigint id PK
        bigint eleicao_id FK
        bigint chapa_id FK "nullable (BRANCO/NULO)"
        string tipo_voto "VALIDO | BRANCO | NULO"
        string codigo_comprovante UK "12 chars"
        datetime data_registro
        string hash_anterior "64 hex chars"
        string hash_integridade "64 hex chars"
    }
```

### Restrições de Integridade no Banco
* `Chapa`: unicidade composta `(eleicao, numero)` (`unique_numero_chapa_por_eleicao`) e `on_delete=models.PROTECT` na relação com `Voto`.
* `Eleitor`: unicidades compostas `(eleicao, email)` e `(eleicao, matricula)`, além de `token_convite` único globalmente.
* `Voto`: `codigo_comprovante` único gerado com `secrets.choice` sobre `A-Z` e `0-9` (12 caracteres).

---

## 3. Cadeia Criptográfica das Cédulas (SHA-256)

Para evitar inserções silenciosas, alterações ou exclusões diretas no banco de dados após o depósito das cédulas, cada `Voto` salvo em uma eleição forma um elo encadeado ao registro imediatamente anterior da mesma eleição:

1. **Hash gênese:** para o primeiro voto de uma eleição, `hash_anterior` recebe `"0" * 64`.
2. **Serialização determinística:** no `save()` de criação (`self._state.adding`), o sistema serializa em JSON compacto ordenado por chave (`sort_keys=True`, `separators=(",", ":")`, UTF-8):
   ```json
   {
     "chapa_id": 3,
     "codigo_comprovante": "A1B2C3D4E5F6",
     "data_registro": "2026-11-25T18:30:00.123456+00:00",
     "eleicao_id": 1,
     "hash_anterior": "0000...0000",
     "tipo_voto": "VALIDO"
   }
   ```
3. **Cálculo do elo:** `hash_integridade = SHA256(json_serializado)`.
4. **Cédulas subsequentes:** cada novo voto busca o `hash_integridade` do último voto (`order_by("-pk")`) daquela eleição e o armazena em seu próprio `hash_anterior`.

Na auditoria pública e na verificação de integridade (`verificar_integridade_votos`), o sistema percorre todas as cédulas em ordem de chave primária, recalcula o hash esperado a partir do elo gênese e verifica se houve qualquer divergência na cadeia ou no pareamento com `Eleitor(ja_votou=True)`.

---

## 4. Assinatura Digital do Boletim de Urna

Ao consolidar o resultado oficial em `obter_dados_boletim`, o sistema gera uma assinatura SHA-256 sobre a estrutura canônica:
* `eleicao_id`
* `votos_por_chapa` (lista ordenada por número da chapa contendo `numero` e `total_votos`)
* `comprovantes` (lista de `codigo_comprovante` ordenada alfabeticamente)

Essa assinatura permite que qualquer participante copie o hash publicado no Boletim de Urna e o valide posteriormente no verificador da página `/auditoria/<eleicao_id>/`.

---

## 5. Decisões Técnicas Relevantes

* **Token fora da URL na etapa de votação:** a rota `/votar/<uuid:token>/` apenas transfere o token para a sessão criptografada do navegador (`request.session["token_votacao"]`) e executa redirecionamento imediato para `/votar/cabina/`. Isso reduz a exposição do token em histórico de navegador, barras de endereço compartilhadas e logs subsequentes de requisição.
* **Rotação de sessão após autenticação do eleitor:** ao validar a matrícula em `cabina()`, `request.session.cycle_key()` gera um novo identificador de sessão antes de habilitar o acesso à `/urna/`, mitigando ataques de fixação de sessão (*Session Fixation*).
* **Bloqueio de linha em transação única:** em `urna()`, `Eleitor.objects.select_for_update()` e `Eleicao.objects.select_for_update()` garantem serialização do registro do voto no banco mesmo sob cliques repetidos ou múltiplas abas abertas simultaneamente.
* **Embaralhamento vs. Ordenação de Comprovantes:**
  * Na tela administrativa de apuração (`painel_apuracao`), os comprovantes são embaralhados aleatoriamente via `random.SystemRandom().shuffle(...)` para não sugerir ordem cronológica de votação.
  * Na auditoria pública (`obter_dados_boletim`), os comprovantes são listados em ordem alfabética pelo código gerado aleatoriamente, pelo mesmo motivo: impedir inferência temporal entre horário de comparecimento e escolha.
* **Recolhimento visual da linha do tempo:** quando uma eleição ultrapassa 20 votos, `_construir_timeline_eleicao` exibe por padrão os marcos de criação e abertura, os 3 primeiros elos e os 5 últimos, oferecendo botão para expandir os elos intermediários sem comprometer a legibilidade da página.
