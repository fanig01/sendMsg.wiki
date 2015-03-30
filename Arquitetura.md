A princípio a arquitetura do aplicativo SendMsg será baseada na arquitetura JXTA.
Tal arquitetura está dividida em três camadas: núcleo JXTA, serviços JXTA e aplicações JXTA. A Figura 1 mostra uma visão dessa arquitetura.

![Arquitetura de camadas de JXTA](http://oi61.tinypic.com/r7t3eu.jpg)

As camadas são as seguintes:
a) núcleo: essa camada, também conhecida como JXTA core, encapsula funcionalidades básicas comuns a uma rede P2P. Possui mecanismos chaves, onde se destaca a função para algoritmos de encriptação, entrada baseada em senha/usuário e mecanismos para criação de peers e grupo de peers;
b) serviços: essa camada possui serviços de rede que podem não ser absolutamente necessários para que uma rede P2P possa operar, mas é comum e desejável que a possua. Alguns exemplos de serviços de rede podem ser indexação e procura de arquivos, sistema de armazenamento, compartilhamento de arquivos, serviços de autenticação e serviços de chave pública;
c) aplicações: essa camada possui de fato a integração às aplicações, tal como mensagens instantâneas, compartilhamento de documentos e recursos, gerenciamento de conteúdos e descobertas, aplicações de correio eletrônico, sistemas distribuídos e muitos outros. 

O limite entre serviços e aplicações não é rígido, ou seja, uma aplicação para um cliente pode ser visto como um serviço para outro. O projeto JXTA é projetado para ser modular, permitindo ao desenvolvedor poder escolher entre uma coleção de serviços e aplicações tal como é de sua necessidade. 

Segundo JXTA PROGRAMMER GUIDE (2004), existem três aspectos chaves na arquitetura JXTA que se destacam entre as demais, conforme descritas:

a) o uso de documentos XML para descrever anúncios de recursos em uma rede P2P;

b) abstração de dutos para os peers, sendo que os mesmos não precisam ser ligados explicitamente a uma servidor central de nomes, tal como DNS;

c) um esquema uniforme de endereçamento de peers (peer ID)[1].

### Referência
José Voss Junior e Francisco Adell Péricas - COMPARTILHAMENTO DE INFORMAÇÕES ENTRE COMPUTADORES ATRAVÉS DA TECNOLOGIA PEER-TO-PEER (P2P) USANDO A PLATAFORMA JXTA