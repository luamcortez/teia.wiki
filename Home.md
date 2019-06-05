# Tópicos Especiais em Inteligência Artificial

Esta página tem por objetivo apresentar o tema, contexto e razão do trabalho proposto na disciplina de Tópicos Especiais em Inteligência Artificial

# Tema

Modelo para detecção de timbre de instrumento musical

# Contexto

"Timbre é a qualidade do som, que permite reconhecer a sua origem" (LACERDA, 1967, p. 1). A importância do reconhecimento do timbre acompanha a humanidade desde os primeiros momentos de vida, como quando um bebê consegue diferenciar a voz de sua mãe de outras, por exemplo. No entanto, as aplicações dessa habilidade afetam diretamente duas ambiências: a educação musical e automatização de transcrição de música para linguagem natural. A primeira, no sentido de que a percepção auditiva humana é um fator de profunda importância no desenvolvimento de técnicas específicas no aprendizado de um instrumento musical ou do canto. Ter a capacidade de diferenciar a técnica _stacatto_ da _portato_(técnicas de articulçao de nota), por exemplo, recai majoritariamente sobre o conceito de timbre, haja vista que nas outras dimensões da música, as duas técnicas quase não se diferenciam. E a segunda, no sentido de que a detecção separada de instrumentos, dada uma fonte sonora musical polifônica, é o maior gargalo para a transcrição automatizada, impedindo muitas vezes de se haver uma análise harmônica precisa. Acrescido a isso, existe o desafio da quantidade de instrumentos musicais e fontes sonoras musicais existentes, variabilidade e subclassificações desses instrumentos e estilos de performance que afetam o timbre. Um violinista de música celta dança e grita enquanto toca; um violinista de estilo barroco ornamenta notas singulares a seu bel prazer durante a performance; um violinista de estilo romântico aplica_rubatos_(técnica de alteração de tempo) à sua própria interpretação de uma peça.

# Proposta

Conforme os artigos selecionados demonstram, já existem modelos sendo aprimorados para a tarefa de identificação de instrumento musical e voz, porém, como dito anteriormente, existe uma enorme quantidade de instrumentos a serem analisados, agrupados, classificados e subclassificados. Neste presente trabalho, propõe-se realizar essas abordagens com instrumentos ainda desconhecidos pelos modelos atuais, com foco em música regional mato-grossense, na qual estão presentes instrumentos típicos como a viola-de-cocho, o reco-reco, viola-caipira e possivelmente, instrumentos não-regionais como a guitarra elétrica, porém se utilizando de timbre e estilo de performance típicos, como os encontrados em gêneros musicais regionais, como o cururu, o rasqueado e o lambadão.

# Utilidade

Tendo em vista as situações exploradas acima, um modelo capaz de discernir timbres, possivelmente por agrupamento, auxiliariam alunos de música a compreender como determinada técnica deve soar em termos de timbre, por meio de uma aplicação que comparasse o som produzido por ele ao do modelo, havendo a possibilidade de sugerir, permitir ou restringir variabilidade. E daria total fundamentação para o aumento de precisão das ferramentas de transcrição automatizada de música para linguagem natural (partitura), que atualmente encontram na distinção de fonte sonora o seu maior empecilho.

# Trabalhos Relacionados ao Tema

## Deep Convolutional Neural Networks for Predominant Instrument Recognition in Polyphonic Music

Publicação em revista internacional, cujo foco é investigar um método para reconhecimento de instrumentos predominantes em gravações profissionalmente produzidas de música ocidental, buscando com isso, um aumento da precisão dos resultados de modelos que buscam discernir quais instrumentos estão presentes em um dado áudio, além de uma estimativa da quantidade. Explora-se, na metodologia apresentada, a análise de espectogramas produzidos de arquivos de áudio.

Y. Han, J. Kim and K. Lee, "Deep Convolutional Neural Networks for Predominant Instrument Recognition in Polyphonic Music," in IEEE/ACM Transactions on Audio, Speech, and Language Processing, vol. 25, no. 1, pp. 208-221, Jan. 2017.
doi: 10.1109/TASLP.2016.2632307
URL: http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=7755799&isnumber=7756694

## Analyzing quality clarinet sound using deep learning. A preliminary study

Publicado em congresso internacional, esse trabalho explora o instrumento clarinete, atribuindo sua razão de ser à educação musical. Nele, os autores buscam compreender analiticamente algumas qualidades do som o que professores de clarinete lecionam, com o intuito de que os alunos alcancem um nível superior de performance mais rápido.

O. F. Chávez de la, F. F. de Vega and F. J. R. Diaz, "Analyzing quality clarinet sound using deep learning. A preliminary study," 2017 IEEE Symposium Series on Computational Intelligence (SSCI), Honolulu, HI, 2017, pp. 1-7.
doi: 10.1109/SSCI.2017.8285322
URL: http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8285322&isnumber=8280782

## Content-based auto-tagging of audios using deep learning

Artigo de publicação em congresso internacional, no qual os autores buscam classificar as faixas de áudio utilizadas em diferentes aspectos como gênero musical, instrumentos e emoções, para proporcionar um maior número de informações sobre aquele áudio ao ouvinte, automaticamente extraídas.

R. K. Nayyar, S. Nair, O. Patil, R. Pawar and A. Lolage, "Content-based auto-tagging of audios using deep learning," 2017 International Conference on Big Data, IoT and Data Science (BID), Pune, 2017, pp. 30-36.
doi: 10.1109/BID.2017.8336569
URL: http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8336569&isnumber=8336563


