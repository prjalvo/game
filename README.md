# Rede Verde • Gamificação v3.1 Unificada

Esta versão consolida a **base estrutural da v2** com os **recursos analíticos e visuais da v3**, sem quebrar o banco já existente.

## O que foi unificado

A v3.1 mantém como núcleo:
- `campaigns`
- `score_rules`
- `prizes`
- `supervisors`
- `cells`
- `supervisor_cell_map`
- `score_entries`
- `import_batches`
- `supervisor_sessions`

E adiciona de forma complementar:
- colunas de agenda e filtros em `cells`
- visões para ranking por supervisão
- visões para histórico semanal por célula
- visões para modo telão e corrida por prêmios
- função SQL para detalhar métricas do JSON em linhas analíticas

## Arquivos principais

- `supabase/schema_v31.sql` → instalação nova, já completa
- `supabase/migration_v2_to_v31.sql` → migração incremental para quem já está na v2
- `supabase/seed_v31.sql` → carga inicial das regras e prêmios, sem destruir a base
- `README.md` → este guia

## Estratégia recomendada

### Se você está começando do zero
1. Rode `schema_v31.sql`
2. Rode `seed.sql` da v2 para a carga das células/supervisores
3. Rode `seed_v31.sql`

### Se você já tem a v2 rodando
1. Faça backup do banco
2. Rode `migration_v2_to_v31.sql`
3. Rode `seed_v31.sql`
4. Publique o frontend da v2 ou evolua para o painel premium usando as novas views

## O que muda na prática

### 1. Tabelas continuam compatíveis
Nenhuma tabela principal da v2 foi removida.

### 2. As novidades da v3 passam a ser derivadas
Os recursos de ranking, telão e histórico semanal passam a vir de **views** em cima do modelo da v2.

### 3. Supervisor continua sendo o centro do controle
Somente o supervisor mapeado em `supervisor_cell_map` continua podendo lançar pontos.

## Views novas

- `v_supervision_ranking`
- `v_weekly_cell_history`
- `v_cell_metric_breakdown`
- `v_telao_top_cells`
- `v_prize_progress`

## Próximo passo de frontend

Se você quiser evoluir o app atual sem trocar o banco, o caminho certo é:
- manter `data-api.js` compatível com a v2
- criar novas telas consumindo essas views
- usar filtros por `church`, `district`, `category`, `meeting_day`
- montar o modo telão lendo `v_telao_top_cells`

## Observação

Esta entrega foi pensada para **não invalidar a carga já importada** a partir da sua planilha e para preservar o modelo operacional de supervisor por célula.
