# CEASA.IA

Protótipo navegável do CEASA.IA para a LM Frutas: gestão dos pontos de venda de manga nas CEASAs, com pedidos para Petrolina (consulta de CNPJ e envio pelo WhatsApp), cargas com conferência por foto, recebimentos, estoque, vendas, financeiro, relatórios, pontos de venda e perfis de acesso (operador, administração central e produtor).

- Todos os dados de negócio são fictícios e demonstrativos.
- A consulta de CNPJ usa os dados abertos da Receita Federal (BrasilAPI, Minha Receita ou CNPJá, nessa ordem).
- A contagem por foto e o envio pelo WhatsApp são simulados.

## Estrutura

- `index.html`: página pública de apresentação (indexável, com Open Graph e dados estruturados).
- `demo/`: a demonstração navegável (marcada como `noindex`).
- `og.png`, `logo192.png`, `favicon.png`, `sitemap.xml`.

Site publicado pelo GitHub Pages (branches `main` e `gh-pages`).
