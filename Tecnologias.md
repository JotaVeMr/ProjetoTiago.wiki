# Tecnologia, Versão e Compatibilidade

Para este projeto, _estamos usando o Flutter 3.35.1_. Optamos por esta versão porque ela é a mais estável e nos permite desenvolver aplicativos compatíveis com os sistemas operacionais Android _(a partir do Android 5.0)_  e iOS _(roda em dispositivos com iOS 11 ou superior)_.

Na nossa estrutura de programação, seguimos o padrão camelCase para nomear variáveis, funções e classes. Isso garante que o código seja consistente, organizado e fácil de ler por toda a equipe.

Além disso,estamos implementando o shared_preferences com sua _versão: 2.3.3_. Este pacote nos permite armazenar informações importantes de forma simples e persistente no dispositivo do usuário, garantindo que os dados não sejam perdidos mesmo que o aplicativo seja fechado ou o celular seja reiniciado.

Junto com o shared_preferences estamos usando o sqlite com sua _versao: 2.3.3_, que é um banco de dados que funciona localmente no celular do usuário que usará o aplicativo, estamos usando o sqlite pois  ele é um banco de dados local integrado ao sistema, leve e sem servidor, permitindo que as aplicações funcionem offline, salvando dados diretamente no dispositivo. Sua principal vantagem é ser de fácil integração e configuração, não exigindo instalação de drivers adicionais, além de oferecer bom desempenho para armazenar dados estruturados de forma eficiente. 