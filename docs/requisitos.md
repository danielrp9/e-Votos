# Especificação de Requisitos e Regras de Negócio

Este documento formaliza os requisitos funcionais, requisitos não funcionais e regras de negócio do sistema **e-Votos**, considerando seu propósito de atender eleições universitárias com votação remota e em trânsito (estudantes EaD, discentes da LEC e eleitores ausentes do campus).

---

## 1. Atores do Sistema

| Ator | Descrição | Interface Principal |
| :--- | :--- | :--- |
| **Eleitor** | Estudante ou membro apto da comunidade acadêmica listado no colégio eleitoral do pleito. | Cabina pública (`/votar/`, `/votar/cabina/`, `/urna/`, `/comprovante/`) |
| **Comissão Eleitoral (`staff`)** | Membro autenticado com permissão `is_staff` responsável por configurar o pleito, homologar chapas, importar eleitores, emitir zerésima e homologar apuração. | Painel administrativo (`/painel/`) e Django Admin (`/admin/`) |
| **Auditor / Comunidade** | Qualquer cidadão ou fiscal de chapa interessado em verificar resultados, paridade e integridade criptográfica de eleições encerradas. | Portal de Auditoria Pública (`/auditoria/`) |

---

## 2. Requisitos Funcionais (RF)

### Gestão do Pleito (Comissão Eleitoral)
* **RF-01 — Autenticação da Comissão:** O acesso ao painel administrativo deve exigir autenticação de usuário com permissão `is_staff`. Usuários autenticados sem essa permissão devem ser recusados.
* **RF-02 — Cadastro de Eleição:** A comissão deve poder cadastrar e editar eleições (enquanto agendadas) informando título, descrição, lista nominal dos membros da comissão, data/hora de início, data/hora de encerramento e indicador de eleição ativa.
* **RF-03 — Cadastro de Chapas:** A comissão deve poder cadastrar chapas vinculadas a uma eleição agendada, com número único por pleito, nome, slogan opcional e foto opcional (`PNG`, `JPG` ou `WEBP`, até 2 MB).
* **RF-04 — Importação de Eleitores:** O painel deve aceitar a importação de eleitores (`nome`, `email`, `matricula`) por arquivo `.csv` (UTF-8), planilha `.xlsx` ou texto colado (delimitado por vírgula, ponto-e-vírgula ou tabulação), fornecendo também um modelo CSV para download.
* **RF-05 — Gestão e Reenvio de Convites:** A comissão deve poder consultar eleitores por eleição, filtrar por status de envio e comparecimento, corrigir o e-mail de eleitores que ainda não votaram, reenviar convites individuais e acionar disparos em lote.
* **RF-06 — Emissão da Zerésima:** Antes ou durante a janela de votação (enquanto não encerrada), o painel deve gerar um relatório imprimível listando eleitores aptos, chapas homologadas, contagem atual da urna (esperado `0 == 0` antes da abertura) e campos de assinatura dos membros da comissão.
* **RF-07 — Apuração e Boletim Oficial:** Após o encerramento do pleito, o painel deve liberar a totalização por chapa, percentuais sobre votos válidos, votos brancos, votos nulos, conferência de paridade, códigos de comprovante embaralhados, assinatura SHA-256 do boletim e exportação da lista nominal de comparecimento em CSV.

### Votação Remota (Eleitor)
* **RF-08 — Acesso por Link Exclusivo:** O acesso à votação deve ocorrer por meio de URL contendo o `token_convite` (UUID v4) único do eleitor.
* **RF-09 — Confirmação de Identidade:** Antes de exibir a cédula, o sistema deve exibir o nome do eleitor de forma parcialmente mascarada e exigir a digitação da matrícula correspondente.
* **RF-10 — Registro do Voto na Urna:** O eleitor autenticado na cabina deve poder escolher uma chapa homologada da respectiva eleição, voto em branco ou voto nulo, recebendo em seguida um recibo com código de comprovante alfanumérico de 12 caracteres, com opção de cópia e impressão/salvamento em PDF.
* **RF-11 — Tratamento de Estado do Pleito:** Caso o eleitor acesse o link antes do início, deve visualizar o aviso de eleição agendada com a data de abertura; caso acesse após o encerramento, deve visualizar a página pública de resultado (sem opções de voto); caso já tenha votado e a eleição esteja aberta, deve visualizar a confirmação de voto já registrado.

### Transparência e Auditoria Pública
* **RF-12 — Portal de Auditoria:** O sistema deve disponibilizar consulta pública de eleições encerradas agrupadas por ano, apresentando resumo de comparecimento, resultado por chapa (quando íntegro), lista ordenada de comprovantes, hash SHA-256 do Boletim de Urna e verificador por hash ou comprovante.
* **RF-13 — Linha do Tempo Criptográfica:** A auditoria pública deve apresentar a sequência cronológica de criação do pleito, abertura/zerésima, elos SHA-256 das cédulas computadas e encerramento, sem expor identidade do eleitor nem conteúdo do voto.

