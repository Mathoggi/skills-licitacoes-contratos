# Skills de licitações e contratos (Lei 14.133/2021)

Três *skills* para o Claude que ajudam a analisar processos de contratação pública e contratos regidos pela Lei 14.133/2021. Cada skill traz um roteiro de verificação, com os artigos da lei e a jurisprudência do TCU e as páginas do manual em que se baseia.

## Fonte

Tribunal de Contas da União (TCU). *Licitações & Contratos: Orientações e Jurisprudência do TCU*. 5ª edição, versão 4.

As páginas citadas nas skills são as páginas impressas do manual. O manual não está incluído neste repositório; ele é publicado pelo TCU em seu site.

## Fontes oficiais para consulta

As skills orientam o Claude a consultar e citar estas fontes em cada análise:

- **Lei 14.133/2021, texto compilado no Planalto:** https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14133.htm. Referência para conferir a redação vigente dos artigos citados, que são destacados na resposta com o link.
- **Portal Licitações e Contratos do TCU:** https://licitacoesecontratos.tcu.gov.br/. Suporte para novas consultas, como a versão atualizada do manual e a jurisprudência recente.

Ao final de cada análise, a skill lista as fontes consultadas: artigos da Lei, páginas do manual e itens do portal do TCU.

## As três fases

| Skill | Fase | O que cobre |
|---|---|---|
| `planejamento-contratacao` | Fase preparatória | PCA, DFD, ETP, riscos, termo de referência, projeto, pesquisa de preços, orçamento, edital e parecer jurídico |
| `selecao-e-contratacao-direta` | Seleção do fornecedor | Propostas, lances, julgamento, habilitação, recursos, homologação, dispensa, inexigibilidade, SRP e credenciamento |
| `gestao-fiscalizacao-contratos` | Execução do contrato | Formalização, fiscalização, pagamento, sanções, aditivos, reequilíbrio, reajuste, prorrogação e extinção |

## Como instalar

Cada pasta é uma skill, com seu arquivo `SKILL.md`.

- **Claude Code:** copie as pastas para `~/.claude/skills/` (para usar em todos os projetos) ou para `.claude/skills/` dentro de um projeto.
- **Claude.ai ou app do Claude:** compacte cada pasta em um arquivo `.zip` e envie na área de Skills das configurações.

Depois de instaladas, o Claude carrega a skill certa quando o pedido tratar da fase correspondente.

## Cuidados

- **Normas federais e estaduais.** O manual foi escrito para a esfera federal e aplica decretos e instruções normativas federais. Onde a skill marca **[ponto estadual]**, a regra citada é federal e é preciso conferir a norma equivalente do estado ou município. As skills foram escritas tendo o Espírito Santo como contexto (TCE-ES, PGE, SEGER), mas o roteiro serve a qualquer ente, trocando essas referências pelas do seu.
- **Organismos internacionais.** O manual não trata de contratações financiadas por organismos internacionais (Banco Mundial, BID e similares, art. 1º §3º da Lei 14.133). Nesses casos valem as regras do financiador e o acordo de empréstimo.
- **Não é parecer jurídico.** As skills são um apoio à análise e não substituem a consulta à lei, ao manual, à jurisprudência atualizada nem a orientação da assessoria jurídica do órgão.
