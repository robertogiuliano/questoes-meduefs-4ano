# Questões MEDUEFS 4º Ano

Plataforma web gratuita, leve e 100% local de questões comentadas e flashcards com repetição espaçada (FSRS-4.5) para os módulos do 4º ano de Medicina da Universidade Estadual de Feira de Santana (UEFS).

- **Acesso online:** [robertogiuliano.github.io](https://robertogiuliano.github.io)
- **Versão atual:** `v3.4.0` (`2026-12-14`)
- **Total do banco:** **837 questões comentadas** e **377 flashcards embutidos**

---

## Módulos incluídos

| Módulo | Disciplina | Provas anteriores | estilo ENAMED | Total de questões | Flashcards (FSRS) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Módulo 1** — Desordens Nutricionais e Metabólicas | `SAU 627` | 122 (2016–2026) | 171 | **293** | **110** |
| **Módulo 2** — Saúde da Mulher | `SAU 624` | 137 (2016–2023) | 140 | **277** | **128** |
| **Módulo 3** — Dispneia, Dor Torácica, Edemas e Tosse | `SAU 626` | 191 (2018–2025) | 76 (P01 DPOC · P02 Asma · P03 Pneumonias e VM · P04 TEP) | **267** | **139** |
| **Total** | — | **450** | **387** | **837** | **377** |

> O painel **o que mais cai** contabiliza exclusivamente as **450 questões de provas anteriores da UEFS**, sem incluir as questões autorais (*estilo ENAMED*).

---

## Principais funcionalidades

- **Modo estudo e simulado cronometrado:** resolva com gabarito comentado, justificativa alternativa por alternativa, tabelas clínicas e fluxogramas em SVG responsivos (adaptados aos modos claro e escuro), ou treine em modo simulado com cronômetro.
- **Flashcards com algoritmo FSRS-4.5:** 377 cards embutidos de alto rendimento (*pergunta direta*, *microvinheta* e *cloze*), acompanhados de 42 diagramas/fluxogramas em SVG, criação de cards personalizados e exportação direta para **Anki (`.tsv`)**.
- **Resolução ativa:** risque distratores, marque **V/F** nas assertivas (com destaque automático da alternativa compatível), grife enunciados com **marca-texto** (incluindo suporte a Apple Pencil) e escreva **anotações à margem**.
- **Marcador de dificuldade:** todas as questões exibem o nível (*fácil*, *médio* ou *difícil*) junto ao gabarito, com interruptor opcional (**dificuldade antes**) e filtro dedicado.
- **Valores de referência integrados:** tabela pesquisável em 8 categorias clínicas (**valores de ref.**) e interruptor **ref. da questão**, que exibe automaticamente apenas os exames e parâmetros citados no enunciado aberto.
- **Filtros e navegação rápida:** filtre por módulo, prova, *estilo ENAMED*, tema, **caderno de erros**, revisão ou dificuldade; embaralhe/desembaralhe a fila, pule para qualquer número (**ir #**), refaça questões após errar ou responda normalmente mesmo depois de espiar o comentário (`C`).
- **Guia inicial e acessibilidade:** tela **como usar** no primeiro acesso (sempre reabrível no topo e rodapé), modo escuro com contraste WCAG AA, suporte a `prefers-reduced-motion` e navegação por teclado.

---

## Atalhos de teclado

| Tecla | Ação |
| :---: | :--- |
| `A`–`E` ou `1`–`5` | Selecionar alternativa |
| `Shift` + `A`–`E` | Riscar / restaurar alternativa |
| `←` / `→` | Questão anterior / próxima |
| `U` | Ir para a próxima questão não respondida |
| `C` | Alternar visualização do gabarito/comentário |
| `R` | Abrir / fechar tabela de valores de referência |
| `D` | Alternar dificuldade antes da resposta |
| `H` | Ativar marca-texto / grifar seleção |
| `F` | Marcar questão para revisão |
| `/` | Focar na busca |
| `?` | Abrir lista completa de atalhos |

---

## Privacidade, dados locais e backup

- **Sem login e sem servidor:** respostas, histórico do FSRS, cards personalizados, grifos, marcações V/F, anotações e preferências ficam salvos localmente no navegador (`localStorage` + `IndexedDB`).
- **Backup em `.json`:** em **desempenho**, você pode exportar e importar seu progresso em `.json` a qualquer momento para continuar de onde parou em outro dispositivo (retrocompatível entre versões).
- **Analytics e cookies:** utiliza Google Tag Manager (`GTM-WRR583JS`) com **Google Consent Mode v2** (`analytics_storage: denied` por padrão até o aceite explícito no aviso de cookies).

---

## Versionamento e histórico de mudanças

Este projeto segue [Semantic Versioning 2.0.0](https://semver.org/) (`vMAJOR.MINOR.PATCH`) e o formato [Keep a Changelog](https://keepachangelog.com/).

- **`v3.4.0` (`2026-12-14`):** +16 questões do Problema 4 (Tromboembolismo Pulmonar — TEP, Módulo 3), +28 flashcards FSRS de TEP, +9 fluxogramas/diagramas SVG responsivos compatíveis com modo claro/escuro (5 em gabaritos de questões + 4 em flashcards) e suporte nativo à renderização inline de `flowchartSvg` no bloco de comentários.
- **`v3.3.0` (`2026-12-11`):** +20 questões do Problema 3 (Pneumonias e Ventilação Mecânica, Módulo 3) e lançamento do sistema integrado de **Flashcards FSRS-4.5** (349 cards iniciais, 38 SVGs didáticos, cards personalizados e exportação para Anki).
- **`v3.2.0` (`2026-12-07`):** +20 questões do Problema 2 (Asma, Módulo 3), resposta liberada após apertar `C` e botão fixo **Refazer questão** na barra inferior.
- **`v3.1.1` (`2026-12-06`):** correção da detecção do `GTM-WRR583JS` e revisão geral de UI, UX, performance (debounce) e acessibilidade WCAG AA.
- **`v3.1.0` (`2026-12-06`):** marcador de dificuldade com toggle, tabela e card contextual de valores de referência e guia **como usar**.
- **`v3.0.0` (`2026-12-06`):** Módulo 3 completo (SAU 626), nova identidade visual `rg¹`, calibração real de *o que mais cai* e padronização *estilo ENAMED*.
- **`v2.0.0` (`2026-12-03`):** arquitetura multimódulo unificada (SAU 627 + SAU 624), justificativas por alternativa e toggles interativos de V/F.
- **`v1.0.0` (`2026-11-29`):** lançamento inicial do banco de questões em arquivo HTML único.

---

## Autor

Desenvolvido por **Roberto Giuliano** ([@robertosgiuliano](https://instagram.com/robertosgiuliano)) — Medicina UEFS.

> Material de uso educacional voltado para estudo e revisão acadêmica. Não substitui diretrizes oficiais nem conduta clínica supervisionada.
