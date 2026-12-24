# EmiliaEQ

Equalizador de áudio Android. Os arquivos publicados em `main` são gerados a
partir do código-fonte incluído em `EmiliaEQ.zip`.

A versão 6.13.0 inclui o ajuste opcional “Grave + clareza”, ativo somente quando
o Bass Boost também está ligado, além de explicações dos efeitos na interface.
O resultado depende do dispositivo e dos fones; não promete reproduzir o som de
uma marca ou caixa específica.

## Download e verificação

Baixe `EmiliaEQ.apk`, `EmiliaEQ.apk.sha256`, `EmiliaEQ-signing-cert.pem` e
`EmiliaEQ-signing-cert.sha256` deste repositório. Antes de instalar:

1. Verifique o arquivo: `sha256sum -c EmiliaEQ.apk.sha256`.
2. Confira a assinatura: `apksigner verify --verbose --print-certs EmiliaEQ.apk`.
3. Compare o SHA-256 do certificado exibido pelo `apksigner` com
   `EmiliaEQ-signing-cert.sha256`.

O certificado público correspondente está em `EmiliaEQ-signing-cert.pem`.
Não instale APKs que falhem nessas verificações. A assinatura identifica quem
publicou o APK; ela não é uma garantia independente de que o aplicativo seja
seguro.

## Permissões

O aplicativo pede acesso ao microfone para os recursos de áudio que usam
captura, acesso a notificações/sessões de mídia para identificar a reprodução
atual e permissões de serviço em primeiro plano para manter os efeitos ativos.
O manifesto não pede a permissão `INTERNET`.

Este APK é distribuído fora da Google Play e não é certificado nem endossado
pela Google. O Android ou o Play Protect ainda podem mostrar avisos para
aplicativos instalados por fora da loja.

## Assinatura de lançamento

A chave privada de lançamento não fica no repositório. O build de produção usa
os secrets `ANDROID_KEYSTORE_BASE64` e `ANDROID_KEYSTORE_PASSWORD` do GitHub
Actions; o workflow verifica a assinatura e publica o APK junto com o checksum
e o certificado público.

Na primeira configuração, gere uma chave localmente com:

```sh
keytool -genkeypair -v -keystore emilia-release.p12 -storetype PKCS12 \
  -keyalg RSA -keysize 3072 -validity 10000 -alias emiliaeq
base64 -w 0 emilia-release.p12
```

Quando o `keytool` pedir a senha da chave, pressione Enter para reutilizar a
senha do keystore.

No GitHub, em **Settings → Secrets and variables → Actions**, crie
`ANDROID_KEYSTORE_BASE64` com a saída do `base64` e
`ANDROID_KEYSTORE_PASSWORD` com a senha escolhida no `keytool`. Guarde uma cópia
segura do arquivo `.p12` fora do repositório; sem ele, não será possível assinar
atualizações com a mesma identidade.

As versões antigas usavam uma chave de teste que foi incluída no código-fonte
publicado. A versão assinada com a nova chave pode exigir desinstalar a versão
antiga antes da instalação. Não reutilize a chave antiga.