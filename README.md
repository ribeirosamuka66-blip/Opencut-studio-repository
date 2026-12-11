# OpenCut Studio 0.2

Protótipo open-source de editor de vídeo com timeline multifaixa e exportação MP4 local via FFmpeg.wasm.

## Recursos desta versão
- Projetos iniciados com estilo artístico selecionável: Surrealismo (padrão), Dreamcore, Minimalismo e Pop Art.
- Algoritmo de recomendações pode ser ativado/desativado antes do projeto.
- Importação local de vídeos e áudios.
- Timeline multifaixa: duas faixas iniciais de vídeo e duas de áudio; permite criar faixas adicionais.
- Posicionamento de clipes arrastando-os horizontalmente e entre faixas compatíveis.
- Seleção de clipe, prévia, divisão no playhead, ajuste de posição e de intervalo da mídia, remoção.
- Exportação MP4 H.264/AAC com composição de camadas de vídeo e mixagem das faixas de áudio.
- Exportação e processamento acontecem no navegador do usuário, sem enviar mídias a um servidor da aplicação.
- Estrutura de projeto JSON.

## Executar
Use HTTPS ou um servidor local. Exemplo:
```bash
python -m http.server 8000
```
Abra `http://localhost:8000`.

## Exportação
Na primeira exportação, o navegador baixa FFmpeg.wasm e os arquivos WebAssembly do CDN oficial do pacote. Portanto, a primeira execução requer internet. Depois de carregado, a instância permanece em memória durante a sessão. Para distribuição offline real, inclua os arquivos FFmpeg no pacote e configure o carregamento local.

A exportação é exigente em RAM e CPU. Em telefones com 4 GB de RAM, comece com poucos clipes curtos e qualidade 720p. A exportação 1080p pode falhar em projetos grandes. Navegadores e hospedagens podem impor limites de memória ou exigir HTTPS e cabeçalhos de isolamento cross-origin para determinados builds de FFmpeg.wasm.

## Limitações conhecidas
- A prévia mostra o clipe selecionado, não uma composição em tempo real de todas as faixas.
- O motor de exportação compõe as camadas de vídeo por sobreposição, na ordem das faixas/clipes, e mistura as faixas de áudio independentes. O áudio embutido nos vídeos não é incluído automaticamente nesta versão.
- Não há ainda transições/filtros gráficos aplicados na renderização; as sugestões artísticas são catálogo de ideias.
- Projetos JSON guardam a estrutura e os tempos, não incorporam os arquivos de mídia. Reimporte os originais para reconstruir o projeto; o relink automático será desenvolvido depois.
- O suporte a codecs depende do FFmpeg.wasm e do navegador. Arquivos de entrada incompatíveis podem falhar.
- Esta versão é protótipo funcional, não substitui ainda um editor profissional completo.

## Licença
GNU GPL v3.0. Consulte `LICENSE`.
