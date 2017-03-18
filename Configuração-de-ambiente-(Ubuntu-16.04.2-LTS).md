# Configuração de ambiente (Ubuntu 16.04.2 LTS)

## Dependências

Primeiramente, caso ainda não se tenha instalado, deve-se instalar algumas dependências via apt-get:

`sudo apt-get update`

`sudo apt-get git`

`sudo apt-get install curl`

`sudo apt-get install nodejs`

## RVM (Ruby Version Manager)

O RVM é uma ferramenta para gerenciar, instalar e facilitar utilização de ambientes Ruby. Resumidamente, seria algo como um “gerenciador de versões” para o Ruby. Ele criar ambientes isolados para desenvolver em Ruby, dando condições para usar várias versões de Ruby e gems em uma mesma máquina de forma clara e sem conflitos.

### Instalando o RVM

Para instalar o RVM, basta executar no terminal:

`gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`

`\curl -sSL https://get.rvm.io | bash -s stable`

### Abrindo o RVM

O RVM será instalado no seu diretório HOME. Para abrir o RVM, execute a linha de comando abaixo substituindo USUARIO pelo seu nome de usuário:

`source /home/USUARIO/.rvm/scripts/rvm`

Para checar se o RVM foi aberto, digite:

`rvm --version`

Obs.: Caso queira que o RVM se inicie automaticamente quando o terminal for aberto, adicione a seguinte linha ao seu .bashrc:

`[[ -s $HOME/.rvm/scripts/rvm ]] &#038;&#038; source $HOME/.rvm/scripts/rvm`

### Instalando o Ruby e o Ruby on Rails dentro do RVM:

Primeiramente, digite o seguinte comando para autorizar o RVM a instalar automaticamente dependências necessárias no seu sistema:

`rvm autolibs enable`

Após isso, utilize o RVM para instalar o Ruby e defina a versão padrão de Ruby a ser utilizada:

`rvm install ruby 2.4`

`rvm use 2.4 --default`

Em seguida, instale o Ruby on Rails utilizando o gerenciador de pacotes RubyGems (o RubyGems é instalado em conjunto com o Ruby):

`gem install rails -v 5.0.2`

E por fim, teste o Ruby on Rails:

`rails --version`