---

## 3. Requisitos Não Funcionais (RNF)

* **RNF-01 — Sigilo e Desvinculação:** Não pode existir relacionamento no banco de dados (chave estrangeira, tabela associativa ou log aplicativo) entre `Eleitor` e `Voto`.
* **RNF-02 — Atomicidade e Controle de Concorrência:** O registro do voto e a marcação de comparecimento devem ocorrer dentro de uma mesma transação atômica com bloqueio pessimista (`select_for_update`), prevenindo votos duplicados por duplo clique ou requisições simultâneas.
* **RNF-03 — Proteção contra Força Bruta na Cabina:** O sistema deve bloquear temporariamente a sessão após 5 tentativas consecutivas de matrícula incorreta (HTTP 429).
* **RNF-04 — Integridade Verificável:** Cada voto deve compor uma cadeia de hashes SHA-256 encadeada ao voto anterior da mesma eleição, permitindo detectar adulteração ou remoção posterior no banco de dados.
* **RNF-05 — Blindagem Web (OWASP):** Aplicação protegida com queries parametrizadas via ORM, escape automático de templates, CSRF com proteção adicional para `Origin: null`, cookies `HttpOnly`, `SameSite=Lax`, cabeçalhos `X-Frame-Options: DENY`, `nosniff`, `same-origin` e sanitização contra *CSV/Formula Injection*.
* **RNF-06 — Disponibilidade Operacional de Envio SMTP:** O comando de envio em lote deve reutilizar uma única conexão SMTP por execução, aplicar intervalo de `0,4 s` entre mensagens e interromper o lote imediatamente diante de erros de autenticação ou limite do servidor (`421`, `450`, `550 5.4.5`).
* **RNF-07 — Precisão Visual de Percentuais:** Participações ou votações pequenas não nulas não devem ser exibidas como `0,00%`, ajustando dinamicamente as casas decimais exibidas (`percentual_legivel`).
* **RNF-08 — Compatibilidade de Banco e Ambiente:** Suporte a SQLite 3 (ambiente local) e MySQL `utf8mb4` (produção), configuráveis via variáveis de ambiente, com fuso horário `America/Sao_Paulo` e idioma `pt-br`.

---

## 4. Regras de Negócio (RN)

* **RN-01 — Máquina de Estados da Eleição:** Uma eleição encontra-se em `ENCERRADA` quando `ativa = False` ou `agora > data_fim`; em `AGENDADA` quando `ativa = True` e `agora < data_inicio`; e em `ABERTA` no intervalo `[data_inicio, data_fim]` com `ativa = True`.
* **RN-02 — Imutabilidade Pós-Abertura:** Após sair do estado `AGENDADA`, é proibido alterar ou excluir a eleição, criar/alterar/excluir chapas, importar novos eleitores, excluir eleitores ou alterar matrícula/vínculo de eleitores.
* **RN-03 — Correção de E-mail em Trânsito:** Enquanto o eleitor não tiver votado (`ja_votou = False`), a comissão pode corrigir seu e-mail mesmo com a eleição aberta, zerando o status de envio para possibilitar novo disparo. Após `ja_votou = True`, nenhum dado do eleitor pode ser editado e o comparecimento não pode ser revertido.
* **RN-04 — Unicidade por Pleito:** Dentro de uma mesma eleição, `numero` da chapa, `email` do eleitor e `matricula` do eleitor devem ser únicos.
* **RN-05 — Normalização de Matrícula:** A conferência da matrícula na cabina remove espaços nas extremidades e zeros à esquerda (`strip().lstrip("0")`), evitando bloqueio de estudantes cujas planilhas acadêmicas omitam ou incluam zeros iniciais.
* **RN-06 — Bloqueio de Resultado Parcial:** Enquanto a eleição não estiver `ENCERRADA`, o painel exibe apenas contadores agregados de comparecimento; a apuração por chapa permanece bloqueada tanto no painel quanto na auditoria pública.
* **RN-07 — Suspensão por Divergência de Integridade:** Caso `total_votos != total_eleitores_que_votaram` ou haja quebra na cadeia SHA-256, o sistema suspende a exibição da apuração por chapa e dos comprovantes, sinalizando a inconsistência para investigação.
* **RN-08 — Critério de Vitória:** A chapa vencedora é destacada apenas quando possui o maior total de votos válidos de forma isolada (em caso de empate ou zero votos válidos, nenhuma chapa é marcada como vencedora). Os percentuais por chapa são calculados sobre o total de votos válidos.
