---
date: 2026-12-06
description: Aprenda como inverter a imagem e converter PSD para JPEG usando Aspose.PSD
  para Java. Este guia passo a passo também mostra como girar camadas PSD sem o Photoshop.
keywords:
- how to flip image
- how to rotate psd
- flip image java
- rotate psd layer
- rotate image no photoshop
lastmod: 2026-12-06
linktitle: Rotacionar Imagem 270 Graus
og_description: Aprenda como inverter a imagem e converter PSD para JPEG usando Aspose.PSD
  para Java. Este guia passo a passo também mostra como girar camadas PSD sem o Photoshop.
og_image_alt: Developer guide showing how to flip image and convert PSD to JPEG with
  Aspose.PSD for Java
og_title: Como inverter a imagem e converter PSD para JPEG usando Aspose.PSD
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to flip image and convert PSD to JPEG using Aspose.PSD for
    Java. This step‑by‑step guide also shows how to rotate PSD layers without Photoshop.
  headline: How to flip image and convert PSD to JPEG using Aspose.PSD
  type: TechArticle
- description: Learn how to flip image and convert PSD to JPEG using Aspose.PSD for
    Java. This step‑by‑step guide also shows how to rotate PSD layers without Photoshop.
  name: How to flip image and convert PSD to JPEG using Aspose.PSD
  steps:
  - name: Load the PSD file
    text: '`Image` is Aspose.PSD''s core class that represents a single PSD document
      in memory. Instantiating it reads only the header information, keeping memory
      usage low.'
  - name: Rotate the image 270 degrees
    text: '`rotateFlip` performs the specified rotation and optional flip on the image.
      `RotateFlipType.Rotate270FlipNone` rotates the canvas 270 degrees clockwise
      while leaving the image orientation unchanged. > **Pro tip:** If you also need
      to flip the image horizontally or vertically, choose a different `Ro'
  - name: Convert PSD to JPEG and save
    text: '`JpegOptions` defines JPEG‑specific parameters such as compression quality.
      The `save` method writes the transformed image to disk in the desired format.
      The file `RotatedImage_out.jpg` now contains the original PSD content rotated
      270 degrees and saved as a JPEG.'
  type: HowTo
- questions:
  - answer: Yes, Aspose.PSD supports PSD, JPEG, PNG, BMP, GIF, TIFF, and many other
      raster formats.
    question: Is Aspose.PSD compatible with different image formats?
  - answer: Absolutely! While `RotateFlipType` provides common angles, you can chain
      multiple calls or use transformation matrices for arbitrary angles.
    question: Can I apply custom rotations, not just predefined flips?
  - answer: Replace `JpegOptions` with `PngOptions` (or the appropriate options class)
      in the `save` method.
    question: How do I convert the rotated PSD to another format, such as PNG?
  - answer: For community help, visit the [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34).
      You can also browse discussions on the Aspose.PSD Forum for more examples.
    question: Where can I find additional support or assistance?
  - answer: Yes, you can explore Aspose.PSD with a [free trial](https://releases.aspose.com/).
    question: Is there a free trial available?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- image rotation Java
- Aspose.PSD
- PSD to JPEG conversion
- flip image tutorial
title: Como inverter a imagem e converter PSD para JPEG usando Aspose.PSD
url: /pt/java/advanced-image-manipulation/rotate-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como inverter a imagem e converter PSD para JPEG usando Aspose.PSD

## Introdução

Neste **tutorial de processamento de imagens Java**, você aprenderá como **inverter a imagem** ao converter um arquivo PSD para JPEG e girar a tela 270 graus. Seja construindo um pipeline de processamento em lote, um editor baseado na web ou um utilitário de desktop, a biblioteca permite manipular camadas PSD sem Photoshop. Você também verá como **girar camadas PSD** e executar uma operação **flip image Java** em uma única chamada.

## Respostas rápidas
- **Qual biblioteca lida com a rotação?** Aspose.PSD for Java  
- **Qual ângulo de rotação o exemplo usa?** 270 graus  
- **Posso também inverter a imagem?** Sim – use as opções `RotateFlipType` como `Rotate90FlipX`  
- **Como salvo o resultado?** No exemplo salvamos como JPEG usando `JpegOptions`  
- **Preciso de licença para produção?** Uma licença válida do Aspose.PSD é necessária para uso comercial  
- **Teste gratuito:** [Teste gratuito](https://releases.aspose.com/)  

## O que é “girar imagem 270 graus”?

Girar uma imagem 270 graus significa virar a foto três quartos de um círculo completo no sentido horário (ou 90 graus no sentido anti‑horário). Essa orientação costuma restaurar o layout de retrato original após transformações anteriores, e é comumente usada quando as imagens foram capturadas no modo paisagem, mas precisam ser exibidas em retrato. O resultado é uma visualização corretamente orientada sem perda de qualidade.

## Por que usar Aspose.PSD para esta tarefa?

Aspose.PSD suporta **mais de 50 formatos de entrada e saída** — incluindo PSD, JPEG, PNG, BMP, GIF e TIFF — e pode processar arquivos de até **2 GB** sem carregar o documento inteiro na memória. A API funciona em qualquer runtime Java (JDK 8+), não requer instalação nativa do Photoshop e fornece uma única chamada `rotateFlip` que lida com rotação e inversão em um único passo.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

- Biblioteca **Aspose.PSD for Java** instalada. Você pode baixá‑la e ver a **referência completa da API** [full API reference](https://reference.aspose.com/psd/java/).  
- Um ambiente de desenvolvimento Java (JDK 8 ou superior).  
- Um arquivo PSD de exemplo que você deseja girar. Atualize a variável `sourceFile` no código com o caminho correto para o seu arquivo.  

## Importar pacotes

As classes `Image`, `RotateFlipType` e `JpegOptions` são necessárias para carregar, transformar e salvar o arquivo.  

`Image` é a classe principal que representa um documento PSD na memória.  
`RotateFlipType` enumera as operações de rotação e inversão suportadas.  
`JpegOptions` configura as opções de saída JPEG, como qualidade.  

```java
import com.aspose.psd.Image;
import com.aspose.psd.RotateFlipType;

