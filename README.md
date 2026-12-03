# Uma ficha para publicar fotos de imprensa com crédito e contexto

Quem recebe uma fotografia de divulgação precisa conseguir responder quatro perguntas antes de publicar: o que a imagem mostra, como atribuir o crédito, para que usos ela foi liberada e qual versão deve ir ao ar. Quando essas respostas ficam espalhadas entre o nome do arquivo, a mensagem de envio e uma planilha separada, uma atualização simples pode deixar informações divergentes.

A [ficha de exemplo em CSV](ficha-exemplo.csv) reúne essas decisões em uma linha por versão. Baixe o arquivo, importe em UTF-8 com a vírgula como delimitador e substitua os dados fictícios pelos da pauta. Mantenha o identificador quando corrigir uma ficha da mesma imagem. Dê outro identificador se trocar a fotografia por uma tomada diferente.

## Legenda, crédito e texto alternativo

- **Legenda:** explique quem ou o que aparece, onde e quando, se esses elementos estiverem confirmados e forem relevantes para a pauta. A legenda ajuda o leitor a entender a relação da imagem com a notícia.
- **Crédito:** registre a atribuição na grafia combinada com o responsável pela imagem. Use o campo de uso autorizado para anotar separadamente as condições que a equipe verificou. Um crédito correto, por si só, não esclarece em quais canais a foto pode ser publicada.
- **Texto alternativo:** descreva a informação visual que importa naquele contexto. Na oficina fictícia do CSV, a legenda identifica a atividade. A descrição informa que uma pessoa aponta um trajeto no mapa. Se a foto tiver outra função na página, a equipe que publica pode adaptar o texto ao novo contexto, conforme o [guia de imagens da W3C](https://www.w3.org/WAI/tutorials/images/).

## Como registrar uma correção

Se a data na legenda estiver errada, duplique a linha, aumente a versão e marque a anterior como substituída. No campo de observação, diga qual informação mudou. Distribua a linha atual junto com o arquivo correspondente. Se a imprensa já tiver recebido a versão anterior, indique explicitamente o que deve ser corrigido e permita que a redação encontre o arquivo e a legenda atuais sem depender de uma nova troca de mensagens.

Quando a equipe exportar ou redimensionar uma foto, vale reabrir o arquivo final e verificar se os metadados de descrição e crédito que ela esperava manter continuam presentes. O [padrão de metadados fotográficos do IPTC](https://iptc.org/standards/photo-metadata/iptc-standard/) descreve campos para essas informações. A ficha viaja junto com o material e dá à redação um lugar para conferir o contexto mesmo quando o arquivo exportado não exibe os mesmos campos.

A ficha foi preparada pela Homem Urbano, que mantém o Mailing Jornalístico em [https://mailingjornalistico.com.br/](https://mailingjornalistico.com.br/). Para preparar as imagens que acompanham um release, veja também o [guia do Mailing sobre como enviar fotos com crédito para imprensa](https://mailingjornalistico.com.br/blog/como-enviar-foto-com-credito-para-imprensa/).
