# Dashboard de Jornada Cirúrgica e NPS

Painel web para acompanhar pacientes na jornada cirúrgica oftalmológica, medir a satisfação (NPS) das clínicas parceiras, controlar pendências de faturamento e estimar o potencial de ganho com pacientes que ainda não operaram.

🔗 **Acesse o painel**: [cdv-cxdashboard.netlify.app](https://cdv-cxdashboard.netlify.app/) (link principal) — ou o [backup no GitHub Pages](https://deglilucas.github.io/cdv-dashboard-jornada-cirurgica/)

## Como funciona

Cada pessoa sobe sua própria planilha (exportada do Farol/Metabase) direto no navegador — nenhum dado é enviado a um servidor ou compartilhado automaticamente entre usuários. É só abrir o link, subir o arquivo e navegar entre as páginas.

Formatos aceitos: `.xlsx`, `.xls` ou `.csv`.

## Privacidade

Todo o processamento acontece no navegador de quem abre a página — a planilha nunca é enviada a um servidor.

O repositório é público (necessário para a hospedagem gratuita), e por isso **não contém nenhum dado de paciente**: planilhas, mesmo de teste, nunca são versionadas. A única coisa guardada localmente é a configuração de valor de cirurgia por clínica, que é preço, não dado de paciente.

A exportação de NPS inclui o telefone (para a clínica poder contatar o paciente), mas deliberadamente **não** inclui e-mail nem endereço — essa base é enviada a clínicas parceiras.

## As 5 páginas

### 1. Consultas
Página principal — é aqui que você sobe a planilha de consultas. Mostra:
- KPIs gerais (quantos pacientes em cada fase da jornada: exames, aguardando clínica, cirurgia agendada, realizada, etc.)
- **Insights** com recomendações de ação priorizadas por especialidade (ex.: "cirurgia agendada com data vencida — reagendar com o paciente"). ⚠️ Não é uma IA de verdade — são regras fixas combinadas com a equipe, sem chamada a nenhum modelo.
- Funil da jornada, gráficos de distribuição por status e por tipo de cirurgia, performance por clínica parceira
- Lista detalhada de cada paciente (telefone, data de nascimento quando disponível, e o status de cada procedimento com a data e se está atrasado — o 1º e o 2º aparecem em colunas separadas, para que a cirurgia já feita não "suma" quando o paciente avança para a seguinte), **ordenada do caso mais quente para conversão ao mais frio** — a mesma ordem sai na planilha e no PDF

### 2. NPS
Tem upload próprio (planilha separada de avaliações). Mostra dois termômetros de NPS lado a lado (a rede toda e a clínica filtrada), o detalhamento por categoria avaliada (atendimento, acompanhamento, clínica, médico) e um ranking de NPS de médicos e clínicas — com uma clínica filtrada, as outras unidades ficam ocultas por padrão. Em seguida vêm os destaques positivos (o que a clínica está acertando) e a lista de destaques que precisam de atenção — comentários ou avaliações negativas, com telefone do paciente para contato. A tabela de avaliações sai ordenada por ponto de atenção: detratores primeiro, depois comentários negativos mesmo com nota boa.

### 3. Faturamento
Usa a mesma planilha de Consultas (não precisa subir de novo). Lista as cirurgias já realizadas para a conferência financeira mensal: primeiro as que ainda não foram trancadas (não localizadas no relatório financeiro da clínica), da mais antiga para a mais recente, e no fim as já trancadas. Mostra também a estimativa do repasse a receber dessas pendências (ver regra 6).

### 4. Potencial de Ganho
Também usa a planilha de Consultas. Estima quanto ainda dá para faturar com os pacientes que não operaram e não estão "sem indicação cirúrgica". Você configura o valor da cirurgia por clínica e especialidade, e o painel multiplica pelo número de pacientes convertíveis — com uma lista de quem acompanhar.

### 5. Benchmark
Também usa a planilha de Consultas, com filtros de Clínica, Especialidade, Médico e Período. Compara, em colunas verticais (total e as 4 principais especialidades, com botão para as demais), a conversão cirúrgica por comparecimento (cirurgias realizadas ÷ pacientes atendidos) da(s) clínica(s) filtrada(s) com a **melhor clínica da base inteira**, no total e por especialidade, em gráfico e tabela. Como cada olho operado conta como uma cirurgia, a conversão pode passar de 100%. A melhor clínica ignora o filtro de clínica e respeita o período. Só concorre quem tem 10 ou mais pacientes na categoria; se a seleção filtrada superar todas elas (por exemplo, uma clínica pequena com conversão alta), ela mesma vira a referência, com aviso de "amostra pequena", então a referência nunca fica abaixo dela. Marcar todas as clínicas equivale a não filtrar. Sem nenhuma clínica elegível, a linha aparece como "sem referência". O nome da clínica de referência não aparece escrito (só ao passar o mouse na tela), porque a página é impressa e exportada para as clínicas parceiras.

Um card de **mediana** compara os dias da consulta até a 1ª cirurgia da clínica filtrada com a menor mediana da base (total e especialidades principais). Em cada filtro, as listas de Especialidade e Médico mostram só o que existe nas clínicas marcadas. Um segundo indicador da página compara os **médicos que mais e que menos converteram** na seleção (clínica, especialidade e período), com até 5 de cada lado e só entre médicos com 10 ou mais pacientes. Com uma clínica filtrada, o ranking traz por padrão só os médicos (e as especialidades) dela; o botão "Mostrar médicos de outras clínicas" inclui os da rede, que aparecem só com o primeiro nome — fica a critério de quem vai enviar o relatório. Logo abaixo, um bloco por especialidade mostra os 10 primeiros médicos com a conversão e a posição de cada um, e um botão abre a lista completa. Ao exportar em PDF/JPEG ou imprimir, as listas saem completas.

> O filtro de **Médico** existe nas 5 páginas, sempre na mesma posição (Clínica, Especialidade, Médico, Período). O nome do médico vem da planilha misturado com anotações de campanha/equipe; o painel usa só o trecho antes do primeiro " - " para que o mesmo médico não apareça várias vezes.

## Requisitos mínimos da planilha

Para as páginas de **Consultas, Faturamento e Potencial de Ganho** funcionarem corretamente, a exportação do Farol precisa ter:
- Dados de identificação do paciente e o **status da jornada** preenchido (conforme a lista oficial de status do Farol)
- Os **campos de data** correspondentes a cada status — não basta o status em si
- Os **procedimentos do paciente**, em um dos três arranjos aceitos (ver abaixo)

Existem três arranjos possíveis para os procedimentos, e o painel aceita os três:

- **Uma linha por paciente, procedimentos em colunas paralelas** (até 5 abas — usadas por exemplo para acompanhar o 2º olho de catarata e o faturamento). Mesmo que a maioria fique vazia, as colunas precisam existir na exportação.
- **Uma linha por procedimento**, em que o mesmo paciente aparece em várias linhas (quem operou os dois olhos aparece duas vezes). Nesse arranjo as linhas são agrupadas e achatadas na importação, e o resto do cálculo é idêntico. Aqui não há teto de 5 procedimentos: o limite é quantas linhas o paciente tiver.
- **Uma linha por paciente, procedimentos empacotados numa coluna só** — todos os procedimentos vêm concatenados num único campo de texto, no formato `1: <data> - <status> | 2: <data> - <status>`. O índice numérico é a aba do procedimento e deve ser respeitado (não reordenar por data). Atenção ao separar data de status: o próprio status contém hífen (`CIRURGIA - REALIZOU 1º OLHO`), então só o **primeiro** hífen depois da data separa os dois. Também sem teto de 5.

⚠️ O export "resumido" (`busca-*.csv`) **não traz o campo de trava do faturamento** — a página de Faturamento não funciona com ele (toda cirurgia realizada aparece como pendente). Os demais cálculos funcionam normalmente. Esse export é montado coluna a coluna, então existem variantes dele **sem nenhuma coluna de procedimento**: nessas, todo paciente cai corretamente em "sem status", porque o dado não está na planilha.

## Exportação

Todo card de gráfico/indicador pode ser exportado em PDF ou JPEG; toda lista detalhada, em Planilha, CSV ou PDF. O botão "Imprimir Painel" no topo gera um PDF só dos gráficos e indicadores (sem as listas longas). O PDF de cada lista traz a data e a hora em que foi gerado.

A aba **Baixar relatórios** monta de uma vez um arquivo `.zip` com uma pasta por clínica: você marca as clínicas e os blocos de cada página (cards em JPEG ou PDF, listas em planilha) e o painel gera tudo no próprio navegador, usando os filtros de período, especialidade, médico e status já aplicados em cada página. Os blocos que comparam clínicas entre si saem numa pasta "comparação" opcional, e um `LEIAME.txt` lista os filtros usados e o que não pôde ser gerado. A última escolha de blocos e clínicas fica salva no navegador.

## Regras de negócio

Esta seção existe para que a lógica do painel possa ser reimplementada em **outra plataforma** (BI, aplicativo, backend) sem precisar ler o JavaScript. São as regras que mudam o número que aparece na tela — errar qualquer uma produz um painel que parece certo e está errado.

> ℹ️ As réguas numéricas (metas de conversão, faixas de SLA, limiares de atraso) estão na seção [Réguas e parâmetros](#réguas-e-parâmetros), mais abaixo.

### Regras principais

**1. Procedimento ativo — o painel não olha só a primeira cirurgia**
Cada consulta acompanha **N abas de procedimento** (o paciente pode operar os dois olhos, ou ter uma segunda cirurgia). O teto de 5 vale só para o arranjo em colunas paralelas, onde é a própria planilha que traz 5 colunas; nos outros dois arranjos o limite é quantos procedimentos o paciente tiver, e truncar em 5 perderia cirurgia — e pendência de faturamento — em silêncio. Regra de preenchimento: a aba 1 sempre conta, mesmo vazia — vazio é o pior caso; as abas seguintes só contam se tiverem qualquer valor, porque a maioria dos pacientes não terá um segundo procedimento. O **procedimento ativo** é a **última aba preenchida**, e é ela que define status, data e atraso do paciente em todo o painel. Sem essa regra, um paciente que operou o 1º olho e já tem o 2º agendado aparece como "resolvido" e a data da 2ª cirurgia nunca é checada — pode estar vencida há anos sem ninguém ver.

**2. Status da jornada — lista fechada, uma única função de classificação**
Os status vêm de uma lista oficial e fechada de 12 valores. Toda classificação passa por **uma única função**, usada por KPIs, funil, tabelas e ordenação. É a regra mais importante de arquitetura: telas que reclassificam status por conta própria divergem entre si — já aconteceu neste projeto e teve de ser corrigido.
Agrupamentos: exames (5 status distintos), aguardando a clínica agendar, cirurgia agendada, cirurgia realizada (1º e 2º olho), encerrou–desistiu, encerrou–sem indicação, e **"sem status" = status vazio + "aguardando retorno"** — o pior caso, porque não se sabe onde o paciente está.

**3. Atraso ("gargalo") — data marcada que já passou**
Qualquer status ainda em andamento (exame agendado *ou* pendente, aguardando a clínica agendar, cirurgia agendada) **do procedimento ativo** cuja data já passou conta como atraso. Status resolvidos e "sem status" ficam de fora — não há prazo a cobrar. Na tela isso vira 3 estados: data futura (em andamento), vence hoje (necessário atualizar) e vencida (atrasado).

**4. Conversão conta cirurgias, não pacientes** ⚠️ *contraintuitivo*
"Cirurgia realizada" soma **todas** as abas com cirurgia realizada de cada paciente, não só a do procedimento ativo — toda cirurgia feita é uma conversão válida. Duas consequências deliberadas: quem operou os dois olhos conta **2**, e os grupos **deixam de ser mutuamente exclusivos** (o mesmo paciente soma em "realizada" e no gargalo da cirurgia seguinte). Por isso a soma das colunas pode passar do total de pacientes e a taxa de conversão pode passar de 100% — é a régua de benchmark interno, não um bug.

**4b. Total atendidos conta pacientes; os status contam consultas** ⚠️ *as duas contagens não fecham, de propósito*
O total de atendidos (e o denominador da conversão) é a contagem de **pacientes distintos**. Já cada grupo de status é contado por **consulta**, porque a jornada é da consulta e não do paciente (ver "a chave do agrupamento é a consulta", abaixo): um mesmo paciente com duas consultas no período tem dois status independentes e aparece nas duas etapas. Somado ao efeito da regra 4, a soma dos status fica **acima** do total de pacientes. As duas premissas precisam estar **escritas na tela**, junto dos números — sem isso a conta parece simplesmente errada para quem recebe o relatório, que foi o que aconteceu neste projeto. Contar tudo por consulta "fecharia" a soma, mas passaria a chamar de paciente algo que não é.

**5. 2º olho de catarata**
Só se aplica a catarata: se a aba 1 é "realizou 1º olho" e nenhuma outra aba tem qualquer valor, o paciente é sinalizado como pendência de acompanhamento. Se a aba 1 já é "realizou 2º olho" (cirurgia isolada), não há follow-up. Se já existe uma aba 2 em andamento, ela vira o procedimento ativo e o alerta genérico não se aplica — o caso passa a ser acompanhado pelo próprio status dela.

**6. Faturamento — trava por aba**
Cada aba de procedimento tem um campo de trava: preenchido = cirurgia já reportada no fechamento financeiro da clínica e a taxa já paga; vazio = pendente. A trava conferida é sempre a **da mesma aba** do procedimento realizado — nunca misturar abas. Por isso 1º e 2º olho aparecem como **duas linhas** de pendência, não uma: cada linha é um procedimento, não um paciente.

A **estimativa a receber** é a taxa da central gestora — **25% do valor da cirurgia** — somada sobre cada cirurgia ainda **não trancada**. O valor da cirurgia é o mesmo valor base configurado por clínica e especialidade no Potencial de Ganho; cirurgia sem valor configurado fica fora da soma (e é sinalizada), nunca entra como zero.

**7. Potencial de ganho — quem é "convertível"**
Paciente que ainda não realizou a cirurgia e cujo status não é "sem indicação cirúrgica". **Inclui quem desistiu, de propósito**: desistência é tratada como reversível (pode ser financeira ou momentânea), enquanto "sem indicação" é motivo clínico real. O valor da cirurgia é negociado **por (clínica × especialidade)** — não é um valor único por especialidade —, é digitado manualmente (não existe na planilha) e fica salvo no navegador de quem usa. Combinação sem valor configurado **não entra na soma**, virando um aviso, em vez de ser contada como R$ 0 silenciosamente.

**8. NPS**
Promotor 9–10, neutro 7–8, detrator 0–6. Avaliação com nota ausente (tem avaliação qualitativa, mas não tem nota numérica) fica em um grupo separado e **não entra no cálculo do percentual**. Nota 0 é válida (detrator) — nunca tratar 0 como ausente, nem exportar ausente como 0.

### Réguas e parâmetros

Os valores abaixo são a configuração de referência do painel. Ficam centralizados em constantes, para poderem ser ajustados sem caçar número espalhado pelo código.

⚠️ **Regra de interface:** esses números **nunca aparecem escritos na tela**. O painel é aberto também pelas unidades parceiras, e o que elas veem é o **dado observado** ("Conversão cirúrgica: 25%") mais um **sinalizador qualitativo** ("abaixo do esperado", "em atraso crítico") — nunca o valor da régua. Ao reimplementar, manter essa separação: a régua decide a cor e o texto do alerta, ela não é exibida.

**Meta de conversão cirúrgica** — medida sobre quem **compareceu** à consulta, não sobre quem foi agendado:

| Especialidade | Meta |
|---|---|
| Catarata | 80% |
| Refrativa | 50% |
| Blefaroplastia | 40% |
| Retina | 40% |
| Demais especialidades com meta | 30% |

Especialidades terciárias não têm meta — ficam fora dessa métrica.

**SLA de mediana** — dias entre a consulta e a 1ª cirurgia:

| Faixa | Padrão | Blefaroplastia |
|---|---|---|
| Melhor que o esperado | ≤ 14 dias | ≤ 29 dias |
| Dentro da meta | ≤ 21 dias | ≤ 39 dias |
| Aceitável (sem alarme) | 22–30 dias | 40–50 dias |
| Ponto de atenção | 31–40 dias | 51–65 dias |
| Crítico | ≥ 41 dias | ≥ 66 dias |

Blefaroplastia tem régua mais larga por ser um procedimento eletivo/estético — a decisão do paciente é naturalmente mais lenta.

**Escalonamento de exame atrasado** — dias corridos desde a data marcada que já passou: **5 dias** = ponto de atenção, **15 dias** = ruim, **30+ dias** = crítico.

**Outros limiares**
- "Sem indicação cirúrgica" acima de **30%** dentro de uma especialidade sinaliza possível problema de triagem
- Abaixo de **10 pacientes** no filtro, o painel avisa que a amostra é pequena antes de qualquer conclusão

### Regras secundárias

**Ordem da Lista Detalhada dos Pacientes ("plug and play")**
A lista sai ordenada do lead mais quente para o mais frio, para que o responsável da clínica percorra de cima para baixo resolvendo primeiro o que converte mais rápido. Três camadas, nesta precedência:

1. **Status do procedimento ativo:** aguardando a clínica agendar → cirurgia agendada → exames → *aguardando retorno e sem status (empatados)* → catarata com 2º olho não acionado → demais já operados → desistiu → sem indicação
2. **Dentro do mesmo status:** atrasado → vence hoje → em andamento → sem data
3. **Desempate por especialidade** (níveis abaixo)

A mesma ordem vale na tela e nos arquivos exportados — e também na **lista de pacientes convertíveis** do potencial de ganho, que é uma lista de trabalho equivalente (ali o critério é o status, não o valor em R$: o dinheiro já está evidenciado nos cartões, e ordenar por valor colocaria um caso frio à frente de um lead quente).

**Uma régua de prioridade só, em todas as telas**
As recomendações de ação seguem **exatamente esta mesma ordem**. Ter duas hierarquias diferentes — uma na lista de pacientes, outra nas recomendações — faz o painel afirmar duas coisas distintas sobre o que é mais urgente; é uma divergência silenciosa, e foi preciso corrigi-la neste projeto. Itens de **gestão** (triagem, queda de conversão) não entram na régua: não são fila de paciente e ficam sempre no fim.

**Cor por grupo de status**
A cor comunica se há ação pendente, não o quanto o desfecho é bom:
- **Vermelho** — em atraso, **e também "sem status"/"aguardando retorno"**: não saber onde o paciente está é a pior pendência da jornada, e pintá-la de cinza faz o pior caso parecer o mais inofensivo da lista. Esses registros também recebem "necessário atualização" na coluna de ação, que antes saía vazia justamente neles.
- **Laranja** — vence hoje. **Azul** — em andamento, dentro do prazo.
- **Marrom** — encerrado **sem indicação cirúrgica**: desfecho clínico legítimo, sem ação a tomar além de encerrar o atendimento. Não deve dividir a cor de alerta com "desistiu", que é perda reversível e cobra ação.
- **Cinza** — só para status fora da lista oficial: "não reconhecido" é diferente de "não preenchido".

A planilha exportada usa as mesmas cores da tela; se divergirem, a exportação colorida perde o propósito.

**Níveis de especialidade**
- **Primárias:** catarata > refrativa > blefaroplastia > retina
- **Secundárias:** capsulotomia > pterígio > calázio > consulta oftalmológica
- **Terciárias:** estrabismo > glaucoma > ceratocone > córnea > demais

As terciárias ficam **fora das métricas de conversão e SLA**: a chance de indicação cirúrgica é estruturalmente baixa nelas, então "sem indicação" alto ali é esperado, não um alerta.

**Responsável pela ação nas recomendações**
Quando o paciente já tem indicação cirúrgica, quem contata é a **clínica parceira** — é ela que tem a indicação e/ou realiza o exame no próprio local. A **central gestora** entra só no exame clínico/laboratorial (a clínica parceira não faz esse exame) e nas revisões internas de gestão. Tom sempre propositivo, nunca acusatório.

**Presença ≠ jornada**
"Compareceu"/"faltou" é campo de presença na consulta e **não** é status da jornada cirúrgica — nunca misturar os dois. O painel trabalha só com quem compareceu. Se o export trouxer faltosos (`NÃO COMPARECEU`) ou consultas com presença ainda não marcada (`AGUARDANDO RETORNO` na coluna de presença — não confundir com o status de jornada de mesmo nome), eles são **retirados na importação**, antes de qualquer cálculo, e a contagem do que ficou de fora é exibida ao usuário; presença vazia ou desconhecida mantém o registro. Datas em número de série do Excel devem ser convertidas como data sem fuso (o serial 46363 é 07/12/2026), nunca como meia-noite UTC.

### Detalhes de implementação que fazem diferença

- **Fonte única por lista.** Cada lista tem uma função que devolve os dados já filtrados e ordenados; tela e exportações consomem essa mesma função. É o que garante que o arquivo baixado seja idêntico ao que está na tela, inclusive na ordenação — a exportação ignora só a paginação, nunca o filtro.
- **Mais de um layout de planilha.** Existem quatro formatos de exportação em uso, com nomes de coluna diferentes — e eles mudam sem aviso: um deles trocou as colunas de procedimento por um campo empacotado de um mês para o outro. Um mapa de apelidos de cabeçalho normaliza tudo para nomes canônicos **na entrada** — a alternativa (espalhar candidatos de nome por cada função) vira dívida técnica rápido. A detecção é por arquivo e o layout mais específico ganha, de modo que os formatos convivem sem conflito: cada importação substitui a base inteira.
- **Normalizar o arranjo na entrada, não no cálculo.** Nos formatos "uma linha por procedimento" e "procedimentos empacotados", a conversão para o formato interno (um registro por consulta, com os procedimentos em abas) acontece uma única vez na importação. Nenhuma regra de negócio precisa saber de qual arranjo o dado veio — é o que evita duas versões de cada cálculo.
- **A chave do agrupamento é a consulta, não o paciente.** Ao agrupar linhas de procedimento, usar identificador do paciente **+ data da consulta + especialidade + clínica**. O mesmo paciente pode ter duas consultas diferentes no período (especialidades e unidades distintas); agrupar só pelo identificador funde as duas e mistura a conversão cirúrgica de unidades diferentes.
- **A ordem das linhas não é confiável.** As linhas de procedimento podem vir fora de ordem cronológica. Ordenar por data do procedimento antes de montar as abas — senão o "procedimento ativo", que alimenta status, atraso e gargalo, sai errado. Dois procedimentos no mesmo dia são legítimos; nesse empate, manter a ordem do arquivo.
- **Datas.** Podem chegar como texto `dd/mm/aaaa`, como texto `mm/dd/aaaa` **ou** como número de série do Excel, às vezes com fração de hora. O leitor precisa aceitar os três — e a ordem dia/mês pode variar **entre colunas do mesmo arquivo** (um export real traz a data de nascimento em `dd/mm` e todas as demais em `mm/dd`). Detectar coluna a coluna: um valor com o 1º número > 12 só pode ser dia; um com o 2º > 12 idem. Coluna ambígua (todo dia e todo mês ≤ 12) precisa de um padrão declarado por layout.
- **Célula vazia nem sempre é vazia.** Um dos exports preenche toda célula sem valor com a string literal `null`. Sem limpar isso na entrada, vira status desconhecido, telefone e trava de faturamento "preenchida".
- **Identificador com sufixo decimal.** O mesmo identificador pode chegar como `635891` (numérico) ou `635891.0` (texto, em CSV). Normalizar, senão o mesmo paciente vira dois.
- **CSV.** Ler com UTF-8 explícito (senão corrompe acentos) e sem reinterpretação automática de tipos (senão datas de texto são lidas no padrão americano mês/dia e corrompem toda data com dia ≤ 12).

## Tecnologia

Arquivo único (`index.html`) — HTML, CSS (Tailwind) e JavaScript puro, sem backend, sem banco de dados, sem etapa de build. Bibliotecas via CDN (Chart.js, SheetJS, ExcelJS, html2canvas, jsPDF + AutoTable, Lucide Icons), com versão fixa e hash de integridade.
