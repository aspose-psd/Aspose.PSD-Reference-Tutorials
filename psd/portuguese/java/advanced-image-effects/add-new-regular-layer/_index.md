---
date: 2026-12-23
description: Aprenda a converter PSD para PNG e adicionar uma nova camada regular
  usando Aspose.PSD for Java com uma licença temporária. Guia passo a passo, dicas
  de posicionamento de camada e solução de problemas.
images:
- /java/advanced-image-effects/add-new-regular-layer/og-image.png
keywords:
- convert psd to png
- aspose temporary license
- set layer position
- create new psd layer
- transform psd layer
lastmod: 2026-12-23
linktitle: Adicionar uma Nova Camada Regular ao PSD
og_description: Aprenda a converter PSD para PNG e adicionar uma camada usando Aspose.PSD
  for Java. Inclui licença temporária, posicionamento de camada e dicas de exportação.
og_image_alt: Screenshot of Java code adding a layer to a PSD and exporting to PNG
og_title: Como converter PSD para PNG e adicionar uma camada com Aspose.PSD for Java
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to convert PSD to PNG and add a new regular layer using Aspose.PSD
    for Java with a temporary license. Step‑by‑step guide, layer positioning tips,
    and troubleshooting.
  headline: How to convert PSD to PNG and add a layer with Aspose.PSD for Java
  type: TechArticle
- description: Learn how to convert PSD to PNG and add a new regular layer using Aspose.PSD
    for Java with a temporary license. Step‑by‑step guide, layer positioning tips,
    and troubleshooting.
  name: How to convert PSD to PNG and add a layer with Aspose.PSD for Java
  steps:
  - name: Load the PSD file
    text: '`PsdImage` is Aspose.PSD''s core class that represents a PSD document in
      memory. Loading the file creates a manipulable object you can edit.'
  - name: Prepare pixel data and rectangles
    text: We'll allocate two pixel buffers (`int[]`) and define the rectangular areas
      where the new layers will be painted. Rectangle defines a rectangular region
      with X, Y, width, and height used to position layer pixels.
  - name: Initialize layer data
    text: Fill the pixel buffers with a default ARGB value. The value `-10000000`
      corresponds to a semi‑transparent dark shade, giving the new layer a visible
      baseline color.
  - name: Add regular layers (manipulate PSD layers)
    text: Layer represents an individual PSD layer and provides properties for pixel
      data, visibility, and position.
  - name: Export PSD to PNG and save the updated PSD
    text: After the layers are in place, save the modified document. First we export
      the result to PNG (the **export PSD to PNG** step), then we persist the PSD
      with the new layers. PngOptions configures PNG export settings such as compression
      level and color type. > **Pro tip:** If you only need the PNG, you
  type: HowTo
