
# Projeto de PDI (Bruna, Klayvert e Felipe)

- Recebe imagens PNG (L de 8 Bits, ou seja, tons de cinza) Cada pixel armazena um único número de 0 a 255, onde 0 é preto e 255 é branco. Os valores entre 0 e 255 são os tons de cinza.
- PNG RGB de 24 bits guarda 3 valores por pixel. Um para vermelho, verde e azul. São 8 bits por canal (R, G ou B), totalizando 24 bits por pixel. Combinando esses 3 canais, é possível representar cerca de 16,7 milhões de cores.


Neste projeto, a imagem de entrada nunca é mexida. A exportação da imagem não sobrescreve a imagem original.

## Processos disponíveis:

| Categoria         | Processos                                                         | Modos                                                        |
| ----------------- | ----------------------------------------------------------------- | ------------------------------------------------------------ |
| Decomposições     | RGB; HSV convencional                                             | RGB                                                          |
| Intensidade       | Limiarização, logarítmica, potência/gama, fatiamento, equalização | Limiarização, fatiamento e equalização: L; log/gama: L e RGB |
| Filtros Espaciais | Gaussiano, Mediana, Mínimo, Máximo, Mediana adaptativa            | L e RGB por canal                                            |
| Realce e Bordas   | Máscara de aguçamento, Laplaciano, Sobel                          | L e RGB por canal                                            |
| Frequência        | Gaussiano PB/PA, Butterworth PB/PA                                | L e RGB por Canal                                            |
| Ruídos            | Gaussiano, Sal, Pimenta, Sal e pimenta                            | L e RGB                                                      |
## 1. Decomposições e Modelos de Cor

- RGB: Modelo orientado a telas e hardware que representa a cor como um ponto dentro de um cubo tridimensional unico.
- Modelo HSV (Hue, Saturation, Value): Separa a informação visual de maneira muito mais intuitiva para a percepção humana, onde:
	- **H (matiz/tom):** é a cor pura percebida (ex: vermelho, verde, azul) medida como um ângulo de 0º a 360º.
	- **S (saturação):** pureza da cor ou quantidade de branco presente (cores muito saturadas são vivas; pouco saturadas são tons acinzentados ou pastéis).
	- **V (valor/brilho):** a quantidade de luz ou intensidade do nível de cinza
	- A grande vantagem do HSV é que permite modificar o brilho ou contraste da imagem alterando apenas o canal V sem distorcer as tonalidades de cor (H e S).

## 2. Transformações de Intensidade (ponto a ponto):

São operações que ajustam o valor de cada pixel individualmente com base em uma função matemática.
- **Limiarização:** Converte a imagem em binária (preto e branco puros). Valores acima de um corte k ficam claros e abaixo ficam escuros. Muito usada para separar objetos do fundo.
- **Transformação Logarítmica:** Expande e clareia regiões muito escuras enquanto comprime as altas intensidades. É ideal para revelar detalhes escondidos em sombras ou exibir o espectro da transformada de Fourier.
- **Transformação de Potência/Gama:** Ajusta o contraste e brilho de forma flexível. Se y < 1, clareia a imagem e expande tons escuros; se y > 1, escurece a imagem e comprime tons baixos.
- **Fatiamento de Intensidade:** Destaca apenas uma faixa específica de tons de cinza (clareando-os ou atribuindo uma cor específica) e mantém ou escurece o restante.
- **Equalização de Histograma:** Redistribui os tons de cinza para que ocorram com frequência similar, espalhando as intensidades pela faixa dinâmica e aumentando o contraste geral da imagem.

## Filtros Espaciais

Operam usando uma janela/máscara espacial (kernel) que desliza sobre a imagem calculando um novo valor para o pixel central a partir de seus vizinhos.
- **Filtro Gaussiano Especial:** Calcula uma média ponderada onde os pixeis mais próximos do centro têm maior peso, seguindo uma curva em sino governada pelo desvio padrão. Quanto maior o desvio padrão, mais suave e borrada fica a imagem. O kernel é normalizado (a soma dos pesos é 1) para não alterar o brilho médio da imagem.
- **Filtro de Mediana:** Ordena todos os pixeis da vizinhança e substitui o central pelo valor do meio. É excelente para elimitar ruídos abruptos sem borrar as bordas com tanta força quanto uma média.
- **Filtros de mínimo e máximo:** Substituem o píxel central pelo menmor ou pelo maior valor da janela, respectivamente.
- **Mediana adaptativa:** Ajusta dinâmicamente o tamanho da janela de vizinhança conforme detecta a presença de impulsos locais, preservando melhor os detalhes finos onde não há ruído

