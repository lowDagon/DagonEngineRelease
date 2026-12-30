# DagonEngine

A DagonEngine é uma engine de jogos em Rust para computador, celular e web. A cena de teste **Observatório** está em validação no Windows com Vulkan e ray tracing por hardware. O backend oficial WebGPU está planejado. Celulares e navegadores ainda precisam de validação.

No Observatório, você pode movimentar a câmera em torno dos anéis e alternar efeitos como bloom, sombras, névoa, vidro e antialiasing em tempo real. Se a imagem mudar só em certo ângulo, registre também a distância e a direção da câmera.

Este é o canal público de relatos. O código e os arquivos da engine ficam fora deste repositório.

**[Abrir uma issue](https://github.com/lowDagon/DagonEngineRelease/issues/new)** · [Consultar relatos existentes](https://github.com/lowDagon/DagonEngineRelease/issues)

Abra uma issue por problema. Se algo piscar ou sumir durante o movimento da câmera, tente incluir os quadros anteriores e posteriores à falha. Remova informações pessoais de imagens e registros.

```text
Versão da engine ou da demonstração:
Modelo do dispositivo e versão do sistema:
CPU, GPU e driver de vídeo, se souber:
Resolução da tela, resolução de renderização e frequência em Hz:
Configuração de qualidade e recursos ativos:
Como reproduzir, incluindo posição e movimento da câmera:
Resultado esperado:
Resultado observado e frequência:
Tempo por quadro em ms ou FPS, se medido:
Evidências (capturas, vídeo curto ou trecho do log):
```

Em celular ou notebook, informe se a economia de energia estava ligada, se o aparelho estava carregando e se o problema só começou após o aquecimento. Em versões web, inclua o navegador e a versão.

---

## English

DagonEngine is a Rust game engine in development. It targets desktop, mobile and the web. The current test scene, **Observatório**, runs on Windows with Vulkan and hardware ray tracing. The official WebGPU backend is planned. Mobile and web support have yet to be validated.

In Observatório, you can move the camera around the rings and toggle bloom, shadows, fog, glass and antialiasing in real time. If an issue only appears at a particular angle, include the camera distance and direction in your report.

This repository is the public issue tracker. It contains no engine source code or downloads.

**[Report an issue](https://github.com/lowDagon/DagonEngineRelease/issues/new)** · [Search existing reports](https://github.com/lowDagon/DagonEngineRelease/issues)

## Report a bug or performance problem

Please use one issue per problem. A short recording is especially useful for flicker or objects that disappear when the camera moves. If you can, show the frames immediately before and after the problem. Remove personal information from screenshots and logs.

```text
Build or version:
Device model and OS version:
CPU, GPU and graphics driver, if known:
Display resolution, render resolution and refresh rate:
Quality settings and enabled features:
Steps to reproduce, including camera position and movement:
Expected result:
Actual result and frequency:
Frame time in ms or FPS, if measured:
Evidence (screenshots, short clip or relevant logs):
```

On a phone or laptop, mention power saving, charging and whether the issue starts after the device warms up. For web builds, include the browser and version.
