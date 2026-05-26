# Landing Page — Paróquia Nossa Senhora Aparecida

---

## Controle de Versões

| Versão | Data | Autor | Nota da Revisão |
|---|---|---|---|
| 1.0 | 25/05/2026 | Gustavo Vidal | Versão inicial |

---

## Objetivos deste Projeto

Este documento formaliza a abertura do projeto de desenvolvimento do site oficial da Paróquia Nossa Senhora Aparecida, de Jandira/SP. Seu objetivo é registrar o escopo, a equipe, os marcos, os riscos e os entregáveis acordados, servindo como referência durante todo o ciclo de desenvolvimento.

---

## Justificativa do Projeto

A Paróquia Nossa Senhora Aparecida não possui atualmente um canal digital oficial que centralize informações sobre suas comunidades, pastorais, celebrações, eventos e avisos. A ausência desse canal dificulta a comunicação com os fiéis e reduz o alcance das atividades paroquiais.

O projeto é considerado bem-sucedido quando:

- O site estiver publicado e acessível ao público
- O painel administrativo (PASCOM) estiver funcional com controle de permissões
- A API REST estiver integrada com operações de CRUD para todas as entidades
- As informações da paróquia — comunidades, pastorais, celebrações, eventos, avisos e história — estiverem disponíveis e gerenciáveis

---

## Descrição do Projeto e Principais Requisitos

Desenvolvimento de uma landing page institucional para a Paróquia Nossa Senhora Aparecida, composta por:

- **Front-end estático** — páginas públicas com informações da paróquia (HTML, CSS, JS)
- **Painel administrativo (PASCOM)** — interface de gerenciamento de conteúdo com controle de permissões por perfil (DEV, ADMIN, SITE, OUTRO)
- **API REST** — back-end com CRUDs completos para todas as entidades do sistema
- **Banco de dados MySQL** — modelado a partir das entidades: Membro, Clérigo, Ministro, Leigo, Usuário, Permissão, Comunidade, Pastoral, Evento, Celebração, Missa, Celebração da Palavra, Aviso, História e Versionamento

---

## Equipe do Projeto

| Nome | Responsabilidade | Nível de Autoridade |
|---|---|---|
| Gustavo Vidal | Gerente e desenvolvedor único | Total |
| Pe. Luis Fernando Pazian | Patrocinador | Alta — aprovação de conteúdo e direcionamentos pastorais |
| Augusto Bispo | Patrocinador | Alta — aprovação de funcionalidades e conteúdo |

**Gerente do Projeto:** Gustavo Vidal

**Patrocinadores:** Pe. Luis Fernando Pazian; e Augusto Bispo

---

## Premissas e Restrições

**Premissas:**
- O desenvolvedor possui ou adquirirá os conhecimentos técnicos necessários ao longo do projeto
- Os patrocinadores fornecerão as informações de conteúdo (textos, fotos, dados das comunidades, etc.) quando solicitado
- O projeto será desenvolvido de forma voluntária, sem remuneração

**Restrições:**
- Projeto desenvolvido por uma única pessoa
- Sem prazo fixo estipulado — previsão de conclusão até dezembro de 2026
- Orçamento limitado — apenas custos essenciais de infraestrutura

---

## Entregáveis

| Etapa | Entregável |
|---|---|
| 1 | Modelagem conceitual e lógica do banco de dados |
| 2 | Script SQL físico (MySQL) |
| 3 | Front-end estático — páginas públicas |
| 4 | Painel administrativo (PASCOM) — interface |
| 5 | API REST com CRUDs completos |
| 6 | Integração front-end + API |
| 7 | Site publicado com domínio próprio |

---

## Marcos

| Marco | Previsão |
|---|---|
| Modelagem do banco de dados concluída | Junho/2026 |
| Front-end estático publicado | Julho/2026 |
| API REST funcional | Setembro/2026 |
| Painel administrativo integrado | Outubro/2026 |
| Testes e ajustes finais | Novembro/2026 |
| Publicação oficial do site | Dezembro/2026 |

---

## Riscos

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Doença do desenvolvedor | Média | Alto | Documentação contínua do projeto para retomada |
| Falta de energia ou internet | Média | Médio | Uso de ambiente de desenvolvimento local; retomada assim que possível |
| Falta de conhecimento técnico | Alta | Alto | Estudo contínuo; uso de documentações e ferramentas de apoio |
| Indisponibilidade dos patrocinadores | Média | Médio | Alinhar expectativas desde o início; definir prazos para respostas |
| Perda de dados do projeto | Baixa | Alto | Versionamento com Git e backup regular |
| Morte do desenvolvedor | Baixa | Total | — |

---

## Fluxo de Caixa do Projeto

| Item | Tipo | Valor Estimado | Frequência |
|---|---|---|---|
| Domínio (.com.br) | Saída | R$ 40–80 | Anual |
| API REST (hospedagem/serviço) | Saída | A definir | Mensal |
| Hospedagem | Saída | A definir | Mensal |

> **Observação:** O projeto não possui receita prevista. Todo o desenvolvimento é voluntário e os custos são de infraestrutura mínima. O Valor Presente Líquido (VPL) não se aplica a este projeto por tratar-se de iniciativa sem fins lucrativos.
