# EmiliaEQ

Equalizador de áudio Android. O código-fonte está em `EmiliaEQ.zip`; o GitHub
Actions compila e publica um APK debug automaticamente, sem GitHub Secrets ou
chave privada no repositório.

A versão 6.14.0 inclui o modo “Grave + clareza”, explicações dos efeitos e uma
abertura animada com a logo.

## Download e verificação

Baixe `EmiliaEQ.apk` e `EmiliaEQ.apk.sha256`. O checksum ajuda a detectar
downloads incompletos ou corrompidos:

```sh
sha256sum -c EmiliaEQ.apk.sha256
```

O APK é assinado automaticamente como **debug** pelo build. Essa assinatura
permite ao Android verificar a integridade do pacote, mas não é uma identidade
de publicação confiável. Builds futuros podem usar outra chave debug; para
instalar uma atualização, talvez seja necessário desinstalar a versão anterior
primeiro. Faça backup dos seus ajustes antes disso.

Este build é para teste/distribuição direta, não é uma versão de lançamento
certificada pela Google. Android ou Play Protect ainda podem mostrar avisos
para APKs instalados fora da Play Store.

## Efeitos e permissões

“Grave + clareza” só atua quando o Bass Boost está acima de zero. Ele adiciona
um realce leve de agudos e, nos aparelhos com processamento dinâmico, reduz o
ganho geral para ajudar a conter picos. O resultado depende do dispositivo,
dos fones e da música; não promete imitar uma marca ou caixa específica.

O microfone é usado pelo modo Ambiente. O acesso a notificações é solicitado
para identificar a faixa em reprodução e exibir controles de mídia. O app não
declara a permissão `INTERNET`.
