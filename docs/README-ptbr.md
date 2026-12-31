# ⚔️ Claim Your Hero

> 🇺🇸 **Read this README in English:** [English version](../README.md)

No começo do jogo, os jogadores veem em tela cheia os heróis que você preparou. Leem sobre cada um, veem quem mais está olhando para o mesmo herói e reivindicam o que querem. O módulo faz dele o personagem do jogador, com permissão de Proprietário, sem você configurar nada à mão.

![A tela de seleção de heróis — uma galeria em tela cheia de cards de heróis com um painel de detalhes à direita](pick-hero.webp)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Donate-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/mestredigital) [![More Modules](https://img.shields.io/badge/Foundry%20VTT-More%20Modules-red?style=for-the-badge&logo=gamepad)](https://mestredigital.online/pages/projetos-en)

## Vídeo

[![Claim Your Hero — vídeo de apresentação](https://img.youtube.com/vi/5CCyTKubE1A/maxresdefault.jpg)](https://youtu.be/5CCyTKubE1A)

## O que os jogadores fazem

A tela ocupa toda a janela do navegador. Cada card mostra um retrato, um nome e os ícones das funções que aquele herói pode cumprir. Passe o mouse sobre um ícone para ler o que a função faz.

1. Clique em um card. Um painel lateral abre com a arte grande e a descrição.
2. Clique em **Reivindicar este Herói**. Um Mestre precisa estar conectado para confirmar.

O jogador vira Proprietário daquele Ator, o Ator é definido como o personagem atribuído dele e ninguém mais pode reivindicá-lo.

Vários jogadores podem navegar ao mesmo tempo. Quando dois deles estão olhando para o mesmo herói, o card mostra quem está interessado, e o primeiro a confirmar leva.

Quem já tem um herói o vê marcado como **Seu Herói** quando a tela abre de novo, por exemplo depois que você clica em **Mostrar aos Jogadores**. O botão **Liberar Herói** no painel devolve o herói aos demais, e o jogador pode escolher outro.

Com **Permitir Ver Fichas de Personagem** ligado, os heróis não reivindicados também têm um botão **Ver Ficha de Personagem**. Quem clica recebe permissão de Observador só para aquele herói. Vários jogadores podem olhar a mesma ficha ao mesmo tempo.

## Montando a lista

Nas configurações do jogo, na parte do Claim Your Hero, clique em **Configurar Lista**. Os jogadores ficam à esquerda, com um ponto verde para os conectados e o personagem atual de cada um. Os heróis ficam à direita.

![O painel da Lista do Mestre — jogadores e seus personagens atribuídos à esquerda, heróis disponíveis à direita](config-screen.webp)

Arraste um Ator da barra lateral ou de um compêndio para a área **Heróis Disponíveis**. Você também pode soltar uma pasta de Atores para adicionar tudo o que há nela, incluindo subpastas. Atores de compêndio são importados para o mundo automaticamente.

O botão de lápis de um herói abre o editor de apresentação.

![O editor de apresentação por herói — imagens de card e detalhe, uma descrição em texto rico e caixas de função](config-actor.webp)

| Campo | Onde aparece |
|---|---|
| **Imagem do Card** | A miniatura quadrada na galeria. Vazio, usa o retrato do Ator. |
| **Imagem de Detalhe** | A arte grande no painel lateral. Vazio, usa a imagem do card. |
| **Descrição** | O texto que os jogadores leem no painel lateral. |
| **Origem da Descrição** | De onde vem esse texto (veja [Descrições da ficha do Ator](#descrições-da-ficha-do-ator)). |
| **Funções** | As funções que este herói pode cumprir. |

O que mais dá para fazer neste painel:

- Ocultar um herói dos jogadores sem tirá-lo da lista, útil para um personagem que só aparece no meio da campanha.
- Arrastar um herói sobre um jogador para atribuí-lo direto, sem a tela de seleção. Você precisa confirmar.
- Desatribuir o personagem de um jogador. A propriedade é removida e o herói fica disponível de novo.
- Clicar em **Mostrar aos Jogadores** para abrir a tela para todos os conectados, ou usar o botão na linha de um jogador para abrir só para ele.
- Clicar em **Pré-visualizar** para ver a tela antes dos jogadores.

### Permissões de ficha

Reivindicar um herói não remove as visualizações que o jogador abriu em outros heróis. Cada herói mostra um olho com o número de jogadores que podem vê-lo, e passar o mouse lista os nomes. **Limpar Permissões** remove essas visualizações em um clique. Enquanto houver visualizações pendentes, o diretório de Atores também tem um botão que leva a este painel.

As visualizações pendentes também são removidas quando você desliga **Permitir Ver Fichas de Personagem** e quando o mundo carrega. A permissão volta para o padrão do Ator. O herói reivindicado pelo jogador não é afetado.

## Funções e composição do grupo

As funções são opcionais. Elas ajudam um grupo que quer uma composição equilibrada.

![O editor de Funções da Equipe — o catálogo de funções à esquerda e a composição recomendada à direita](config-roles.webp)

Clique em **Configurar Funções** nas configurações do módulo, ou em **Funções** no painel da Lista. O módulo vem com oito funções: Tanque, Curandeiro, DPS Corpo a Corpo, DPS à Distância, Suporte, Controlador, Batedor e Diplomata. Você pode mudar o nome, a descrição e o ícone de cada uma, criar as suas com **Adicionar Função**, excluir as que não usa ou voltar ao conjunto original com **Restaurar Padrões**. Uma função excluída some dos heróis e da recomendação.

Ao lado da lista, marque as funções que o grupo deve cobrir. A tela de seleção passa a mostrar uma barra com elas e indica quais já estão cobertas e quais faltam conforme os heróis são reivindicados.

## Descrições da ficha do Ator

Normalmente os jogadores leem o texto que você escreve no editor de apresentação. O módulo também pode ler da ficha do Ator, assim o texto fica em um lugar só. Clique em **Descrição** no painel da Lista:

- **Ler Descrição da Ficha do Ator** é o padrão dos heróis configurados para herdar. Quando o campo da ficha está vazio, aparece o seu texto.
- **Campo de Descrição do Ator** é o caminho do campo a ler, por exemplo `system.details.biography.value`. Ele já vem preenchido em dnd5e e Daggerheart. Em outros sistemas você o digita, e o painel tem um link para pedir suporte nativo. **Restaurar Campo Padrão** traz o caminho original de volta.

Segredos do Mestre na descrição do Ator não aparecem para os jogadores.

Cada herói pode ignorar a escolha global com **Origem da Descrição**:

| Modo | O que mostra |
|---|---|
| **Herdar da configuração global** | Segue a opção acima |
| **Da ficha do Ator (personalizado como alternativa)** | A ficha, ou o seu texto quando a ficha está vazia |
| **Apenas texto personalizado** | O seu texto |

## Sons e fundo

**Configurar Sons** define o som tocado quando o cursor passa sobre um card, quando um herói é selecionado e quando uma reivindicação é confirmada, além de um volume único para os três. Serve qualquer arquivo de áudio dos seus dados do Foundry.

**Configurar Fundo** coloca uma imagem ou um vídeo em loop atrás da galeria. Os vídeos tocam sem som. Uma sobreposição escura com opacidade ajustável mantém os cards legíveis. O mesmo painel muda o título no topo da tela. As mudanças aparecem na hora nas telas dos jogadores.

## Configurações

Todas ficam nas configurações do jogo, na parte do Claim Your Hero.

| Botão | O que abre |
|---|---|
| **Configurar Lista** | Jogadores, heróis e atribuições |
| **Configurar Funções** | As funções e a composição recomendada |
| **Configurar Sons** | Os três sons e o volume |
| **Configurar Fundo** | O fundo e o título da tela |

| Opção | Padrão | O que faz |
|---|---|---|
| **Abrir Seleção Automaticamente** | Ligado | Abre a tela para quem se conecta sem personagem, quando há pelo menos um herói na lista |
| **Permitir Ver Fichas de Personagem** | Ligado | Deixa os jogadores abrirem a ficha de um herói pela tela de seleção |

## Instalação

O Claim Your Hero precisa do Foundry VTT v14. Instale pelo navegador de módulos ou use este link de manifesto:

```
https://github.com/brunocalado/claim-your-hero/releases/latest/download/module.json
```

Depois:

1. Ative o módulo no seu mundo.
2. Abra a lista e arraste seus Atores para ela.
3. Defina imagens, descrições e funções, se quiser.
4. Confira o resultado em **Pré-visualizar**.
5. Quando os jogadores se conectarem, a tela abre para quem não tem personagem.

## Relatos de bugs e pedidos de funcionalidades

https://github.com/brunocalado/claim-your-hero/issues

## Créditos e licença

Distribuído sob a [LICENSE](../LICENSE).

**Efeitos sonoros:**

- Som de passar o mouse — [Pixabay](https://pixabay.com/sound-effects/film-special-effects-minimalist-button-hover-sound-effect-399749/)
- Som de seleção — [Pixabay](https://pixabay.com/sound-effects/technology-bell1-445873/)
- Som de confirmação — [Pixabay](https://pixabay.com/sound-effects/musical-winbrass-39632/)
