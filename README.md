# Mercado do mês

App pessoal (PWA) para as compras mensais de mercado do casal: lista por categoria, preço médio por produto, custo do mês, orçamento e histórico.

- Site estático no GitHub Pages, sem build.
- Dados no Supabase (mesmo projeto e usuário do app Fluxo; tabela `mercado_registros`, migração em `agenda-demandas/supabase/migrations/20261217120000_mercado.sql`).
- `config.js` tem só a URL e a chave anon (pública); a proteção vem das regras RLS.
