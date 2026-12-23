# Nouzert Arts 1.3.0

Crie e edite personagens no Windows. A ficha reúne sua imagem, poses, roupas e câmera na janela principal. Depois da instalação, o processamento é local.

**[Baixar o instalador para Windows x64 · 83,8 MB](https://github.com/nouzert1/NouzertArts/releases/download/v1.3.0/Instalar-Nouzert-Arts-v1.3.0.exe)**

[Pacote ZIP · 83,6 MB](https://github.com/nouzert1/NouzertArts/releases/download/v1.3.0/Nouzert-Arts-v1.3.0-win-x64.zip) · [Executável avulso · 83,4 MB](https://github.com/nouzert1/NouzertArts/releases/download/v1.3.0/Nouzert-Arts.exe) · [SHA-256](https://github.com/nouzert1/NouzertArts/releases/download/v1.3.0/SHA256SUMS.txt)

Use o instalador para começar ou atualizar. O executável avulso só repõe a interface de uma instalação 1.3.0 completa. O ZIP tem o mesmo conteúdo do instalador para quem prefere extrair os arquivos manualmente.

## O que mudou

- A **Ficha de personagem** substitui a janela de poses. Ao editar, você continua vendo a referência no centro. Em telas menores, alterne entre **Personagem** e **Catálogo**.
- São **73 poses** com cinco vistas cada e **453 trajes**. Busque por nome, código ou tag. Trocar a roupa mantém a pose e o ângulo. Clique em **×** para retirar uma escolha.
- A variação **Deitada** usa o enquadramento lateral de 1024 × 576. O app sinaliza combinações incompatíveis de pose e câmera antes de gerar e identifica o resultado anterior enquanto a nova imagem é preparada.
- **Animar GIF** oferece prévia, duração, movimentos e exportação. O recorte em PNG e o efeito Slime continuam opcionais.

## Em desenvolvimento (próxima versão)

Estas mudanças ainda não estão no instalador 1.3.0. Elas entram no próximo lançamento.

- **Criador de personagem em camadas** como tela inicial. Para cada parte (corpo, rosto e olhos, cabelo, acessórios), escolha **Manter**, **Mudar** ou **Livre**, com as tags na ordem usada pela NovelAI. O resultado vai direto para a Ficha.
- **Poses por esqueleto.** A Ficha passa a guiar a pose com um mapa de pontos das articulações em vez do desenho do manequim. As linhas do manequim deixam de aparecer na imagem e a cabeça não é mais colada sobre o corpo. A imagem de referência serve para recriar a personagem na cena nova, não para ser copiada.
- **Pintar área no editor.** Pinte só o que deve mudar (uma peça de roupa, uma mão, um objeto) e escreva o pedido. O resto da imagem fica exatamente igual ao original. Há pincel com tamanho ajustável, borracha, desfazer e limpar.

## Instalação em três passos

É necessário Windows x64, Python 3.13 x64, GPU NVIDIA com CUDA e BF16 e internet na instalação. Reserve **60 GB livres**. A instalação base ocupa aproximadamente **49,40 GB** em disco. A edição foi testada em uma RTX 4060 Laptop de 8 GB.

1. Se ainda não tem o Python 3.13 x64, baixe o **Windows installer (64-bit)** na [página oficial do Python 3.13.17](https://www.python.org/downloads/release/python-31317/). Mantenha o inicializador Python habilitado.
2. Abra **Instalar-Nouzert-Arts-v1.3.0.exe**, escolha uma pasta local vazia e clique em **Instalar**. Se preferir o ZIP, use **Extrair tudo**, abra a pasta **Nouzert Arts** e execute **Instalar.cmd**. Não misture as duas opções.
3. Aguarde a conferência da GPU, dos modelos e do catálogo. Ao ver **Tudo pronto!**, abra **Nouzert Arts.exe** nessa pasta. Nas próximas vezes basta abrir o aplicativo.

## Atualização sem baixar os modelos novamente

Feche o aplicativo. Faça uma cópia da pasta se quiser poder retornar à versão anterior. No instalador, escolha a pasta que já contém **Nouzert Arts.exe** da mesma edição. Se usar o ZIP, extraia os arquivos sobre essa pasta e execute **Instalar.cmd**. O motor e os arquivos da ficha também mudaram. Atualize o pacote inteiro.

Os pesos válidos são reaproveitados. Mantenha `.rapid`, `modelos`, `galeria`, `metadados` e `referencias` na instalação. A galeria salva PNGs sem criar um JSON por edição.

## Primeiro teste da ficha

Abra uma imagem e clique em **Ficha de personagem**. Pesquise **P018**, selecione **Frente** e escolha a roupa **O041**. Confira a combinação abaixo da referência e use **Conferir pedido**. Para produzir uma imagem, clique em **Gerar 1 imagem**. Para comparar, mantenha a referência e mude apenas as escolhas desejadas.

As miniaturas são guias. O motor Rapid recebe a imagem original e as instruções de texto. A pose, os detalhes do rosto e o desenho da roupa podem variar. A seleção de cartões não dispara a geração.

### Catálogo offline

O instalador transfere cerca de 13,6 MB de miniaturas diretamente das fontes e verifica o SHA-256 de cada arquivo. A disponibilidade inicial depende das fontes. Se faltar algum cartão, feche o app e execute **Reparar-ficha.cmd**. O reparo reaproveita o que já está válido. Arquivos locais diferentes são preservados. Consulte `logs/instalacao.log` em caso de erro.

As referências de roupa do [CharaDB](https://github.com/taki-ttt/charadb/blob/main/LICENSE) destinam-se à consulta. As imagens não podem ser redistribuídas nem usadas para representar pessoas reais ou menores. Veja também os [créditos do Atlas](https://github.com/GeekLord/ai-pose-gallery-zh) e os [componentes do pacote](CREDITOS.txt).

## Animar uma ilustração

Abra a imagem ou selecione um resultado na galeria e clique em **Animar GIF**. Na ficha de personagem, abra a miniatura concluída para acessar o mesmo botão. Use uma personagem em pé e de frente. Combine balanço, respiração, piscada, arrepio e movimentos de mãos e pernas. Ative **Pernas** quando o corpo inteiro estiver visível.

Clique em **Criar prévia**. O aplicativo mostra a animação em repetição, as dimensões e o tamanho real do arquivo. Reduza a duração, a quantidade de quadros por segundo ou o lado maior para diminuir o arquivo. **Exportar GIF** salva uma cópia da prévia onde você escolher. Para usar em uma arte do Steam, selecione esse arquivo ao enviar a arte.

O cálculo roda na CPU e reutiliza os modelos locais de partes da personagem (468 MB) e recorte (176 MB). A posição das articulações é estimada. Fundos detalhados, olhos cobertos, poses de perfil e braços cruzados podem produzir imperfeições. Reduza a intensidade ou desative o movimento afetado. O GIF tem até 256 cores e transparência binária.

## Remover o fundo de uma ilustração

Na tela principal, abra uma imagem ou selecione um resultado da **Galeria** e clique em **Remover fundo**. Não é preciso escrever um pedido. A galeria recebe uma cópia com o sufixo `_sem_fundo.png`, nas dimensões da imagem, com transparência. O original permanece intacto. O xadrez aparece só na prévia.

Marque **Remover fundo** na **Ficha de personagem** antes de gerar. Cada variação é salva já recortada. **Exportar prancha** reúne os recortes em um PNG transparente sem legendas quando todos os resultados têm fundo removido. Para guardar também a cena completa, gere com a opção desmarcada e recorte depois na tela principal.

No primeiro uso, o aplicativo pede autorização para baixar o [modelo de recorte de personagens do SkyTNT](https://huggingface.co/skytnt/anime-seg) (176 MB). O recorte roda na CPU e funciona offline após o download. O modelo é voltado a ilustrações e anime. Confira fios de cabelo, espaços entre dedos e acessórios finos antes de usar o PNG.

## Transformar a personagem sem perder os traços

Na tela principal, abra uma ilustração, escreva `slime gosma rosa` e clique em **Aplicar Slime**. Na **Ficha de personagem**, escolha **Identidade → Monstro → Slime (gosma)** e mantenha **Preservar identidade da referência** marcado.

- Para manter o desenho, escolha **Minha cena** e deixe os outros atributos em **Livre**. Use **Cor da espécie** para a cor do gel ou escreva `slime rosa`, `slime verde` ou `slime lilás` na descrição. A cor junto de Slime tem prioridade sobre **Cor da espécie** e, por último, **Pele**. Os lábios e o cabelo acompanham o tom escolhido. **Visual → Cor do cabelo** permite dar outra cor às mechas. Sem escolher cor, a pele fica azul-clara e o cabelo verde-menta com reflexos brancos e pontas em degradê verde-limão.
- **Aplicar Slime** identifica pele, lábios e cabelo, cria reflexos e arredonda pontas livres. Salva uma cópia em PNG com as dimensões e a transparência da referência. **Remover fundo** também funciona aqui.
- Para mudar a cena, adicione uma descrição, pose, expressão ou outra variação. O botão passa a indicar a geração. A IA redesenha a cena antes do efeito e pode mudar detalhes. Confira o pedido na prévia. Com preservação ativa, cada vista usa a referência original.
- Para outras espécies, experimente `dragão vermelho`, `raposa branca` ou `elfa lilás` no início do pedido. O modelo recebe uma descrição dos traços da espécie e instruções para manter a identidade. **Cor da espécie** se aplica aos novos traços ou ao **Revestimento** escolhido. Por exemplo, escolha escamas vermelhas, cabelo verde e olhos azuis em campos separados. Confira o pedido antes de gerar. O modelo pode variar as cores e os detalhes.
- Desmarque **Preservar identidade da referência** para liberar a anatomia da criatura. Sem imagem de referência a criação continua livre.

O efeito local usa a CPU. No primeiro uso, o aplicativo pede autorização para baixar o [modelo de segmentação](https://huggingface.co/VioletXF/manga-character-parts-coreml/blob/455a6c49d8da28ccdaaa503b292550dea64af747/body-skin.json) de 468 MB. Ele funciona offline depois disso. Para melhores resultados, use uma ilustração de uma única personagem bem visível. A separação pode falhar em dedos, detalhes do rosto e acessórios com cores próximas às da pele.

## Ficha de personagem

Abra **Ficha de personagem** no topo da janela. Para testar, comece com uma imagem e uma única variação. A edição simples continua disponível na tela principal.

Em **Identidade → Espécies e raças…**, use **Abrir todas** ou **Fechar todas** para navegar pelas 17 pastas. A busca aceita nomes em português e inglês, com ou sem acento. Selecione uma opção dentro da pasta e clique em **Aplicar à ficha**. Os campos **Tipo de personagem** e **Espécie** mudam juntos. A escolha de uma espécie não inicia uma geração.

Para uma harpia, procure **Harpy** e escolha **Harpia**. As asas substituem os braços. Para uma personagem com corpo de aranha, procure **Arachne** e escolha **Aracne**. O pedido inclui um único corpo de aranha com quatro patas de cada lado. Confira o resultado, pois o modelo pode variar o número de membros.

1. Use **Arquivo** ou **Galeria** para escolher uma referência. Se preferir começar só com texto, o modo experimental usa uma tela branca vertical de 768 × 1024.
2. Em **Identidade**, escolha o tipo, a espécie e a constituição. Com referência, a opção **Preservar identidade da referência** orienta o modelo a conservar o rosto humano, o desenho e os acessórios. Sem referência, **Mangá colorido** e **Mangá P&B** em **Cena → Estilo** permitem ativar **Base humana de mangá**. Desmarque essa opção para desenhar a criatura com anatomia própria.
3. Em **Visual**, selecione o conjunto e a cor da roupa, se quiser alterá-los. A cor da espécie é independente. **Guia de tags** permite pesquisar em português ou inglês. **Conferir pedido** mostra o texto que o motor vai receber.
4. Escolha uma **Variação** e uma **Pose**. Nos perfis de uma pessoa em pé, o nome indica para onde o rosto aponta. Algumas variações definem a pose, o enquadramento ou a expressão e desativam esses campos. Volte a **Minha cena** para combinar os ajustes livremente.
5. A variação **Deitada** pede uma vista lateral de corpo inteiro em 1024 × 576, com as costas apoiadas, o rosto para cima e os braços junto ao corpo. Se combinar **Costas** com **Deitada de costas**, clique em **Usar perfil** para ajustar a câmera e o enquadramento. Para ver a mesma pose de cima, use **Minha cena** com câmera **De cima**.
6. Clique em **Gerar 1 imagem**. Cada clique produz um PNG e usa a referência selecionada. Para comparar, escolha outra vista e gere novamente. A prancha mostra o último resultado de cada variação. Durante a geração, **Anterior** identifica as imagens já concluídas. Repetir uma vista mantém as versões anteriores na galeria. Clique na imagem para ampliar ou em **Ver resultados** para abrir no editor. **Exportar prancha** reúne as imagens exibidas.

Para comparar mudanças, fixe a semente em **Ajustes**. O modelo recebe orientações de anatomia, roupa e ângulo no pedido principal, inclusive com guidance 1.0. Essas orientações reduzem conflitos entre instruções. O modelo ainda pode errar membros, o lado do perfil, o rosto e os detalhes do traje.

Use **Minimizar** para deixar a geração em andamento e volte pela barra de tarefas do Windows. **Interromper** preserva as imagens prontas. **Limpar ficha** e **Novo** descartam a seleção e mantêm os arquivos da galeria.

### Usar só o traço de um anime

Abra uma ilustração e escolha uma **Referência de traço** na aba **Animes**. Os dez títulos são atalhos para combinações editáveis de **Linha**, **Sombras** e **Detalhes**. O título não vai para o modelo. Os atalhos usam o adaptador selecionado em **Ajustes**, sem baixar modelos novos.

Com **Minha cena**, descrição vazia e os demais campos livres, o aplicativo pede que o modelo mude só o acabamento e preserve personagem, expressão, enquadramento e cenário. Use **Restaurar traço** para recuperar a combinação do título. Escolher **Livre** no seletor de referência limpa os três controles. Os ajustes de linha e sombras têm prioridade sobre escolhas incompatíveis de traço ou cel shading em **Cena → Acabamento**.

Em **Cena**, você pode escolher **Mangá colorido** ou **Mangá P&B** e definir a expressão separadamente. Estatura, cabelo, roupa, pose e espécie continuam na ficha. Ao escolher **Costas**, o aplicativo conserva o cabelo e omite a franja e os detalhes do rosto no pedido. Volte a **Frente** para recuperá-los. O resultado de cada vista é uma nova interpretação da imagem.

### Como usar o Guidance

Em **1,0** o modelo usa o pedido e a referência. Acima de **1,0**, cada passo também calcula o prompt negativo, uma lista de erros a evitar, como dedos ausentes e cortes indesejados. Isso aumenta o tempo de geração. Fixe a semente e compare **1,0** com **1,1** antes de aumentar mais. Valores altos podem alterar o traço. Efeitos locais independem do Guidance.

Na ficha de personagem, o pedido principal orienta o desenho das mãos humanas mesmo em 1,0. Na edição simples, mencione as mãos ou os dedos para incluir essa orientação. A pose pode esconder dedos. O modelo ainda pode errar a anatomia.

## Sua primeira edição

Clique em **Abrir imagem**, escolha uma foto e escreva o pedido. Experimente este exemplo com os controles iniciais.

> Transforme esta foto em anime. Mantenha a pose, a cor do cabelo e o fundo.

Clique em **Editar imagem**. O resultado aparece à direita e fica salvo na **Galeria**. Use **Salvar como** para enviar o PNG a alguém ou **Usar como base** para continuar editando.

![Exemplo de edição com Photo-to-Anime. À esquerda ficam a imagem de entrada, o pedido e os controles. À direita aparece o resultado.](docs/interface.jpg)

<details>
<summary><strong>Como se distribuem os 49,40 GB instalados?</strong></summary>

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
| Aplicativo e guia | Mostram a interface e as instruções. | 84 MB |
| Miniaturas e índice local | 818 referências para 526 cartões. | 14 MB |
| **Total da pasta instalada** | **Sem os modelos opcionais, suas imagens e o cache externo do instalador.** | **49,40 GB** |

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
- **O programa abre, mas não edita.** Confira se extraiu o ZIP inteiro e executou **Instalar.cmd**. O EXE avulso serve para repor o programa em uma instalação pronta.
- **O botão está desativado.** Abra uma imagem PNG, JPEG ou WebP e escreva o pedido. O limite é de 48 megapixels, proporção de 16 para 1 e 1.500 caracteres.

</details>

[Notas da versão](https://github.com/nouzert1/NouzertArts/releases/tag/v1.3.0)

Use os anexos do release para instalar. O botão **Code → Download ZIP** contém apenas a documentação pública.
