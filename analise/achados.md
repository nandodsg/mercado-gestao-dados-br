# Achados: o que as vagas de gestão de dados pedem, coordenação × gerência

> Arquivo gerado por `analise/achados.py` a partir de `achados.modelo.md`. **Não edite o `.md` gerado**: os números saem
> dos marts do dbt e se refazem a cada publicação. Publicação usada nesta geração: 2026-12-28. Cobertura da
> classificação: 100% (3751 de 3751) linhas de anúncio.

**Antes de citar:** é a amostra de uma pessoa, não o mercado (ver "Vieses e limites" no README). Cada número traz o
tamanho da amostra ao lado. As porcentagens são de **vagas** (uma vaga conta uma vez por item, por mais linhas que o
citem), e a classificação tende a deixar de marcar item mais do que a marcar à toa: **trate as contagens como piso**.
Diferença entre níveis vem com o p do teste exato de Fisher. Com dezenas de itens comparados, a régua é esta: p abaixo
de 0,01 é diferença em que dá pra apoiar uma frase; entre 0,01 e 0,05 é direção, citada junto do achado do mesmo tema;
acima de 0,05 vai para o fim, em "O que os dados ainda não sustentam".

**Base.** 158 vagas publicadas, 147 com o anúncio classificado: **64 de coordenação e 73 de
gerência**, mais 10 de alta gestão ou fora da gestão de dados, que entram só nos totais. Ficam de fora
9 vagas cujo anúncio não chegou à classificação e 2 anúncios repetidos (a mesma empresa publicando o mesmo texto
no mesmo nível conta uma vez).

---

## 1. O núcleo é gente e negócio, nos dois níveis

> ⚠ **Não se sustenta nesta publicação**: a direção abaixo mudou com o dado novo; o texto espera revisão.

Três itens aparecem em quase toda vaga, e quase na mesma proporção em coordenação e gerência:

| item | coordenação | gerência |
|---|---|---|
| liderar o time | 91% (58 de 64) | 96% (70 de 73) |
| relacionamento com áreas de negócio (stakeholders) | 92% (59 de 64) | 88% (64 de 73) |
| desenvolver pessoas | 69% (44 de 64) | 79% (58 de 73) |

Nenhuma ferramenta aparece com essa frequência; a mais citada pelo nome, SQL, fica abaixo de todos os três
(seção 3). O que separa os níveis está no resto do anúncio.

## 2. Coordenação opera o time; gerência decide para onde ele vai

As duas maiores diferenças entre os níveis, e as duas únicas com força estatística folgada:

| item | coordenação | gerência | teste |
|---|---|---|---|
| estratégia e visão | 23% (15 de 64) | 64% (47 de 73) | p < 0,001 |
| operação do time (rotina, entregas, acompanhamento) | 70% (45 de 64) | 41% (30 de 73) | p = 0,001 |
| *na mesma direção, com menos força:* contratar e estruturar o time | 9% (6 de 64) | 27% (20 de 73) | p = 0,009 |

O anúncio de gerência descreve quem desenha a área; o de coordenação, quem faz ela rodar.

## 3. Python é pedido de coordenação

Ferramenta citada pelo nome em qualquer linha do anúncio (regra determinística, `dbt/seeds/ferramentas.csv`,
publicada na coluna `ferramentas` de `rotulos.csv`). A base é a das outras seções: 64 vagas de coordenação e 73 de
gerência com o anúncio classificado. Citar o nome é diferente de exigir a ferramenta (pode estar em diferencial ou numa
lista de exemplos), e quem não a nomeia pode pedi-la por outro termo: **trate como piso**.

| ferramenta | coordenação | gerência | teste |
|---|---|---|---|
| Python | 44% (28 de 64) | 30% (22 de 73) | p = 0,112 |
| SQL | 56% (36 de 64) | 48% (35 de 73) | p = 0,392 |
| AWS, Azure ou GCP (qualquer) | 27% (17 de 64) | 41% (30 de 73) | p = 0,104 |

Python é a única ferramenta em que os níveis se separam com folga. SQL e nuvem citada pelo nome não se separam do
acaso.

## 4. Metade pede mão na massa, nos dois níveis

**Mão na massa** (o gestor também executa, codifica, constrói) aparece em 41% (26 de 64) das vagas de coordenação e
em 48% (35 de 73) das de gerência (p = 0,491). Cerca de metade dos anúncios pede isso, e subir de nível não muda a conta.

## 5. IA já está na maioria das vagas, mais como tarefa do que como pré-requisito

> ⚠ **Não se sustenta nesta publicação**: a direção abaixo mudou com o dado novo; o texto espera revisão.

Algum item de IA (ciência de dados e ML, IA aplicada ao negócio, IA generativa, agentes, MLOps, governança de
IA) aparece em 68% (100 de 147) das vagas: 55% (35 de 64) em coordenação e 77% (56 de 73) em gerência.

- Em 73% (73 de 100) dessas vagas a IA está na seção de **responsabilidades**, no que a pessoa vai fazer. Na de
  **requisitos**, no que ela já precisa saber, em 60% (60 de 100). (Uma vaga pode ter as duas.)
- Gerência cita mais IA. Na mesma direção, com menos força: **IA aplicada ao negócio**, 31% (20 de 64) em coordenação ×
  55% (40 de 73) em gerência (p = 0,006).
- É o **diferencial mais citado**: aparece em 55% (38 de 69) das vagas que têm seção de diferenciais, somando os dois
  níveis. O segundo é experiência no setor da empresa: 58% (40 de 69).

## 6. Nenhum anúncio diz quanto paga

**0 de 158** anúncios declaram faixa salarial. O que se sabe de salário vem de fora do anúncio:
626 referências de 55 sites (guias salariais, Glassdoor, Indeed e outros), pesquisadas vaga a
vaga.

| | coordenação | gerência |
|---|---|---|
| vagas com referência pesquisada | 52 | 66 |
| mediana do ponto médio da faixa de referência | R$ 16,6 mil | R$ 30,3 mil |
| vagas cuja referência é a mesma faixa de um guia salarial (a faixa mais repetida) | 10% (5 de 52) | 18% (12 de 66) |

**Isto não é o que as vagas pagam.** É a referência de mercado para o cargo e a cidade. Parte das fontes bloqueia
leitura automática e veio de resumo de busca, e a mesma faixa de um guia salarial se repete em muitas vagas (última
linha da tabela): a mediana da gerência, em especial, fica presa a ela.

---

## O que os dados ainda não sustentam

Diferenças que parecem grandes, mas que a amostra não separa do acaso. Servem para levantar pergunta, não para
afirmar:

| item | coordenação | gerência | teste |
|---|---|---|---|
| inglês | 16% (10 de 64) | 45% (33 de 73) | p < 0,001 |
| IA generativa e LLMs | 9% (6 de 64) | 33% (24 de 73) | p < 0,001 |
| KPIs e métricas | 70% (45 de 64) | 53% (39 de 73) | p = 0,053 |
| liderar líderes | 2% (1 de 64) | 16% (12 de 73) | p = 0,003 |
| plataforma de dados e nuvem (a responsabilidade pela plataforma, mesmo sem nome de fornecedor) | 41% (26 de 64) | 60% (44 de 73) | p = 0,026 |

Também fora daqui, de propósito: **localização, setor da empresa e tendência no tempo.** A distribuição geográfica e a
de setores refletem a busca do autor, não o mercado, e a janela de coleta ainda é curta para falar de tendência.
