# Changelog

Formato baseado no [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versões no [versionamento semântico](https://semver.org/lang/pt-BR/): release com recurso novo sobe o número do meio (`v1.1.0`), release só com correções sobe o último (`v1.0.1`). A tag e `version` no `pyproject.toml` mudam juntas. A versão 1.0.0 sai quando a primeira estrela for aceita no VSX.

## [Não lançado]

Primeira versão da ferramenta: o pipeline, o app de revisão, as fichas do VSX e o site.

### Adicionado

- Pipeline das fases 1 a 7: teste de aceite, seleção de alvos no TIC, download das curvas do TESS, detecção de sinal (Lomb-Scargle e BLS), cruzamento com catálogos de variáveis e com o VSX, checagem de contaminação e triagem com mapa por pixel.
- Varredura automática do plano da Via Láctea, campo a campo (`--proximo`).
- App Streamlit de revisão, com fila, descarte automático, guia e treino.
- Fase 8: fichas do VSX com conferências automáticas (blend, O-C por setor, par e ímpar, tipo provável) e assistente de envio tela por tela, com carta de identificação.
- Demo online só com o treino.
- Site de documentação, iniciadores de clique duplo para Windows, macOS e Linux, e CI dos testes.
