# EmiliaEQ

Equalizador de áudio Android. O código-fonte está em `EmiliaEQ.zip`; o GitHub
Actions compila e publica um APK debug automaticamente, sem GitHub Secrets ou
chave privada no repositório.

A versão 6.15.0 organiza os controles em abas e inclui perfis de grave,
presets adicionais, Sleep Mode com temporizador, ajuste numérico pelos ícones
de lápis, Smart EQ baseado nos metadados disponíveis, perfis por categoria de
saída e agendamento de preset.

## Recursos de áudio

Sleep Mode oferece temporizadores de 15, 30, 45, 60 ou 120 minutos, equalização
suave, Night Mode e tentativa de pausar a mídia ao terminar. Fade In/Fade Out
alteram o volume global de mídia do Android e podem afetar outros aplicativos;
o volume é restaurado ao cancelar ou concluir o modo.

Smart EQ só reconhece gêneros fornecidos pelo aplicativo de música nos
metadados. Perfis de dispositivo usam categorias de saídas conectadas
(alto-falante, fone ou Bluetooth), que não garantem a identificação da rota de
reprodução ativa. O temporizador do Sleep Mode e o agendamento de preset são
aproximados e não sobrevivem à reinicialização.

Bass Limiter e Smart Volume dependem do `DynamicsProcessing` disponível a
partir do Android 9 e do suporte do aparelho. Outros efeitos também variam por
fabricante e aplicativo; o app não analisa áudio em tempo real nem garante
controle sobre todo o áudio do sistema.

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