import com.aspose.psd.imageoptions.JpegOptions;
```

## Como converter PSD para JPEG após girar?

Carregue o PSD de origem, aplique uma rotação de 270 graus e salve‑o imediatamente como JPEG. Esse fluxo de três etapas é executado em menos de um segundo para imagens típicas de 10 MP em uma CPU moderna, tornando‑o ideal para trabalhos em lote de alta taxa de transferência. Ao processar apenas os dados de imagem necessários, o consumo de memória permanece baixo, e o JPEG resultante mantém a fidelidade visual enquanto reduz o tamanho do arquivo.

### Etapa 1: Carregar o arquivo PSD

`Image` é a classe principal do Aspose.PSD que representa um único documento PSD na memória. Instanciá‑la lê apenas as informações do cabeçalho, mantendo o uso de memória baixo.

```java
String dataDir = "Your Document Directory";
String sourceFile = dataDir + "sample.psd";
Image image = Image.load(sourceFile);
```

### Etapa 2: Girar a imagem 270 graus

`rotateFlip` executa a rotação especificada e a inversão opcional na imagem. `RotateFlipType.Rotate270FlipNone` gira a tela 270 graus no sentido horário, mantendo a orientação da imagem inalterada.

```java
image.rotateFlip(RotateFlipType.Rotate270FlipNone);
```

> **Dica profissional:** Se você também precisar inverter a imagem horizontalmente ou verticalmente, escolha um `RotateFlipType` diferente, como `Rotate90FlipX` ou `Rotate180FlipY`.

### Etapa 3: Converter PSD para JPEG e salvar

`JpegOptions` define parâmetros específicos do JPEG, como qualidade de compressão. O método `save` grava a imagem transformada no disco no formato desejado.

```java
String destName = dataDir + "RotatedImage_out.jpg";
image.save(destName, new JpegOptions());
```

O arquivo `RotatedImage_out.jpg` agora contém o conteúdo original do PSD girado 270 graus e salvo como JPEG.

## Por que isso importa para desenvolvedores

Ser capaz de **inverter a imagem** e **girar camadas PSD** programaticamente elimina a necessidade de licenças caras de software desktop e permite pipelines totalmente automatizados. Aspose.PSD processa documentos com centenas de páginas em menos de 2 segundos em um servidor típico, e seu design eficiente em memória permite executar milhares de conversões em paralelo sem causar pressão de GC.

## Problemas comuns e soluções

| Problema | Solução |
|----------|----------|
| **A imagem aparece de cabeça para baixo** | Verifique se você usou `Rotate270FlipNone`. Para uma rotação de 90 graus no sentido horário, use `Rotate90FlipNone`. |
| **O arquivo de saída está corrompido** | Certifique‑se de que a pasta de destino existe e que você tem permissões de gravação. |
| **Exceção de licença** | Instale uma licença temporária ou permanente do Aspose.PSD antes de carregar a imagem em produção. |

## Perguntas frequentes

**Q: O Aspose.PSD é compatível com diferentes formatos de imagem?**  
A: Sim, o Aspose.PSD suporta PSD, JPEG, PNG, BMP, GIF, TIFF e muitos outros formatos raster.

**Q: Posso aplicar rotações personalizadas, não apenas inversões predefinidas?**  
A: Absolutamente! Embora `RotateFlipType` forneça ângulos comuns, você pode encadear várias chamadas ou usar matrizes de transformação para ângulos arbitrários.

**Q: Como converto o PSD girado para outro formato, como PNG?**  
A: Substitua `JpegOptions` por `PngOptions` (ou a classe de opções apropriada) no método `save`.

**Q: Onde posso encontrar suporte ou assistência adicional?**  
A: Para ajuda da comunidade, visite o [Aspose.PSD Forum](https://forum.aspose.com/c/psd/34). Você também pode navegar nas discussões no Aspose.PSD Forum para mais exemplos.

**Q: Existe um teste gratuito disponível?**  
A: Sim, você pode explorar o Aspose.PSD com um [teste gratuito](https://releases.aspose.com/).

**Q: Como obtenho uma licença temporária?**  
A: Se você precisar de uma licença temporária, pode obter uma através da página de **licença temporária**: [licença temporária](https://purchase.aspose.com/temporary-license/).

---

**Última atualização:** 2026-12-06  
**Testado com:** Aspose.PSD for Java 24.12  
**Autor:** Aspose  

## Tutoriais relacionados

- [Converter PSD para formatos de imagem raster com Aspose.PSD para Java](/psd/java/advanced-techniques/convert-psd-to-raster-formats/)
- [Converter PSD para PNG e girar camadas em arquivos PSD usando Java](/psd/java/advanced-psd-layer-features-effects/rotate-layers-psd-files/)
- [Como girar imagem em Java com Aspose.PSD](/psd/java/advanced-image-manipulation/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}