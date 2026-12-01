# Projeto Esteio Rural — Regras Estritas para o Agente

## Economia de Tokens (Obrigatório)
- NÃO faça varredura geral no repositório e NÃO leia arquivos fora dos citados explicitamente na tarefa.
- Faça edições cirúrgicas (diff mínimo). Não reescreva arquivos inteiros nem reformate código fora do escopo.
- Responda SEMPRE em no máximo 3 linhas curtas (apenas arquivos alterados e status).
- Não rode testes pesados nem servidores extras sem ser solicitado.

## Mapa dos Arquivos (Leia apenas o necessário)
- `app.py`: config da página, tema, login, carga Supabase, filtro de ocultos, roteamento das 7 abas via `ctx`.
- `parsers.py`: esquemas (`ESQUEMA_ABAS`), formatação BR, normalização SKU/datas, leitura Siagri, exportação Excel/ZIP.
- `database.py`: conexão Supabase PostgreSQL (`ConexaoSupabasePG`), DDL, transações atômicas, backups `_bkp_*`, usuários, `carregar_estado_completo`.
- `analytics.py`: motor de giro sazonal, FEFO, Curva ABC + simuladores, `merge_asof` temporal, auditorias fiscais/descontos.
- `ui/styles.py`: CSS Dark Neon Bento e helpers de seleção (`_renderizar_dataframe_selecionavel`, `_extrair_selecao_altair`).
- `ui/auth.py`: login fail-closed (`verificar_autenticacao`).
- `ui/tab_dashboard.py`: Aba 1 (Dashboard Executivo).
- `ui/tab_compras.py`: Aba 2 (Compras, Ponto de Pedido, Pico, Cotação, Já Comprei).
- `ui/tab_fefo.py`: Aba 3 (Radar FEFO e simulador WhatsApp).
- `ui/tab_curva_abc.py`: Aba 4 (Curva ABC, Elefantes Brancos, Vitrine).
- `ui/tab_auditoria.py`: Aba 5 (Auditoria ERP, Lotes, Fiscal Permanente, Descontos).
- `ui/tab_importacao.py`: Aba 6 (Importação em lote, Backups, Grupos, MP, Usuários).
- `ui/tab_ocultos.py`: Aba 7 (Produtos Ocultos).

## Regras de Negócio Invioláveis
- Nunca alterar nomes das chaves de `st.session_state` nem colunas de `ESQUEMA_ABAS` / `TABELAS_SQL_VALIDAS`.
- Em `estoque_atual`, linhas consecutivas do mesmo produto representam lotes distintos: nunca somar `saldo_geral` entre linhas do mesmo SKU.
- Para itens zerados no estoque, considerar a coluna `saldo_geral` e ignorar quantidade de lote.
- Credenciais (`database_url`, `app_password`) vêm exclusivamente de `st.secrets`.
