# Montador de Acordes

Página para montar diagramas de acordes de violão e guitarra direto no braço do instrumento, clicando nas casas. O desenho é feito em SVG e pode ser salvo numa lista de acordes logo abaixo do editor.

É um único arquivo HTML, com CSS e JavaScript puros: não tem dependências, build nem servidor.

## Como usar

Abra o `montador-de-acordes` no navegador (https://alexandresantosgomes.github.io/montador-de-acordes).

## Funcionalidades

### Braço do instrumento

- **Adicionar nota:** clique em uma casa vazia para colocar uma nota com o dedo 1.
- **Trocar o dedo:** clique na nota para passar pelos dedos 1, 2, 3 e 4. Um clique a mais remove a nota.
- **Pestana:** quando há 3 notas ou mais na mesma casa, cobrindo pelo menos 3 cordas, elas viram uma pestana. Clique na pestana para trocar o dedo (1 a 4). Depois do dedo 4, a pestana se desfaz e as notas voltam a aparecer separadas.
- **Marcas das cordas:** clique na marca abaixo de cada corda para alternar entre corda solta (círculo vazado), abafada (×) e ponto preenchido.

### Controles

| Controle | O que faz |
|---|---|
| Nome do acorde | Título exibido acima do diagrama (até 12 caracteres). |
| Casa inicial | Primeira casa exibida (1 a 20). Na casa 1 aparece a barra do capotraste; nas demais, o número da casa aparece ao lado do braço. As notas acompanham a mudança e mantêm o desenho do acorde. |
| Casas exibidas | Quantidade de casas no diagrama (4 a 7). |
| Altura do desenho | Altura do braço no diagrama. |
| Numeração dos dedos | Mostra ou esconde o número do dedo dentro das notas. |
| Limpar acorde | Remove todas as notas e volta todas as cordas para soltas. |
| Salvar | Copia o diagrama atual para a lista de acordes salvos. |

### Acordes salvos

- Os acordes salvos aparecem 5 por linha, numa área mais larga que o editor.
- O botão de lixeira no canto superior direito de cada acorde remove o acorde da lista. Quando a lista fica vazia, a seção some.
- A lista fica só na página aberta: ao recarregar ou fechar, os acordes salvos se perdem.

### Telas pequenas

Em telas de até 650px, os controles ficam abaixo do diagrama e os acordes salvos se ajustam à largura disponível.

## Tecnologias

- HTML, CSS e JavaScript puros
- SVG para o desenho do acorde
- Fonte [Poppins](https://fonts.google.com/specimen/Poppins), carregada do Google Fonts (sem internet, a página usa a fonte sem serifa padrão do sistema)