## Realce e Detecção de Bordas

Bordas são transições rápidas de intensidade (degraus ou rampas):
- **Máscara de Aguçamento**: Cria-se uma máscara de detalhes subtraindo a versão borrada da original. Em seguida, soma-se essa diferença ponderada por um ganho k maior ou igual a 0 de volta à imagem original, destacando contornos e detalhes finos.
- **Laplaciano**: Operador de derivada de 2ª ordem que realça mudanças abruptas em todas as direções (isotrópico). Gera realces marcantes no início e térmico de transições de intensidade.
- **Gradiente de Sobel**: Operador de derivada de 1ª ordem que mede a variação da intensidade nas direções horizontal e vertical. A magnitude aproximada por |Gx| + |Gy| quantifica a força das bordas presentes.

## Filtragem no domínio da frequência

Utiliza a **Transformada Rápida de Fourier (FFT)** para decompor a imagem em ondas senoidas de diferentes frequências espaciais:
- **Baixas frequências (centro do espectro especializado):** representam áreas homogêneas, variações lentas de intensidade e a iluminação média (nível DC).
- **Altas frequências (periferia do espectro):** representam bordas, linhas finas, transições bruscas e ruído. 
- **Passa-baixa:** Deixa passar as baixas frequências e bloqueia as altas, suavizando e borrando a imagem.
- **Passa-alta:** Bloqueia as baixas frequências e deixa passar as altas, realçando bordas e detalhes finos.
- **Frequência de corte**: o raio limite a partir do centro que define a transição do filtro. Pode ser medido em bins (pixels no plano da frequência) ou como uma fração relativa ao raio máximo.
- **Filtros Gaussianos (PB/PA)**: têm uma transição suave em formato de curva normal; não possuem descontinuidades e, portanto, não causam efeito de ondulação (ringing) na imagem.
- **Filtros Butterworth (PB/PA):** apresentam uma transição suave ajustada pela ordem n. Para ordens baixas como n = 2, filtram bem sem introduzir oscilações visíveis; com ordens maiores (ex.: n >= 3), a transição fica mais íngreme e começa a surgir o efeito de ringing.

## Modelos de Ruído
- **Ruído Gaussiano:** Erro aleatório aditivo que segue uma distribuição normal com média u e desvio padrão. Manifesta-se como uma granulação uniforme distribuída por toda a imagem.
- **Ruído Sal e Pimenta (impulsivo):** pixeis aleatórios que são corrompidos para os valores extremos: sal (pixeis brancos/255) ou pimenta (pixeis pretos/0). A densidade define a fração total de pixeis afetados e a proporção define o quanto desse ruído será sal versus pimenta.
## Parâmetros Principais

- **Janelas espaciais:** são a região de pixeis vizinhos que o filtro analisa. Uma janela 3x3 usa 9 pixeis. Ela precisa ser ímpar para ter um pixel central e caber na imagem. Em uma imagem de 20x10, por exemplo, a maior janela permitida seria 9x9.
- **Gaussiano Espacial:** suaviza a imagem. O sigma controla quanto a vizinhança influencia o resultado. Valores maiores geralmente produzem mais desfoque. "Kernel normalizado" significa que os pesos do filtro somam 1, ajudando a preservar o brilho de regiões uniformes. 
- **Aguçamento:** destaca detalhes. O programa subtrai uma versão suavizada da original para encontrar os detalhes e depois os adiciona de volta. O ganho controla a intensidade desse realce. Ganho 0 mantém a original, e valores maiores reforçam os detalhes. 
- **Laplaciano e Sobel:** destacam mudanças de intensidade, como bordas. As janelas podem ser 3x3, 5x5 ou 7x7. No sobel, 6x mede mudanças na direção horizontal e 6y na vertical. Somar |6x| + |6y| combina as duas respostas, usando suas intensidades sem considerar o sinal.
- **Filtros de frequência** usam `D0` como frequência de corte. No passa-baixa, um corte menor costuma suavizar mais. No passa-alta, o corte define quais variações rápidas são preservadas. Você pode informar o corte em unidades da grade da FFT ou como uma fração do máximo. No modo normalizado, `0,25` significa 25% de `Dmax`. A ordem `n` do Butterworth controla a rapidez da transição entre frequências preservadas e atenuadas.
- **Ruído gaussiano** adiciona variações aleatórias aos pixels. A média `mu` desloca essas variações para clarear ou escurecer a imagem. O `sigma` controla sua intensidade. Com `mu=0` e `sigma=0`, a imagem fica igual. Densidade `0,10` significa selecionar 10% dos pixels para ruído impulsivo. Proporção de sal `0,70` significa que 70% dos pixels selecionados viram brancos e os outros 30% viram pretos.

