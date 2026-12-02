# NEXUS VIDEO AI — MVP

## O que funciona nesta primeira versão
- Cadastro do link e preenchimento manual das informações do produto.
- Geração de roteiro por modelos de copy pré-definidos.
- Sugestão de cenas para quatro estilos.
- Narração usando a voz disponível no navegador (Speech Synthesis).
- Upload de fotos do produto.
- Exportação de vídeo vertical WebM pelo navegador.
- Estrutura PWA: pode ser instalada quando publicada em hospedagem HTTPS.

## Limitações importantes
- A leitura automática de qualquer link não é garantida: lojas podem bloquear robôs, exigir login ou carregar dados via scripts. Por isso há preenchimento manual.
- O vídeo exportado nesta versão é um vídeo gráfico com texto e foto(s), não uma filmagem realista gerada por IA.
- O áudio de narração do navegador é reproduzido separadamente; ainda não é incorporado ao arquivo de vídeo exportado.
- A exportação é WebM, não MP4.
- Não há servidor, banco de dados ou conta de usuário. Os dados ficam no navegador enquanto a página está aberta.
- Imagens, marcas, avaliações e alegações devem ser usadas apenas com autorização e conferidas antes de publicar.

## Como testar no computador
Abra `index.html` no Chrome ou Edge. Para recursos PWA e instalação, publique os arquivos em um endereço HTTPS.

## Como publicar gratuitamente
1. Crie uma conta no GitHub.
2. Crie um repositório público chamado `nexus-video-ai`.
3. Envie todos os arquivos desta pasta para a raiz do repositório.
4. Em Settings > Pages, escolha Deploy from a branch, selecione `main` e `/root`.
5. Abra o endereço HTTPS gerado.
6. No celular, abra no Chrome/Android e escolha Instalar app ou Adicionar à tela inicial. No iPhone, abra no Safari, toque em Compartilhar e depois Adicionar à Tela de Início.

Hospedagens gratuitas podem mudar seus limites e condições.
