# Achados: o que as vagas de gestão de dados pedem, coordenação × gerência

> Arquivo gerado por `analise/achados.py` a partir de `achados.modelo.md`. **Não edite o `.md` gerado**: os números saem
> dos marts do dbt e se refazem a cada publicação. Publicação usada nesta geração: 2026-12-14. Cobertura da
> classificação: 100% (3443 de 3443) linhas de anúncio.

**Antes de citar:** é a amostra de uma pessoa, não o mercado (ver "Vieses e limites" no README). Cada número traz o
tamanho da amostra ao lado. As porcentagens são de **vagas** (uma vaga conta uma vez por item, por mais linhas que o
citem), e a classificação tende a deixar de marcar item mais do que a marcar à toa: **trate as contagens como piso**.
Diferença entre níveis vem com o p do teste exato de Fisher. Com dezenas de itens comparados, a régua é esta: p abaixo
de 0,01 é diferença em que dá pra apoiar uma frase; entre 0,01 e 0,05 é direção, citada junto do achado do mesmo tema;
acima de 0,05 vai para o fim, em "O que os dados ainda não sustentam".

**Base.** 147 vagas publicadas, 137 com o anúncio classificado: **60 de coordenação e 67 de
gerência**, mais 10 de alta gestão ou fora da gestão de dados, que entram só nos totais. Ficam de fora
9 vagas cujo anúncio não chegou à classificação e 1 anúncio repetido (a mesma empresa publicando o mesmo texto
no mesmo nível conta uma vez).

---

## 1. O núcleo é gente e negócio, nos dois níveis

> ⚠ **Não se sustenta nesta publicação**: a direção abaixo mudou com o dado novo; o texto espera revisão.

Três itens aparecem em quase toda vaga, e quase na mesma proporção em coordenação e gerência:

| item | coordenação | gerência |
|---|---|---|
| liderar o time | 90% (54 de 60) | 97% (65 de 67) |
| relacionamento com áreas de negócio (stakeholders) | 92% (55 de 60) | 88% (59 de 67) |
| desenvolver pessoas | 70% (42 de 60) | 79% (53 de 67) |

Nenhuma ferramenta aparece com essa frequência; a mais citada pelo nome, SQL, fica abaixo de todos os três
(seção 3). O que separa os níveis está no resto do anúncio.

## 2. Coordenação opera o time; gerência decide para onde ele vai

As duas maiores diferenças entre os níveis, e as duas únicas com força estatística folgada:

| item | coordenação | gerência | teste |
|---|---|---|---|
| estratégia e visão | 25% (15 de 60) | 66% (44 de 67) | p < 0,001 |
| operação do time (rotina, entregas, acompanhamento) | 72% (43 de 60) | 39% (26 de 67) | p < 0,001 |
| *na mesma direção, com menos força:* contratar e estruturar o time | 8% (5 de 60) | 28% (19 de 67) | p = 0,006 |

O anúncio de gerência descreve quem desenha a área; o de coordenação, quem faz ela rodar.

## 3. Python é pedido de coordenação

Ferramenta citada pelo nome em qualquer linha do anúncio (regra determinística, `dbt/seeds/ferramentas.csv`,
publicada na coluna `ferramentas` de `rotulos.csv`). A base é a das outras seções: 60 vagas de coordenação e 67 de
gerência com o anúncio classificado. Citar o nome é diferente de exigir a ferramenta (pode estar em diferencial ou numa
lista de exemplos), e quem não a nomeia pode pedi-la por outro termo: **trate como piso**.

| ferramenta | coordenação | gerência | teste |
|---|---|---|---|
| Python | 45% (27 de 60) | 28% (19 de 67) | p = 0,065 |
| SQL | 58% (35 de 60) | 48% (32 de 67) | p = 0,286 |
| AWS, Azure ou GCP (qualquer) | 27% (16 de 60) | 43% (29 de 67) | p = 0,064 |

Python é a única ferramenta em que os níveis se separam com folga. SQL e nuvem citada pelo nome não se separam do
acaso.

## 4. Metade pede mão na massa, nos dois níveis

**Mão na massa** (o gestor também executa, codifica, constrói) aparece em 42% (25 de 60) das vagas de coordenação e
em 49% (33 de 67) das de gerência (p = 0,476). Cerca de metade dos anúncios pede isso, e subir de nível não muda a conta.

## 5. IA já está na maioria das vagas, mais como tarefa do que como pré-requisito

> ⚠ **Não se sustenta nesta publicação**: a direção abaixo mudou com o dado novo; o texto espera revisão.

Algum item de IA (ciência de dados e ML, IA aplicada ao negócio, IA generativa, agentes, MLOps, governança de
IA) aparece em 67% (92 de 137) das vagas: 53% (32 de 60) em coordenação e 76% (51 de 67) em gerência.

- Em 74% (68 de 92) dessas vagas a IA está na seção de **responsabilidades**, no que a pessoa vai fazer. Na de
  **requisitos**, no que ela já precisa saber, em 60% (55 de 92). (Uma vaga pode ter as duas.)
- Gerência cita mais IA. Na mesma direção, com menos força: **IA aplicada ao negócio**, 32% (19 de 60) em coordenação ×
  57% (38 de 67) em gerência (p = 0,007).
- É o **diferencial mais citado**: aparece em 58% (38 de 65) das vagas que têm seção de diferenciais, somando os dois
  níveis. O segundo é experiência no setor da empresa: 58% (38 de 65).

## 6. Nenhum anúncio diz quanto paga

**0 de 147** anúncios declaram faixa salarial. O que se sabe de salário vem de fora do anúncio:
576 referências de 54 sites (guias salariais, Glassdoor, Indeed e outros), pesquisadas vaga a
vaga.

| | coordenação | gerência |
|---|---|---|
| vagas com referência pesquisada | 48 | 63 |
| mediana do ponto médio da faixa de referência | R$ 16,6 mil | R$ 30,3 mil |
| vagas cuja referência é a mesma faixa de um guia salarial (a faixa mais repetida) | 8% (4 de 48) | 19% (12 de 63) |

**Isto não é o que as vagas pagam.** É a referência de mercado para o cargo e a cidade. Parte das fontes bloqueia
leitura automática e veio de resumo de busca, e a mesma faixa de um guia salarial se repete em muitas vagas (última
linha da tabela): a mediana da gerência, em especial, fica presa a ela.

---

## O que os dados ainda não sustentam

Diferenças que parecem grandes, mas que a amostra não separa do acaso. Servem para levantar pergunta, não para
afirmar:

| item | coordenação | gerência | teste |
|---|---|---|---|
| inglês | 17% (10 de 60) | 45% (30 de 67) | p = 0,001 |
| IA generativa e LLMs | 10% (6 de 60) | 34% (23 de 67) | p = 0,001 |
| KPIs e métricas | 70% (42 de 60) | 54% (36 de 67) | p = 0,070 |
| liderar líderes | 2% (1 de 60) | 16% (11 de 67) | p = 0,005 |
| plataforma de dados e nuvem (a responsabilidade pela plataforma, mesmo sem nome de fornecedor) | 42% (25 de 60) | 63% (42 de 67) | p = 0,021 |

Também fora daqui, de propósito: **localização, setor da empresa e tendência no tempo.** A distribuição geográfica e a
de setores refletem a busca do autor, não o mercado, e a janela de coleta ainda é curta para falar de tendência.
