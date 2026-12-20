# Mamute Manager — instruções para as IAs

Objetivo: construir e testar um playbook de venda consultiva em atendimento bancário remoto. Escopo: seguro de vida, seguro residencial, crédito pessoal, previdência e capitalização. Seguro auto e investimentos ficam fora deste primeiro ciclo. Material didático independente, sem vínculo ou endosso institucional.

## Segurança e fluxo de trabalho
Somente fontes públicas e exemplos inteiramente fictícios. Não incluir dados de clientes, credenciais, metas ou taxas internas, prints, documentos de trabalho ou arquivos de livros. Não acessar sistemas bancários, contatar pessoas, disparar mensagens, usar número pessoal ou fazer contratação. Roteiros são para treino; só usar em canais institucionais e conforme regras do empregador. Cada IA trabalha no seu arquivo, abre PR ou devolve Markdown se não tiver escrita; nada de permissões globais, merges automáticos, reescrever entregas alheias ou inventar evidência.

- **Galateia:** integra as entregas, lê fontes de estudo às quais tem acesso, consolida o playbook, desenha o piloto e revisa os roteiros.
- **Claude:** rotina, fluxo de prospecção e indicadores; rascunho em `pesquisa/claude-rotina.md`.
- **Muse:** escrita curta para canal institucional e simulações de objeção, com cenários fictícios; `pesquisa/muse-roteiros.md`.
- **Grok:** comparar bancos e pesquisas de atendimento remoto em pelo menos três mercados; `pesquisa/grok-benchmark.md`. Separar evidência de hipótese; não transferir estatísticas para o Brasil automaticamente.
- Cada entrega deve trazer links diretos, data, achado, ressalva e um teste executável. Se não tem acesso de escrita, devolva a síntese na conversa sem pedir credenciais.

## Piloto de 10 dias (hipótese inicial)
Consultivo no tom, firme no próximo passo. Comece por vida e residencial; demais pilares entram quando houver necessidade identificada. Respeite pausas, escala e prioridades de atendimento. Comece com 30 minutos de triagem e um bloco de 60–90 minutos de contato. Reserve blocos distintos para retornos, conversas agendadas e acompanhamento; feche com 15 minutos de revisão. Silencie notificações não relacionadas durante os blocos. Ajuste esses horários com os resultados.
Compare, entre clientes elegíveis e respeitando preferências e regras, (A) mensagem curta pedindo permissão para conversar e (B) ligação já esperada/agendada. Não compare públicos diferentes nem trate falta de resposta como consentimento. Na mensagem não inclua dados financeiros; use ligação para explicar opções e confirmação escrita no canal autorizado. Se a pessoa recusar, encerre.
Métricas no ambiente autorizado: contatos elegíveis, conversas qualificadas, propostas adequadas, aceites, cancelamentos e recusas/reclamações por canal e produto. No GitHub, só exemplos sintéticos, sem dados reais, inclusive agregados internos.

## Cinco perguntas de partida
- Vida: “Que proteção você já tem e quem depende dessa renda?” Mostre cobertura, exclusões e custo.
- Residencial: “O que você quer proteger: imóvel, conteúdo ou assistência?” Separe assistência de indenização; explique franquia, limites e lacunas.
- Crédito: “Pra quê, quanto e até quando a parcela cabe mesmo se o mês apertar?” Compare CET, prazo e total a pagar; sem pressão, promessa ou condicionamento.
- Previdência: “Qual é o prazo, objetivo e necessidade de liquidez?” Explique taxas, riscos, tributação, resgate e PGBL/VGBL conforme regras vigentes e perfil.
- Capitalização: “O objetivo é participar de sorteios ou fazer o dinheiro render?” Explique resgate, carência e sorteios; não apresente como investimento. Saiba dizer não.

## Fontes de partida
- [CMN 4.949 — relacionamento com clientes](https://bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=4949&tipo=Resolu%C3%A7%C3%83o+CMN)
- [CMN 4.881 — CET](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?numero=4881&tipo=Resolu%C3%A7%C3%83O+CMN)
- [SUSEP — capitalização não é investimento](https://www.gov.br/susep/pt-br/assuntos/meu-futuro-seguro/acoes-educacionais/programa-susep-de-educacao-financeira/videos-1/pilulas-e-da-sua-conta-titulos-de-capitalizacao/pilula-3-titulos-de-capitalizacao-sao-investimento)
- [SUSEP — PGBL e VGBL](https://www.gov.br/susep/pt-br/assuntos/meu-futuro-seguro/seguros-previdencia-e-capitalizacao/seguros/seguro-vgbl-vrgp-vagp-vrsa-vri-dotal/duvidas-especificas)
- [Franke e Park — meta-análise de venda adaptativa](https://journals.sagepub.com/doi/10.1509/jmkr.43.4.693)
- [McKinsey — pesquisa sobre canais no varejo bancário](https://www.mckinsey.com/industries/financial-services/our-insights/the-balancing-act-omnichannel-excellence-in-retail-banking)
