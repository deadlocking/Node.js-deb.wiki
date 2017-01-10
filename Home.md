Documento de Visão / Requisitos do Node.js-deb
==============================================

1. Introdução
-------------

A ideia do **Node.js-deb** é de fazer um repositório para pacotes do Node.JS pré-compilados para Linux sempre atualizados, construindo pacotes instaláveis **`.deb`** serem criados sempre que houver uma atualização no [site oficial do Node.JS](https://nodejs.org).

Para que o Node.JS seja mais fácil de ser instalado no ***Linux***, assim como é fácil de ser instalado no ***Windows*** (com os pacotes instaláveis **`.msi`** / **`.exe`** oficiais deles), basicamente deve ser criado um *script* que automatiza um processo de integração e entrega contínua dele para essa plataforma de forma não-oficial.

### 1.1. Referências
* Documento de Visão para um Projeto de Requisitos - IBM http://webcache.googleusercontent.com/search?q=cache:VANO2lK8nA0J:www.ibm.com/support/knowledgecenter/pt-br/SSCP65_4.0.7/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html+&cd=4&hl=pt-BR&ct=clnk&gl=br


2. Requisitos
-------------
O sistema...

1. Identifica uma nova versão do Node.JS no repositório do site (verificando continuamente [esta página](https://nodejs.org/dist/latest)).
2. Faz download dos Linux Binaries (32-bit e 64-bit) – arquivos **`.tar.xz`** – em uma pasta qualquer do servidor
3. Extrai os Linux Binaries (32-bit e 64-bit) para as pastas `node-linux-x86` e `node-linux-x64` (respectivamente)
4. Cria, move, faz `chmod`/`chown`, etc. dos arquivos (entre outras adaptações), para o Node.JS entrar de acordo com os [padrões de estrutura de pastas de sistemas *UNIX-like*](https://www.debian.org/doc/packaging-manuals/fhs/fhs-2.3.html) e com os [padrões de criação de Debian packages](https://www.debian.org/doc/manuals/debian-faq/ch-pkg_basics.en.html)
5. Usa o [**quick-deb-builder**](https://github.com/gustavosotnas/quick-deb-builder) para criar os pacotes .deb do Node.JS
6. Cria *commit* dos novos arquivos no repositório no GitHub
7. Cria *tag* com o número da nova versão do Node.JS no repositório no GitHub
8. Envia os dois **`.deb`** criados para a Internet numa nova *release* no GitHub.


3. Outros requisitos do produto
-------------------------------
* Usar o [**Travis CI**](https://travis-ci.org) como servidor de integração e entrega contínua, com o script ativado diariamente via *cron job* [(imagem)](http://imgh.us/travis-ci_cron_jobs.png)

ou...

* Usar o [**AWS Lambda**](https://aws.amazon.com/pt/lambda/details) com um gatilho: "atualização [desta página](https://nodejs.org/dist/latest) -> executa script" (gratuito para testar)

ou...

* Usar um servidor na [**DO**](https://www.digitalocean.com) para executar o script continuamente e armazenar/disponibilizar os pacotes para download público (paga mensalidade).

<!-- Usar tag <del></del> para cortar opções alternativas que não foram escolhidas/implementadas. -->

4. Requisitos futuros
---------------------
 - [ ] Lançar pacotes **`.deb`** do Node.JS em outras plataformas de repositório de pacotes, como:
    * No [**Launchpad**](https://launchpad.net/ubuntu) (gratuito/*open-source*, faz ficar o pacote disponível para qualquer um pelo `apt-get` mas eu nunca consegui enviar nada para aquele troço – complicado e burocrático demais) <br><br> ou... <br><br>
    * Num [**packagecloud**](https://packagecloud.io) (pago)
    <!-- Usar tag <del></del> para cortar opções alternativas que não foram escolhidas/implementadas. -->
 - [ ] Fazer [**pacotes RPM**](http://rpm.org) (**`.rpm`**)
 - [ ] Fazer [**pacotes Snappy**](http://snapcraft.io) (**`.snap`**)
