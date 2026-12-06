# Segurança, Sigilo e Auditoria

Este documento detalha as ameaças consideradas no projeto do **e-Votos**, os controles implementados no código e os procedimentos de auditoria disponíveis para fiscais e eleitores.

---

## 1. Modelo de Sigilo do Voto

O principal risco em sistemas de votação eletrônica é a correlação entre a identidade do eleitor e a opção escolhida na cédula. O sistema mitiga esse risco por desenho (*privacy by design*):

1. **Separação estrutural das tabelas:** `Eleitor` guarda apenas `ja_votou` (booleano), sem data/hora específica de voto e sem referência a `Voto`. `Voto` guarda apenas `eleicao`, `chapa` (ou branco/nulo), `tipo_voto`, `codigo_comprovante`, `data_registro` e os hashes da cadeia.
2. **Limpeza de sessão após depósito da cédula:** imediatamente após o `commit` da transação em `urna()`, o sistema remove `eleitor_id`, `eleicao_id` e `token_votacao` da sessão do navegador.
3. **Recibo neutro:** a página `/comprovante/<codigo>/` exibe somente o nome da eleição, o horário do registro do voto e o código aleatório de 12 caracteres. Não exibe nome, matrícula nem chapa escolhida, e não é enviada por e-mail.
4. **Ausência de correlação cronológica na publicação:** o Boletim de Urna nunca exibe os códigos de comprovante na ordem em que foram gravados; apresenta-os ordenados alfabeticamente (auditoria pública) ou embaralhados via `SystemRandom` (painel de apuração).
5. **Ausência de parciais durante o pleito:** enquanto a eleição estiver aberta, nenhuma interface exibe contagem por chapa, evitando boca de urna interna ou pressão sobre eleitores que ainda votarão.

---

## 2. Matriz de Ameaças e Controles Implementados

| Ameaça / Vetor | Controle Implementado | Localização no Código |
| :--- | :--- | :--- |
| **Voto duplo por concorrência ou múltiplas abas** | `transaction.atomic()` combinado com `select_for_update()` em `Eleitor` e `Eleicao` antes de marcar `ja_votou = True` e gravar `Voto`. | [`eleicao/views.py`](../eleicao/views.py) |
| **Força bruta de matrícula na cabina** | Contagem de falhas por token na sessão; bloqueio HTTP 429 após 5 tentativas incorretas (`MAX_TENTATIVAS_MATRICULA = 5`). | [`eleicao/views.py`](../eleicao/views.py) |
| **Manipulação de eleição, chapas ou colégio eleitoral após abertura** | Validação em `save()`, `delete()` e `QuerySet.update()/delete()` impedindo alterações quando `status_atual != "AGENDADA"`, além de bloqueios equivalentes no painel e no Django Admin. | [`eleicao/models.py`](../eleicao/models.py), [`eleicao/admin.py`](../eleicao/admin.py) |
| **Adulteração ou remoção de votos direto no banco** | Encadeamento SHA-256 (`hash_anterior` → `hash_integridade`) verificado voto a voto em `verificar_integridade_votos()` e conferência `Total de Votos == Total de Votantes`. | [`eleicao/models.py`](../eleicao/models.py), [`eleicao/services/auditoria_eleicao.py`](../eleicao/services/auditoria_eleicao.py) |
| **Vazamento do token via URL / histórico / Referer** | Transferência do token para sessão com redirect imediato para `/votar/cabina/` e política `SECURE_REFERRER_POLICY = "same-origin"`. | [`eleicao/views.py`](../eleicao/views.py), [`config/settings.py`](../config/settings.py) |
| **Session Fixation** | Rotação de chave de sessão (`request.session.cycle_key()`) na transição da validação de matrícula para a urna. | [`eleicao/views.py`](../eleicao/views.py) |
| **CSRF e requisições com `Origin: null`** | Proteção CSRF padrão do Django reforçada por `NullOriginCsrfViewMiddleware`, que exige `Referer` compatível com esquema e host esperados quando `Origin` é `"null"`. | [`config/middleware.py`](../config/middleware.py) |
| **XSS, Clickjacking e Sniffing** | Escape automático do Django Template Engine, `X_FRAME_OPTIONS = "DENY"`, `SECURE_CONTENT_TYPE_NOSNIFF = True`, cookies `HttpOnly` e `SameSite="Lax"`. | [`config/settings.py`](../config/settings.py) |
| **CSV / Formula Injection** | Rejeição na importação de células iniciadas por `=`, `+`, `-`, `@`, `\t`, `\r`, `\n`; prefixação defensiva com apóstrofo (`'`) na exportação do CSV de comparecimento. | [`eleicao/painel_views.py`](../eleicao/painel_views.py) |
| **Upload malicioso em foto de chapa** | Limite de 2 MB, restrição de extensão (`.png`, `.jpg`, `.jpeg`, `.webp`) e verificação da assinatura real da imagem via `Pillow` (`Image.open` + `verify()`). | [`eleicao/forms.py`](../eleicao/forms.py) |

---

## 3. Roteiro de Auditoria de um Pleito

Este roteiro pode ser seguido por membros da comissão eleitoral, fiscais de chapa e eleitores:

### Antes da Abertura (Zerésima)
1. Acessar **Painel → Zerésima** (`/painel/zeresima/`) com a eleição selecionada.
2. Conferir a lista de chapas homologadas (números e nomes) e o total de eleitores aptos importados.
3. Confirmar o indicador `Total de Votos == Total de Votantes (0 == 0)`.
4. Imprimir ou salvar em PDF para assinatura dos membros da comissão e fiscais presentes.

### Durante a Votação
1. Acompanhar apenas os indicadores agregados no painel (total de convites enviados, falhas de SMTP e percentual de comparecimento).
2. Caso algum eleitor em trânsito informe erro de digitação no e-mail cadastrado e ainda não tenha votado, corrigir o endereço em **Eleitores** e realizar o reenvio individual.

### Após o Encerramento (Apuração e Auditoria Pública)
1. Conferir no painel (`/painel/apuracao/`) ou na página pública (`/auditoria/<eleicao_id>/`) o status **"Cadeia de votos íntegra — Nenhuma inconsistência detectada"** e a paridade entre votantes e cédulas.
2. Baixar o arquivo `comparecimento-eleicao-<id>.csv` para conferência da lista nominal de votantes pelos fiscais.
3. Verificar na linha do tempo pública a continuidade do hash gênese (`0000...0000`) até o hash final da cadeia.
4. Permitir que qualquer eleitor informe o código do seu recibo ou o hash SHA-256 do Boletim de Urna no campo **Verificar hash ou comprovante** para confirmar a inclusão de seu voto na totalização oficial.
5. Conferir o hash do commit Git exibido na página de auditoria com o código publicado no repositório oficial.
