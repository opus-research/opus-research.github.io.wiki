# Introdução

Para alterarmos o site com segurança, devemos baixar o repositório em nossa máquina e testar as alterações localmente antes de commitarmos para a branch main.
A seguir apresentamos os passos necessários.

## Configuração do Ambiente

Para quem usa Linux, não há muito segredo. Basta instalar o python, o Ruby e os pacotes descritos mais abaixo. No windows é um pouco mais complicado, pois as dependências não são 100% compatíveis com o Windows. Então, o mais recomendado é instalar o subsistema Ubuntu por meio do WSL2. [Neste link](https://gorails.com/setup/windows/10) vocês encontram um tutorial de como fazer isso. 

Após instalar o WSL, podemos prosseguir com os próximos passos:

**1) Instalar o Python 3 caso não esteja instalado.**

**2) Instalar o pip.**

sudo apt update

sudo apt install python3-pip

**3) Instalar o pacote bibble.**

sudo pip install bibble

**4) Instalar o Ruby.**

sudo apt install ruby-full

No meu caso já tinha o Ruby mas precisei fazer as seguintes instalações:

sudo apt install gem

sudo apt install ruby-dev

**5) Instalar o jelyll.**

sudo gem install bundler

sudo gem install jekyll

## Clonando o projeto

Executar o seguinte comando no diretório onde pretende clonar:

git clone https://github.com/opus-research/opus-research.github.io.git

## Compilando e executando localmente

A compilação utiliza o make:

Execute o comando _make_ para compilar.
 
Em seguida execute o comando _make serve_ para rodar o site.

