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
- **Atualizações dentro da app**: avisa quando há versão nova, descarrega e instala.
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
│   ├── Atualizador.java               # verificação e instalação de atualizações
│   └── InstaladorReceiver.java        # resultado da instalação
└── res/
```

## Compilar

1. Abre o projeto no Android Studio (ou no CodeAssist) com o NDK instalado.
2. Compila e instala no telemóvel.

## Publicar uma atualização

A app lê o último Release deste repositório. Para lançar uma versão nova:

1. Aumenta o `versionCode` (e o `versionName`) da app.
2. Compila o APK **assinado com a mesma chave** das versões anteriores.
3. Cria um Release e sobe o APK e um `versao.json`:

```json
{
  "versionCode": 2,
  "versionName": "1.1",
  "apk": "https://github.com/adilson889/ScannerPDF/releases/download/v1.1/scannerpdf.apk",
  "notas": "O que mudou nesta versão"
}
```

Se não houver `versao.json`, a app usa o próprio Release: a tag `v1.1` dá `versionCode` 11 (os dígitos juntos), o primeiro `.apk` anexado é o ficheiro a descarregar e o texto do Release serve de notas.

Na primeira atualização, o Android pede para permitir a instalação de apps desta fonte.

## Autor

Desenvolvido por Adilson C. Rafael.
