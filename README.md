# Planejador de Concursos

Gera um cronograma de estudos para qualquer concurso a partir do edital e de uma planilha com o conteúdo programático.

## Como usar

1. Abra o app e vá em **Novo concurso**.
2. Carregue a planilha do conteúdo programático (.xlsx, .xls ou .csv). O botão **Baixar planilha modelo** gera o formato esperado:

   | Cargo (opcional) | Disciplina | Tópico | Questões | Peso |
   |---|---|---|---|---|
   | | Língua Portuguesa | Interpretação de textos | 10 | 1 |
   | | Língua Portuguesa | Concordância | | |
   | Analista | Direito Administrativo | Atos administrativos | 8 | 2 |

   - Linhas com o cargo em branco valem para todos os cargos (conhecimentos básicos).
   - Questões e peso só precisam aparecer na primeira linha de cada disciplina.
   - Uma célula com vários itens numerados ("1 … 2 … 3 …") é dividida em tópicos.
3. Confira a data da prova, a banca, o cargo e a tabela de disciplinas, e clique em **Gerar cronograma**.

Dentro do Claude (artefato), o app também lê o **edital em PDF**: o Claude extrai banca, data, cargos, questões, pesos e, se não houver planilha, os tópicos. Na versão do GitHub Pages essa leitura não existe, e a planilha precisa ter as colunas Questões e Peso.

## Regras do cronograma

- Prioridade das disciplinas por **nº de questões × peso**, alternando disciplinas.
- Blocos de estudo de duração fixa (padrão de 90 min) e horas por dia da semana.
- Revisões espaçadas em **1, 7 e 30 dias**. Só avança se o acerto atingir a meta (padrão de 70%).
- Revisão rápida de 30 min quando sobra tempo no dia.
- Simulado aos domingos. Nos últimos 7 dias, as revisões podem ocupar o dia todo. Nos últimos 5, só simulados.
- Baterias de questões priorizam disciplinas com acerto abaixo da meta.
- O cronograma é recalculado a cada registro.

Todas essas regras podem ser ajustadas na aba **Ajustes**.

## Onde ficam os dados

No GitHub Pages, os dados ficam só no navegador (localStorage). Para levar para outro aparelho, use **Ajustes → Backup**. No Claude, os dados também são salvos na sua conta.
