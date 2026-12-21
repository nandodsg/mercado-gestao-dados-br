# Achados: o que as vagas de gestão de dados pedem, coordenação × gerência

> Arquivo gerado por `analise/achados.py` a partir de `achados.modelo.md`. **Não edite o `.md` gerado**: os números saem
> dos marts do dbt e se refazem a cada publicação. Publicação usada nesta geração: 2026-12-21. Cobertura da
> classificação: 100% (3587 de 3587) linhas de anúncio.

**Antes de citar:** é a amostra de uma pessoa, não o mercado (ver "Vieses e limites" no README). Cada número traz o
tamanho da amostra ao lado. As porcentagens são de **vagas** (uma vaga conta uma vez por item, por mais linhas que o
citem), e a classificação tende a deixar de marcar item mais do que a marcar à toa: **trate as contagens como piso**.
Diferença entre níveis vem com o p do teste exato de Fisher. Com dezenas de itens comparados, a régua é esta: p abaixo
de 0,01 é diferença em que dá pra apoiar uma frase; entre 0,01 e 0,05 é direção, citada junto do achado do mesmo tema;
acima de 0,05 vai para o fim, em "O que os dados ainda não sustentam".

**Base.** 152 vagas publicadas, 141 com o anúncio classificado: **61 de coordenação e 70 de
gerência**, mais 10 de alta gestão ou fora da gestão de dados, que entram só nos totais. Ficam de fora
9 vagas cujo anúncio não chegou à classificação e 2 anúncios repetidos (a mesma empresa publicando o mesmo texto
no mesmo nível conta uma vez).

---

## 1. O núcleo é gente e negócio, nos dois níveis

> ⚠ **Não se sustenta nesta publicação**: a direção abaixo mudou com o dado novo; o texto espera revisão.

Três itens aparecem em quase toda vaga, e quase na mesma proporção em coordenação e gerência:

| item | coordenação | gerência |
|---|---|---|
| liderar o time | 90% (55 de 61) | 97% (68 de 70) |
| relacionamento com áreas de negócio (stakeholders) | 92% (56 de 61) | 89% (62 de 70) |
| desenvolver pessoas | 69% (42 de 61) | 80% (56 de 70) |

Nenhuma ferramenta aparece com essa frequência; a mais citada pelo nome, SQL, fica abaixo de todos os três
(seção 3). O que separa os níveis está no resto do anúncio.

## 2. Coordenação opera o time; gerência decide para onde ele vai

As duas maiores diferenças entre os níveis, e as duas únicas com força estatística folgada:

| item | coordenação | gerência | teste |
|---|---|---|---|
| estratégia e visão | 25% (15 de 61) | 64% (45 de 70) | p < 0,001 |
| operação do time (rotina, entregas, acompanhamento) | 70% (43 de 61) | 40% (28 de 70) | p < 0,001 |
| *na mesma direção, com menos força:* contratar e estruturar o time | 8% (5 de 61) | 27% (19 de 70) | p = 0,006 |

O anúncio de gerência descreve quem desenha a área; o de coordenação, quem faz ela rodar.

## 3. Python é pedido de coordenação

Ferramenta citada pelo nome em qualquer linha do anúncio (regra determinística, `dbt/seeds/ferramentas.csv`,
publicada na coluna `ferramentas` de `rotulos.csv`). A base é a das outras seções: 61 vagas de coordenação e 70 de
gerência com o anúncio classificado. Citar o nome é diferente de exigir a ferramenta (pode estar em diferencial ou numa
lista de exemplos), e quem não a nomeia pode pedi-la por outro termo: **trate como piso**.

| ferramenta | coordenação | gerência | teste |
|---|---|---|---|
| Python | 46% (28 de 61) | 30% (21 de 70) | p = 0,072 |
| SQL | 59% (36 de 61) | 49% (34 de 70) | p = 0,292 |
| AWS, Azure ou GCP (qualquer) | 26% (16 de 61) | 41% (29 de 70) | p = 0,096 |

Python é a única ferramenta em que os níveis se separam com folga. SQL e nuvem citada pelo nome não se separam do
acaso.

## 4. Metade pede mão na massa, nos dois níveis

**Mão na massa** (o gestor também executa, codifica, constrói) aparece em 41% (25 de 61) das vagas de coordenação e
em 49% (34 de 70) das de gerência (p = 0,482). Cerca de metade dos anúncios pede isso, e subir de nível não muda a conta.

## 5. IA já está na maioria das vagas, mais como tarefa do que como pré-requisito

> ⚠ **Não se sustenta nesta publicação**: a direção abaixo mudou com o dado novo; o texto espera revisão.

Algum item de IA (ciência de dados e ML, IA aplicada ao negócio, IA generativa, agentes, MLOps, governança de
IA) aparece em 68% (96 de 141) das vagas: 54% (33 de 61) em coordenação e 77% (54 de 70) em gerência.

- Em 74% (71 de 96) dessas vagas a IA está na seção de **responsabilidades**, no que a pessoa vai fazer. Na de
  **requisitos**, no que ela já precisa saber, em 59% (57 de 96). (Uma vaga pode ter as duas.)
- Gerência cita mais IA. Na mesma direção, com menos força: **IA aplicada ao negócio**, 31% (19 de 61) em coordenação ×
  57% (40 de 70) em gerência (p = 0,005).
- É o **diferencial mais citado**: aparece em 58% (38 de 66) das vagas que têm seção de diferenciais, somando os dois
  níveis. O segundo é experiência no setor da empresa: 59% (39 de 66).

## 6. Nenhum anúncio diz quanto paga

**0 de 152** anúncios declaram faixa salarial. O que se sabe de salário vem de fora do anúncio:
599 referências de 54 sites (guias salariais, Glassdoor, Indeed e outros), pesquisadas vaga a
vaga.

| | coordenação | gerência |
|---|---|---|
| vagas com referência pesquisada | 49 | 64 |
| mediana do ponto médio da faixa de referência | R$ 16,6 mil | R$ 30,3 mil |
| vagas cuja referência é a mesma faixa de um guia salarial (a faixa mais repetida) | 8% (4 de 49) | 19% (12 de 64) |

**Isto não é o que as vagas pagam.** É a referência de mercado para o cargo e a cidade. Parte das fontes bloqueia
leitura automática e veio de resumo de busca, e a mesma faixa de um guia salarial se repete em muitas vagas (última
linha da tabela): a mediana da gerência, em especial, fica presa a ela.

---

## O que os dados ainda não sustentam

Diferenças que parecem grandes, mas que a amostra não separa do acaso. Servem para levantar pergunta, não para
afirmar:

| item | coordenação | gerência | teste |
|---|---|---|---|
| inglês | 16% (10 de 61) | 47% (33 de 70) | p < 0,001 |
| IA generativa e LLMs | 10% (6 de 61) | 33% (23 de 70) | p = 0,002 |
| KPIs e métricas | 70% (43 de 61) | 54% (38 de 70) | p = 0,072 |
| liderar líderes | 2% (1 de 61) | 16% (11 de 70) | p = 0,005 |
| plataforma de dados e nuvem (a responsabilidade pela plataforma, mesmo sem nome de fornecedor) | 41% (25 de 61) | 60% (42 de 70) | p = 0,036 |

Também fora daqui, de propósito: **localização, setor da empresa e tendência no tempo.** A distribuição geográfica e a
de setores refletem a busca do autor, não o mercado, e a janela de coleta ainda é curta para falar de tendência.
