## Serviços de Inteligência Artificial utilizados no projeto

O projeto utiliza a API Google Gemini como serviço de Inteligência Artificial, explorando três modalidades de entrada: texto, imagem e áudio. Cada modalidade utiliza uma abordagem diferente para interpretar as informações enviadas pelo usuário.

1. Processamento de Linguagem Natura

Utilizado na análise de relatos textuais de ocorrências de trânsito. O serviço interpreta as informações fornecidas pelo usuário, produzindo um resumo, identificando elementos importantes, possíveis riscos e sugestões de providências.

2. Visão Computacional

Utilizada na análise de imagens relacionadas a ocorrências de trânsito. A IA interpreta os elementos visuais presentes de imagens, descreve a situação observada e aponta possíveis riscos e limitações da análise.

3. Reconhecimento de Fala (Speech-to-Text)

Utilizado no processamento de arquivos de áudio. A IA interpreta o conteúdo falado, realiza a transcrição do áudio e organiza as informações relevantes para auxiliar na análise da ocorrência de trânsito.

Reaproveitamento da Sprint 2

Na Sprint 3, foi reaproveitada a integração com a API Google Gemini desenvolvida na Sprint 2. A estrutura de comunicação com o serviço foi mantida e adaptada para receber diferentes modalidades de entrada, além do texto.

Também aproveitamos conceitos e funcionalidades já desenvolvidos anteriormente, como o envio de requisições, o tratamento das respostas e o cálculo de métricas.

A Sprint 3 ampliou as possibilidades do nosso sistema inicial, passando de uma análise baseada apenas em texto para tirar dúvidas sobre o projeto para uma solução multimodal, capaz de receber relatos textuais, imagens e áudios.
## Configuração e Execução:

Para a utilização da aplicação Web, são necessários inicialmente o navegador atualizado e uma chave API do google gemini. Para configurar basta baixar o repositório para o computador, abrir o arquivo .html, abrir em uma IDE com o vscode e executar a aplicação por meio da extensão "Live Server" e aplicar sua chave API no campo indicado.

Utilização:<br>
a)Acesse a tela de análise de ocorrências
<br>
b)Escolha o tipo de entrada, seja texto, áudio ou imagem
<br>
c)Marque a opção de consentimento para o envio de dados para API
<br>
d)Clique em Analisar

## Uso de Inteligência Artificial de forma auxíliar:

Função Base64: auxílio na compreensão e implementação da conversão de arquivos de imagem e áudio para Base64.
Contexto do Gemini: apoio no aprimoramento e organização das instruções/contexto enviadas à API, definindo como a I.A deveria analisar e devolver uma resposta.
CSS e interface visual: Utilizamos para criar a parte estética e pra organização dos elementos.

##INTEGRANTES:

-Breno Nascimento e Samuel Duarte
