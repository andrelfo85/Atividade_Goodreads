Cometários sobre minha resolução:

## Principais resultados

1. **Auditoria do rótulo de gênero (Unidade 3).** O campo `genero_autor` tem
   erro sistemático: 886 dos 3.230 autores cujo prenome é classificado como
   feminino por um dicionário de nomes (27,4%) estão rotulados como
   “masculino” (por exemplo, Janet Evanovich, Diana Gabaldon, Alice Sebold,
   Paula Hawkins). A análise usa três especificações: E1 (rótulo original), E2
   (principal, sem os 1.274 livros com rótulo duvidoso) e E3 (duvidosos
   reclassificados como feminino).
2. **Diferença agregada (Unidades 4 e 5).** Em E2, a mediana de avaliações é
   3.129 para livros de autoras e 5.218 para livros de autores (razão de 0,60).
   Em log10, a diferença é −0,176, com intervalo bootstrap por autor de
   [−0,225; −0,124].
3. **Composição temporal.** Entre livros publicados de 2010 a 2019, a relação
   se inverte: a mediana dos livros de autoras é 1,46 vez a dos livros de
   autores. Comparando livros do mesmo ano (1990–2018), os de autoras recebem
   mais avaliações (+0,131 em log10). A diferença agregada reflete sobretudo um
   cânone antigo, muito avaliado e majoritariamente masculino (80% dos
   clássicos do recorte).
4. **Gênero literário.** A participação de autoras varia de 11% (History) a 91%
   (New Adult). Entre livros de 2010 a 2019, só não ficção e ficção científica
   continuam com mediana maior para livros de autores.
5. **Resenhas.** A taxa de resenhas por avaliação é maior entre livros de
   autoras no agregado (0,114 contra 0,076), mas a diferença desaparece quando
   se compara dentro de cada ano.
6. **Títulos.** Títulos de autoras usam mais *love*, *girl* e *woman*; títulos
   de autores, mais *war*, *man* e *world*, o que acompanha convenções de
   gênero literário.

Todos esses resultados valem apenas para o recorte, cujo critério de seleção e
data de coleta são desconhecidos.

## Referências consultadas para resolução

Além das referências da própria disciplina (listadas nos arquivos
`referencias.md` de cada unidade), foram verificadas e usadas:

- DALCASTAGNÈ, Regina (2005). A personagem do romance brasileiro
  contemporâneo: 1990-2004. *Estudos de Literatura Brasileira
  Contemporânea*, n. 26, p. 13–71.
- MERTON, Robert K. (1968). The Matthew Effect in Science. *Science*, v. 159,
  n. 3810, p. 56–63. DOI: 10.1126/science.159.3810.56.
- ROSSITER, Margaret W. (1993). The Matthew Matilda Effect in Science.
  *Social Studies of Science*, v. 23, n. 2, p. 325–341. DOI:
  10.1177/030631293023002004.
- SABRI, Nazanin; WEBER, Ingmar (2021). A Global Book Reading Dataset.
  *Data*, v. 6, n. 8, art. 83. DOI: 10.3390/data6080083.
- SANTAMARÍA, Lucía; MIHALJEVIĆ, Helena (2018). Comparison and benchmark of
  name-to-gender inference services. *PeerJ Computer Science*, v. 4, e156.
  DOI: 10.7717/peerj-cs.156.
- THELWALL, Mike (2017). Book genre and author gender:
  Romance>Paranormal-Romance to Autobiography>Memoir. *Journal of the
  Association for Information Science and Technology*, v. 68, n. 5,
  p. 1212–1223. DOI: 10.1002/asi.23768.
- THELWALL, Mike (2019). Reader and author gender and genre in Goodreads.
  *Journal of Librarianship and Information Science*, v. 51, n. 2,
  p. 403–430. DOI: 10.1177/0961000617709061.
- UNDERWOOD, Ted; BAMMAN, David; LEE, Sabrina (2018). The Transformation of
  Gender in English-Language Fiction. *Journal of Cultural Analytics*.
- VERBOORD, Marc (2012). Female bestsellers: a cross-national study of gender
  inequality and the popular–highbrow culture divide in fiction book
  production, 1960–2009. *European Journal of Communication*, v. 27, n. 4,
  p. 395–409. DOI: 10.1177/0267323112459433.
- BRASIL (2018). Lei nº 13.709 (LGPD), art. 5º, I e II.
- SLASHDOT (2020). Goodreads Is Retiring Its Current API, and Book-Loving
  Developers Aren't Happy. Reportagem de 17 dez. 2020.
