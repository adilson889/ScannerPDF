
<p align="center">
  <img src="img/IMG_20261215_222302.jpg" alt="ScannerPDF" width="300">
</p>


# ScannerPDF

App Android que transforma fotos de documentos em PDF: deteta a folha, endireita e limpa a imagem com um motor em C++, e junta as páginas num só PDF pronto a partilhar.

## Funcionalidades

- **Deteção automática da folha**, com os cantos ajustáveis à mão.
- **Endireitar e limpar** a imagem (correção de perspetiva) num motor nativo em C++.
- **Três modos**: Cor, Cinzento e Preto e Branco.
- **Rodar** a foto antes de escanear.
- **Várias páginas num só PDF**: cada página guardada é acrescentada ao PDF ativo.
- **Os meus PDFs**: gaveta com miniaturas, para abrir, partilhar, renomear, apagar ou continuar a adicionar páginas.
- **Fotos da galeria ou da câmara.**
- **Atualizações dentro da app**: avisa quando há versão nova e mostra as novidades em Markdown (com imagens) antes de abrir o descarregamento no navegador.
- Interface borda a borda, com os ícones desenhados em código (sem imagens).

## Como se usa

1. Escolhe uma foto da galeria ou tira uma com a câmara.
2. A folha é detetada. Ajusta os cantos se for preciso (ou toca em **Detetar**).
3. Escolhe o modo (**Cor**, **Cinzento** ou **P&B**) e toca em **Escanear**.
4. Toca em **Guardar** para acrescentar a página ao PDF.
5. Abre o menu (☰) para ver, partilhar ou gerir os teus PDFs.

## Estrutura do projeto

```
main/
├── AndroidManifest.xml
├── cpp/native-lib.cpp                 # motor de deteção e limpeza (C++)
├── java/com/adilson889/scannerpdf/
│   ├── MainActivity.java              # ecrã principal e gaveta de PDFs
│   ├── CropView.java                  # vista dos cantos ajustáveis
│   ├── Scanner.java                   # ponte para o motor nativo
│   ├── PdfWriter.java                 # escrita do PDF
│   ├── PdfProvider.java               # partilha segura dos ficheiros
│   ├── Icone.java                     # ícones desenhados em código
│   ├── Atualizador.java               # verificação de atualizações e sheet de novidades
│   └── VerificadorJob.java            # verificação em segundo plano
└── res/
```

## Compilar

1. Abre o projeto no Android Studio (ou no CodeAssist) com o NDK instalado.
2. Compila e instala no telemóvel.

## Publicar uma atualização

A app consulta o último Release deste repositório através da API do GitHub. Para lançar uma versão nova, anexa **três ficheiros** ao Release:

1. **`versao.txt`** — só o `versionCode`, numa linha:

   ```
   2
   ```

2. **`notas.md`** — descrição em Markdown. Suporta títulos (`#`, `##`, `###`), negrito, itálico, código inline, listas, links e imagens (`![alt](url)`):

   ```markdown
   ## Novidades

   - **Digitalização mais rápida** em ambientes com pouca luz
   - Corrigido o alinhamento automático em folhas A4
   - Novo botão para partilhar o PDF diretamente

   ![Pré-visualização](https://raw.githubusercontent.com/adilson889/ScannerPDF/main/img/preview.png)

   ### Notas técnicas

   - Motor C++ atualizado
   - Tamanho do APK reduzido
   ```

3. **`scannerpdf.apk`** — o APK assinado com a mesma chave das versões anteriores, com o `versionCode` correspondente.

O `versionCode` do `versao.txt` é a única fonte de verdade: se for maior que o da app instalada, aparece a folha de atualização. A tag do Release é usada apenas como texto (`versionName`). O botão **Atualizar** abre o link do APK no navegador do sistema; o utilizador descarrega e instala manualmente, sem precisar de permissões especiais.

As imagens do `notas.md` são comprimidas para 1080 px antes de serem guardadas em cache, e a cache é limpa após o clique em **Atualizar**.

## Autor

Desenvolvido por Adilson C. Rafael.