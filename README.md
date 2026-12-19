# Nouzert Arts

Edite uma imagem ou crie uma prancha de personagem com diferentes ângulos, expressões e cenários. A edição roda no seu PC, sem assinatura. Depois de instalar, você pode usar o programa offline.

**[Baixar Nouzert Arts para Windows · ZIP de 78,3 MB](https://github.com/nouzert1/NouzertArts/releases/download/v1.1.1/Nouzert-Arts-v1.1.1-win-x64.zip)**

Dentro do ZIP, o arquivo **LEIA-ME.txt** traz as instruções rápidas.

Você precisa de Windows 64 bits e placa NVIDIA com suporte a CUDA e BF16. Reserve **60 GB livres** para instalar. A pasta pronta ocupa cerca de **49,38 GB**. Testamos em uma RTX 4060 Laptop de 8 GB.

## Como instalar

1. **Prepare o Python.** Se já tem o Python 3.13 de 64 bits, pule este passo. Senão, [baixe o instalador oficial](https://www.python.org/ftp/python/3.13.17/python-3.13.17-amd64.exe), abra o arquivo e clique em **Install Now**.
2. **Extraia o ZIP.** Clique com o botão direito no arquivo baixado do Nouzert Arts, escolha **Extrair tudo** e abra a pasta extraída.
3. **Dê dois cliques em Instalar.cmd.** Mantenha a internet ligada e a janela aberta. Os modelos são grandes e o download pode demorar. Quando aparecer **Tudo pronto!**, abra **Nouzert Arts.exe**.

Da próxima vez, abra apenas **Nouzert Arts.exe**. Para acessar pela área de trabalho, crie um atalho e mantenha o programa na pasta instalada.

## Como atualizar sem baixar os modelos de novo

Se você já usa a versão NVIDIA 1.0.1 a 1.1.0, feche o programa e substitua apenas o **Nouzert Arts.exe** pelo do novo ZIP. Os modelos instalados continuam valendo.

A partir da versão 1.0.4, cada edição salva apenas o PNG na pasta `galeria`. Os JSONs de edições anteriores continuam legíveis em `metadados`. Se você não precisa mais dos pedidos e sementes antigos, pode excluir esses JSONs sem afetar as imagens. Mantenha os arquivos de configuração da pasta principal.

## Remover o fundo de uma ilustração

Na tela principal, abra uma imagem ou selecione um resultado da **Galeria** e clique em **Remover fundo**. Não é preciso escrever um pedido. A galeria recebe uma cópia com o sufixo `_sem_fundo.png`, nas dimensões da imagem, com transparência. O original permanece intacto. O xadrez aparece só na prévia.

Para um lote, marque **Remover fundo** na **Criação avançada** antes de gerar. Cada variação é salva já recortada. **Exportar prancha** reúne os recortes em um PNG transparente sem legendas. Para guardar também a cena completa, gere com a opção desmarcada e recorte depois na tela principal.

No primeiro uso, o aplicativo pede autorização para baixar o [modelo de recorte de personagens do SkyTNT](https://huggingface.co/skytnt/anime-seg) (176 MB). O recorte roda na CPU e funciona offline após o download. O modelo é voltado a ilustrações e anime. Confira fios de cabelo, espaços entre dedos e acessórios finos antes de usar o PNG.

## Criação avançada

Abra **Criação avançada** no topo da janela. Para testar, comece com uma imagem e uma única variação. A edição simples continua disponível na tela principal.

1. Use **Arquivo** ou **Galeria** para escolher uma referência. Se preferir começar só com texto, o modo experimental usa uma tela branca vertical de 768 × 1024.
2. Em **Identidade**, escolha o **Tipo de personagem**. Animal, monstro, robô e outras categorias têm listas de espécies próprias. Por exemplo, escolha **Animal** e **Lobo** para pedir um lobo com postura natural. **Animal humanoide** permite pedir o mesmo animal com postura ereta.
3. Ajuste o **Visual** e a **Cena**. Em **Guia de tags**, pesquise em português ou inglês e clique em **Aplicar à ficha**. Um campo definido como **Livre** não acrescenta instruções. **Conferir pedidos** mostra o texto que o motor vai receber.
4. Use **Só cena** para uma imagem. Os atalhos **Vistas**, **Expressões** e **Ambientes** escolhem grupos. Em **Personalizar…** você pode combinar até 16 variações. Para um retrato triste, use **Só cena** e escolha **Retrato** e **Triste** na aba **Cena**.
5. Clique em **Gerar**. A referência fica visível até chegar o primeiro PNG. As imagens aparecem na prancha conforme terminam. Clique em uma delas para ampliar. **Ver resultados** permite abrir uma imagem no editor e **Exportar prancha** reúne o lote em outro PNG.

![Criação avançada com duas imagens do mesmo personagem, de frente e de perfil.](docs/criacao.png)

O programa usa uma semente por lote. Se você marcar **Frente**, o resultado frontal vira a base das outras imagens. Se começar sem referência, a primeira imagem passa a orientar as seguintes. Nos demais casos, cada variação usa a referência original. O modelo pode mudar detalhes do rosto, da roupa e do fundo.

Use o botão **Minimizar** da janela avançada para deixar a geração em andamento e volte pela barra de tarefas do Windows. A geração é sequencial. Após a primeira imagem, o aplicativo estima o tempo restante. **Interromper** preserva os PNGs prontos. Para **Continuar** na mesma sessão, mantenha os ajustes, os arquivos e a seleção de pendências. A ficha e a fila ficam na memória enquanto o aplicativo está aberto. **Limpar ficha** e **Novo** descartam essa seleção e mantêm os arquivos da galeria.

## Sua primeira edição

Clique em **Abrir imagem**, escolha uma foto e escreva o pedido. Experimente este exemplo com os controles iniciais.

> Transforme esta foto em anime. Mantenha a pose, a cor do cabelo e o fundo.

Clique em **Editar imagem**. O resultado aparece à direita e fica salvo na **Galeria**. Use **Salvar como** para enviar o PNG a alguém ou **Usar como base** para continuar editando.

![Exemplo de edição com Photo-to-Anime. À esquerda ficam a imagem de entrada, o pedido e os controles. À direita aparece o resultado.](docs/interface.jpg)

<details>
<summary><strong>Por que um ZIP de 78,3 MB precisa de 60 GB livres?</strong></summary>

O ZIP traz o aplicativo e o instalador. Na primeira execução de **Instalar.cmd**, o computador baixa os modelos usados para editar offline e as bibliotecas da placa de vídeo. Os 60 GB incluem uma margem para arquivos temporários. São valores de espaço em disco, separados da memória da placa de vídeo.

| O que fica instalado | Para que serve | Espaço aproximado |
| --- | --- | ---: |
| Rapid AIO V4 | Gera a edição da imagem. | 20,43 GB |
| Qwen, codificador de texto e imagem | Interpreta a imagem e o pedido. | 16,58 GB |
| 11 adaptadores LoRA | Orientam o tipo de edição, como anime ou iluminação. | 4,19 GB |
| VAE | Converte a imagem para o formato usado pelo modelo e reconstrói o resultado. | 254 MB |
| Processador, vocabulário e configurações | Preparam o texto e a imagem. | 21 MB |
| PyTorch e bibliotecas da GPU | Executam os cálculos na placa de vídeo. | 7,42 GB |
| Outras bibliotecas do Python | Carregam os modelos e processam os arquivos. | 395 MB |
| Aplicativo e guia | Mostram a interface e as instruções. | 79 MB |
| **Total da pasta instalada** | **Sem o recorte opcional, suas imagens e o cache externo do instalador.** | **49,38 GB** |

Os cinco primeiros itens somam **41,48 GB**. Os dois maiores modelos juntos ocupam **37,01 GB**. Os valores são arredondados em GB decimais. O Windows pode mostrar cerca de 46 GiB para os mesmos arquivos.

</details>

<details>
<summary><strong>O que faz cada um dos 11 adaptadores e quanto ocupa?</strong></summary>

Escolha um adaptador por edição. Todos já estão incluídos nos **4,19 GB** da tabela acima.

| Adaptador | Experimente para | Tamanho |
| --- | --- | ---: |
| Photo-to-Anime | Transformar uma foto em anime | 295 MB |
| Multiple-Angles | Mudar o ponto de vista da câmera | 236 MB |
| Light-Restoration | Suavizar sombras e luzes marcadas | 236 MB |
| Relight | Mudar a iluminação da cena | 236 MB |
| Multi-Angle-Lighting | Mudar a direção da luz | 295 MB |
| Edit-Skin | Ajustar a aparência da pele | 295 MB |
| Next-Scene | Imaginar a cena seguinte | 295 MB |
| Flat-Log | Reduzir o contraste das cores | 295 MB |
| Upscale-Image | Realçar detalhes da imagem | 1.180 MB |
| Upscale2K | Reforçar detalhes e nitidez | 590 MB |
| Dotted-Illustration | Criar uma ilustração com pontos | 236 MB |

O programa solicita 1024 pixels no lado maior, inclusive com Upscale2K. O nome do adaptador não determina a resolução final.

</details>

<details>
<summary><strong>Como ajustar uma edição?</strong></summary>

- Comece com **Photo-to-Anime**, **4 passos**, **guidance 1,0** e semente **Aleatória**. Mais passos e guidance acima de 1,0 podem aumentar o tempo de processamento.
- Para comparar dois pedidos, fixe a **semente** e mantenha os demais controles iguais. Para consultar a semente usada, passe o mouse sobre as dimensões assim que a edição terminar. Anote o valor antes de trocar de imagem ou fechar o app. Ao reabrir uma edição nova, você verá apenas as dimensões.
- A instrução vai ao modelo sem tradução automática. A edição pode mudar a imagem inteira. Descreva também o que deseja manter.
- O original fica intacto. A pasta `referencias` guarda cópias das imagens abertas. A pasta `logs` guarda diagnósticos.

</details>

<details>
<summary><strong>O que fazer se algo der errado?</strong></summary>

- **O download parou.** Confira a conexão e o espaço livre. Abra **Instalar.cmd** outra vez na mesma pasta. Ele reaproveita os arquivos válidos.
- **Falta Python.** Instale a versão do primeiro passo com o inicializador Python habilitado. Depois, execute **Instalar.cmd** novamente.
- **A GPU não foi reconhecida.** Confira o driver NVIDIA e o suporte a CUDA e BF16. O instalador testa a placa antes de baixar os modelos.
- **O programa abre, mas não edita.** Confira se extraiu o ZIP inteiro e executou **Instalar.cmd**. Mantenha o EXE junto dos outros arquivos extraídos.
- **O botão está desativado.** Abra uma imagem PNG, JPEG ou WebP e escreva o pedido. O limite é de 48 megapixels, proporção de 16 para 1 e 1.500 caracteres.

</details>

## Compartilhar

Envie o [link desta página](https://github.com/nouzert1/NouzertArts) ou o ZIP original. O download é público e dispensa conta no GitHub. Use o botão de download acima. A opção **Code → Download ZIP** baixa apenas a documentação.

[Notas da versão](https://github.com/nouzert1/NouzertArts/releases/tag/v1.1.1) · [Créditos e componentes](CREDITOS.txt)