## Convenções matemáticas que afetam o resultado

Essas são as regras que o programa segue para calcular as imagens.

- **HSV** separa a cor em três partes. **H** é o matiz, ou seja, a cor. **S** é a saturação, que indica o quanto a cor é intensa ou acinzentada. **V** é o brilho. O programa transforma cada componente em uma imagem com valores de 0 a 255. O matiz funciona como uma roda de cores, em que 0° e 360° representam a mesma posição.
- **Arredondamento e limites dos pixels**. Durante os cálculos, o programa usa números decimais com alta precisão. Ao produzir a imagem final, arredonda os valores e os limita entre 0 e 255. Por exemplo, `10,5` vira `11`, valores negativos viram `0` e valores acima de `255` viram `255`.
- **Equalização de histograma** redistribui as intensidades usando a quantidade acumulada de pixels até cada tom de cinza. Essa proporção acumulada é chamada de **CDF**. O programa a multiplica por 255 e arredonda para obter o novo valor do pixel. Essa convenção pode transformar uma imagem de intensidade constante em uma imagem totalmente branca.
- **Bordas da imagem**. Para filtrar pixels próximos das extremidades, o programa precisa de vizinhos que estariam fora da imagem. Ele cria esses vizinhos refletindo os pixels internos, como um espelho, sem repetir o pixel da extremidade.
- **Laplaciano** destaca mudanças de intensidade, como bordas e detalhes. Para realçar a imagem, o programa calcula `original − Laplaciano`. Ele também mostra uma versão ajustada do Laplaciano para facilitar sua visualização. Em RGB, o ajuste usa a mesma escala para os três canais.
- **Filtros de frequência**. O programa amplia a área de cálculo preenchendo-a com zeros, dobrando a altura e a largura. Depois, usa a **FFT** para trabalhar com as frequências da imagem. Ao terminar, usa a transformação inversa e recorta o resultado para o tamanho original. Esse preenchimento reduz a interferência entre bordas opostas da imagem. O **passa-baixa** preserva variações suaves e reduz detalhes finos, produzindo suavização. O **passa-alta** destaca variações rápidas, como bordas. Nos filtros Gaussiano e Butterworth, o passa-alta é calculado como `1 − passa-baixa`. No Butterworth, a ordem controla quão brusca é a transição do filtro.
- **Ruídos**. O ruído gaussiano adiciona variações aleatórias separadas em cada canal RGB. Os ruídos sal e pimenta selecionam posições sem repetir pixels. Em uma imagem colorida, cada posição escolhida vira um pixel inteiro branco ou preto. A densidade controla quantos pixels são selecionados, e a proporção de sal define quantos deles ficam brancos.
# **Possíveis Perguntas:**

## Porque H é circular?
Porque H representa uma posição na roda de cores, medida em graus.
Nessa roda, passamos por vermelho, amarelo, verde, ciano, azul e magenta, até voltar oa vermelho.
Por isso, 0º e 360º representam a mesma cor. 
Isso afeta os cálculos. Para calcular uma média de matizes corretamente, precisamos considerar esas circularidade
## Toda imagem PNG é aceita?
Não.
## Por que a entrada é PNG? 
São entradas práticas pro algoritmo. Cinza pra operações como limiarização e equalização, e RGB pra decomposição de cor e processamento por canal. PNG preserva os valores dos pixeis sem a perda causada pela compressão do JPG. Isso facilita resultados prevísiveis e comparações

## O que aconteceria se fosse um JPG ao invés de um PNG?
O JPG pode mudar os valores dos pixeis ao comprimir a imagem, além de eventualmente incluir outros modos de cor, como o CMYK

## Daria pra entrada ser PNG e a saída um JPG?
Sim, tecnicamente poderia sim. Porém a saída JPG é comprimida com perda, então pode não preservar exatamente os resultados dos filtros. 

## Porque rejeita RGBA, Paleta, CMYK?
RGBA tem um canal extra de transparência. Os algoritmos atuais esperam somente um canal para cinza ou três para RGB.
Paleta guarda índices que apontam pra uma tabela de cores. Seria preciso convertê-la para RGB ou cinza antes do processamento.
CMYK usa quatro canais de tinta. O aplicativo não implementa esse modo.
Ele rejeita estes casos para evitar processar os canais de forma incorreta e para manter a entrada dentro do escopo passado pelo professor Augusto. 