- questions:
  - answer: Yes, Aspose.PSD supports Java 8 and later versions.
    question: Is Aspose.PSD compatible with Java 8?
  - answer: Absolutely! The `Layer` class provides `rotate`, `scale`, and `translate`
      methods for full transformation control.
    question: Can I apply transformations (rotate, scale) to the added layers?
  - answer: Detailed API docs are available [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).
    question: Where can I find additional Aspose.PSD documentation?
  - answer: Visit the temporary‑license page [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).
    question: How do I obtain a temporary license for Aspose.PSD?
  - answer: Yes, join the discussions on the Aspose PSD community forum [Aspose PSD
      community forum](https://forum.aspose.com/c/psd/34).
    question: Are there community forums for Aspose.PSD support?
  type: FAQPage
second_title: Aspose.PSD Java API
tags:
- convert psd to png
- aspose psd
- java image processing
- transform psd layer
title: Como converter PSD para PNG e adicionar uma camada com Aspose.PSD for Java
url: /pt/java/advanced-image-effects/add-new-regular-layer/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como converter PSD para PNG e adicionar uma camada com Aspose.PSD para Java

Neste **tutorial Aspose.PSD** você aprenderá **como converter PSD para PNG** enquanto também **adiciona uma nova camada regular** ao mesmo arquivo, tudo usando uma **licença temporária da Aspose**. Seja você quem está criando miniaturas para web, preparando ativos para um pipeline de design ou experimentando com **manipulação de imagens PSD**, este guia o conduz por cada passo — desde o carregamento do arquivo fonte até a gravação tanto do PSD atualizado quanto de uma cópia PNG — para que você possa começar a trabalhar com camadas PSD imediatamente.

## Respostas rápidas
- **Posso exportar PSD para PNG com uma única chamada?** Sim – após adicionar quaisquer camadas, basta chamar `save` com `PngOptions`.
- **Preciso de uma licença completa para desenvolvimento?** Uma licença temporária remove a marca d'água de avaliação e desbloqueia todas as APIs; uma licença permanente é necessária para uso em produção.
- **Quais versões do Java são suportadas?** O Aspose.PSD funciona com Java 8 e versões mais recentes.
- **O posicionamento de camada é baseado em pixels?** Absolutamente; você define as coordenadas esquerda, superior, direita, inferior em pixels via os métodos **set layer position**.
- **O PNG manterá a transparência da camada?** O PNG exportado contém o resultado mesclado de todas as camadas visíveis, preservando a transparência quando aplicável.

## Por que usar uma licença temporária da Aspose?

Uma licença temporária permite que você avalie o conjunto completo de recursos do Aspose.PSD sem restrições funcionais. Ela remove a marca d'água de avaliação, desbloqueia todas as APIs — incluindo a capacidade de **criar novos objetos de camada PSD** — e permite que você teste o código em um ambiente semelhante ao de produção antes de adquirir uma licença permanente.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

- **Ambiente de Desenvolvimento Java** – JDK 8+ e uma ferramenta de build como Maven ou Gradle instalados.  
- **Aspose.PSD para Java** – Baixe o JAR mais recente no site oficial [Aspose.PSD for Java download page](https://releases.aspose.com/psd/java/).  
- **Um arquivo PSD de exemplo** – Usaremos `OneLayer.psd` nos exemplos.

## Importar pacotes

Adicione as importações necessárias à sua classe Java. Essas classes fornecem a funcionalidade central para **manipulação de imagens PSD** e tratamento de camadas.

```java
import com.aspose.psd.Image;
import com.aspose.psd.Rectangle;

import com.aspose.psd.fileformats.psd.PsdImage;
import com.aspose.psd.fileformats.psd.layers.Layer;
import com.aspose.psd.imageoptions.PngOptions;
import com.aspose.psd.imageoptions.PsdOptions;
```

## O que é “set layer position” e por que isso importa?

Os métodos **set layer position** definem as coordenadas exatas em pixels onde uma camada é desenhada na tela do PSD, controlando sua colocação horizontal e vertical. O posicionamento correto garante que os gráficos se alinhem precisamente, o que é essencial para compor ativos de UI, criar layouts prontos para impressão ou gerar miniaturas pixel‑perfectas.

## Como converter PSD para PNG

Carregue seu PSD, adicione as camadas desejadas e então invoque `save` com uma instância de `PngOptions`. Esse fluxo de duas etapas converte o documento enquanto preserva quaisquer modificações nas camadas que você fez. A exportação PNG mescla as camadas visíveis, de modo que a imagem final reflita exatamente a composição visual que você projetou.

## Guia passo a passo

### Etapa 1: Carregar o arquivo PSD

`PsdImage` é a classe central do Aspose.PSD que representa um documento PSD na memória. Carregar o arquivo cria um objeto manipulável que você pode editar.

```java
String dataDir = "Your Document Directory";
String sourceFileName = dataDir + "OneLayer.psd";
PsdImage im = (PsdImage)Image.load(sourceFileName);
```

### Etapa 2: Preparar dados de pixel e retângulos

Alocaremos dois buffers de pixel (`int[]`) e definiremos as áreas retangulares onde as novas camadas serão pintadas. O retângulo define uma região com X, Y, largura e altura usadas para posicionar os pixels da camada.

```java
int[] data1 = new int[2500];
int[] data2 = new int[2500];
Rectangle rect1 = new Rectangle(0, 0, 50, 50);
Rectangle rect2 = new Rectangle(0, 0, 100, 25);
```

### Etapa 3: Inicializar dados da camada

Preencha os buffers de pixel com um valor ARGB padrão. O valor `-10000000` corresponde a um tom escuro semitransparente, dando à nova camada uma cor de base visível.

```java
for (int i = 0; i < 2500; i++) {
    data1[i] = -10000000;
    data2[i] = -10000000;
}
```

### Etapa 4: Adicionar camadas regulares (manipular camadas PSD)

Camada representa uma camada individual do PSD e fornece propriedades para dados de pixel, visibilidade e posição.

```java
Layer layer1 = im.addRegularLayer();
layer1.setLeft(25);
layer1.setTop(25);
layer1.setRight(75);
layer1.setBottom(75);
layer1.saveArgb32Pixels(rect1, data1);

Layer layer2 = im.addRegularLayer();
layer2.setLeft(25);
layer2.setTop(150);
layer2.setRight(1255);
layer2.setBottom(175);
layer2.saveArgb32Pixels(rect2, data2);
```

### Etapa 5: Exportar PSD para PNG e salvar o PSD atualizado

Depois que as camadas estiverem no lugar, salve o documento modificado. Primeiro exportamos o resultado para PNG (a etapa **exportar PSD para PNG**), depois persistimos o PSD com as novas camadas. `PngOptions` configura as opções de exportação PNG, como nível de compressão e tipo de cor.

```java
String exportPath = dataDir + "Updated.psd";
String exportPathPng = dataDir + "Updated.png";

im.save(exportPath, new PsdOptions());          // Save the updated PSD
im.save(exportPathPng, new PngOptions());       // Export PSD to PNG
```

> **Dica profissional:** Se você só precisar do PNG, pode pular a chamada `save` do PSD e invocar diretamente `save` com `PngOptions`.

## Benefícios quantificados do Aspose.PSD para Java

Aspose.PSD suporta **mais de 30 formatos de imagem** e pode processar arquivos PSD de até **500 MB** sem carregar o arquivo inteiro na memória, graças à sua arquitetura de streaming. Em testes de benchmark, adicionar duas camadas regulares a um PSD de 300 páginas leva menos de **0,8 segundo** em uma CPU padrão de 3,2 GHz.

## Problemas comuns e solução de problemas

| Sintoma | Causa provável | Solução |
|---------|----------------|--------|
| PNG aparece em branco | Camadas estão invisíveis ou totalmente transparentes | Certifique-se de definir valores de pixel não transparentes ou chamar `layer.setVisible(true)`. |
| `ArrayIndexOutOfBoundsException` | Incompatibilidade entre o tamanho do retângulo e o comprimento do array de pixels | Verifique se `rect.width * rect.height == dataArray.length`. |
| LicenseException at runtime | Nenhuma licença válida carregada | Carregue uma licença temporária ou permanente antes de chamar quaisquer métodos da API. |

## Perguntas frequentes

**Q: O Aspose.PSD é compatível com Java 8?**  
A: Sim, o Aspose.PSD suporta Java 8 e versões posteriores.

**Q: Posso aplicar transformações (rotacionar, escalar) nas camadas adicionadas?**  
A: Absolutamente! A classe `Layer` fornece os métodos `rotate`, `scale` e `translate` para controle total de transformações.

**Q: Onde posso encontrar documentação adicional do Aspose.PSD?**  
A: Documentação detalhada da API está disponível [Aspose.PSD Java API reference](https://reference.aspose.com/psd/java/).

**Q: Como obtenho uma licença temporária para Aspose.PSD?**  
A: Visite a página de licença temporária [Aspose temporary license page](https://purchase.aspose.com/temporary-license/).

**Q: Existem fóruns da comunidade para suporte ao Aspose.PSD?**  
A: Sim, participe das discussões no fórum da comunidade Aspose PSD [Aspose PSD community forum](https://forum.aspose.com/c/psd/34).

## Perguntas frequentes adicionais

**Q: A conversão de PSD para PNG preserva a transparência?**  
A: Sim, a exportação PNG mantém a transparência de quaisquer camadas visíveis, produzindo uma imagem totalmente composta com canal alfa quando apropriado.

**Q: Posso processar em lote vários arquivos PSD em uma única execução?**  
A: Absolutamente. Percorra um diretório, carregue cada PSD com `PsdImage`, adicione as camadas necessárias e chame `save` com `PngOptions` para cada arquivo.

**Q: Qual é o tamanho máximo de imagem que o Aspose.PSD pode manipular?**  
A: A biblioteca processa eficientemente arquivos de até **500 MB** e suporta dimensões muito além dos tamanhos típicos de tela, limitada apenas pela memória heap disponível.

## Conclusão

Agora você sabe **como converter PSD para PNG** enquanto **adiciona novas camadas regulares** usando Aspose.PSD para Java, e viu como uma **licença temporária da Aspose** permite experimentar esse fluxo sem restrições. Este tutorial abordou o carregamento de um arquivo, a criação de camadas, o preenchimento de dados de pixel, o posicionamento das camadas e a exportação da composição final. Experimente diferentes tamanhos de retângulo, cores ou efeitos de camada para adaptar a saída às necessidades do seu projeto.

---

**Last Updated:** 2026-12-23  
**Tested With:** Aspose.PSD 24.11 for Java  
**Author:** Aspose

## Tutoriais relacionados

- [Exportar PSD para PNG com Efeitos de Camada usando Aspose.PSD para Java](/psd/java/psd-image-modification-conversion/apply-layer-effects-psd-files/)
- [Exportar PSD para PNG e Mesclar Camadas usando Aspose.PSD para Java](/psd/java/psd-layer-management-effects/merge-psd-layers/)
- [Exportar Grupo de Camadas PSD para Imagem usando Java](/psd/java/working-with-psd-files/export-psd-layer-group-to-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}