# Betchrys

**Electron · JavaScript · HTML/CSS · Node.js**

App desktop de gestão financeira para quem administra uma banca dividida em várias plataformas. Ele junta numa tela só o dinheiro que está na carteira, o saldo de cada conta, as operações em aberto e o resultado do mês, com lucro, ROI e taxa de acerto calculados sozinhos.

![Tela inicial do Betchrys](imagens/inicio.png)

Fiz o Betchrys para mim, para controlar minha banca de apostas esportivas. Eu fazia tudo em planilha e vivia perdendo a conta de quanto dinheiro tinha em cada casa. O foco do app é a parte financeira: saber onde está cada real e se o resultado está de fato positivo. Uso desde a primeira versão, e foi usando que ele chegou à versão 30.

## O que ele faz

Cada operação é registrada com valor, cotação e resultado, e o app atualiza na hora o saldo da conta onde ela foi feita. Depósitos e saques entre a carteira e as contas também entram, então o patrimônio total (carteira mais contas mais o que está em aberto) bate sempre com a realidade.

Tem visão do dia, do mês e do ano, gráfico de lucro diário com acumulado, melhor e pior dia, comparação entre contas e uma meta mensal. Também calcula operações de arbitragem (surebet), distribuindo o valor entre as pernas para garantir o mesmo retorno em qualquer resultado. Os campos numéricos aceitam fórmulas como numa planilha, exporta para Excel e tem tema claro e escuro.

| | |
|---|---|
| ![Operações do mês](imagens/apostas.png) | ![Contas](imagens/casas.png) |

![Desempenho do mês](imagens/desempenho.png)

*Os valores nas imagens são fictícios.*

## Como foi feito

Electron, com a interface inteira em HTML, CSS e JavaScript puro, sem framework. Foi uma escolha consciente: o app abre rápido, não tem build e eu entendo cada linha do que está na tela.

Duas coisas me tomaram mais tempo do que eu imaginava.

A primeira foi não perder dados. A gravação é atômica (arquivo temporário e troca), tem um backup por dia guardando os últimos 30, e se o arquivo de dados existir mas estiver ilegível o app abre vazio e se recusa a gravar, para não sobrescrever o original. Se uma gravação falhar, a tela volta para o último estado salvo, então o que aparece e o que está no disco nunca ficam diferentes.

A segunda foi desempenho. Em 4K com escala de 300%, a lista de operações chegou a travar. Refiz a renderização para atualizar só os dias que mudaram, usei `content-visibility` para não desenhar o que está fora da tela (abrir a lista caiu de 48 para 27 ms) e descobri que as falhas de imagem que apareciam com a placa de vídeo vinham do DirectComposition, não da GPU em si. Desligando só isso, o app roda a 60 fps; e se o processo da GPU cair duas vezes, ele volta sozinho para o modo que desenha tudo no processador.

O layout foi refeito em mobile first com container queries, então funciona igual numa janela estreita do lado de outra e em tela cheia.

## Situação

Versão 30.1, em uso diário. A ideia é transformar em produto, com um assistente que lê comprovantes e cadastra as operações sozinho, por isso o código-fonte é privado. Se você está avaliando meu trabalho e quer ver o código, me chame que eu libero o acesso.

Arthur Pierry Costa · Ciência da Computação, Centro Universitário Dom Helder Câmara (BH) · arthurpierry78@gmail.com
