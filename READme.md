Trabalho Docker e Docker compose


# O que é Docker?
O Docker revolucionou o desenvolvimento ao trazer portabilidade, eficiência e simplicidade para o deploy de aplicações, assim como os containers revolucionaram o transporte global. O Docker serve para garantir que um sistema funcione da mesma forma em qualquer computador ou servidor,ele serve para dar agilidade, leveza e padronização na hora de criar e colocar aplicativos para rodar na internet. O  Docker empacota aplicações e suas dependências em containers isolados, que são mais leves que máquinas virtuais por compartilharem o kernel do sistema, garantindo um funcionamento idêntico em qualquer ambiente.
O Docker resolve o problema do "funciona na minha máquina", parando de transferir apenas o seu código e passa a transferir o ambiente completo.


# Imagem vs Container
A Imagem:
Construção em camadas: É formada por um empilhamento de instruções (sistema, linguagem, código).
Apenas leitura: Uma vez criada, ela é selada. Não é possível editar seus arquivos internos.
Economia de disco: Fica armazenada inativa e compartilha suas camadas com outros projetos para poupar espaço.


O Container:
Isolamento: É um processo rodando na máquina com sua própria rede e limites de memória.
Camada de escrita: Ele adiciona uma camada temporária sobre a imagem para conseguir funcionar e gravar arquivos dinâmicos.
Descartável: Tudo o que é salvo na camada de escrita é perdido para sempre quando o container é destruído.


Como a imagem é bloqueada para alterações, pode usar uma única imagem para criar e rodar dezenas de containers simultaneamente, operando de forma totalmente independente,constrói ou faz o download de uma Imagem. Ao executar o comando para rodá-la, o Docker a transforma em um Container. A diferença principal está no estado de cada um. A imagem é o "molde" inativo, enquanto o container é a aplicação "viva" e em funcionamento.


# O que é um Dockerfile?
O Dockerfile automatiza e padroniza a criação do ambiente. Com ele em mãos, qualquer membro da equipe consegue gerar uma imagem idêntica do seu projeto com apenas um único comando no terminal (docker build).


# O que é Docker Compose?
O Docker Compose é uma ferramenta que serve para gerenciar e rodar vários containers Docker ao mesmo tempo usando apenas um comando, o Docker Compose utiliza um arquivo YAML para definir e orquestrar projetos com múltiplos containers (como app e banco de dados), permitindo inicializar todos os serviços simultaneamente com um único comando. o Docker é utilizado para preparar os pedaços da sua aplicação e o Docker Compose para colar esses pedaços e fazê-los funcionar como um sistema único.
 
  No dia a dia, o Docker e o Docker Compose são usados para:


Setup instantâneo: Com um único comando (docker compose up), o desenvolvedor liga o projeto inteiro (aplicação e banco de dados) sem instalar nada no próprio PC.
Fim dos conflitos: Permite rodar projetos com versões diferentes de softwares ao mesmo tempo, de forma totalmente isolada.
Padronização: Garante que o que foi testado no computador rodará exatamente igual no servidor, acabando com o "na minha máquina funciona".
Limpeza: Um comando desliga tudo ao fim do trabalho, sem deixar programas rodando no fundo e consumindo memória.
Ele prepara a rede, baixa o que for necessário e liga todos os serviços da sua aplicação de uma só vez, conectando-os automaticamente.


# Exemplo Prático
Arquivos: Você cria um Dockerfile (para preparar o ambiente do seu código) e um docker-compose.yml (para juntar a sua aplicação com um banco de dados).


Execução: Você digita docker compose up.
Resultado: O Docker baixa o banco de dados, prepara o seu código, conecta os dois e coloca o sistema no ar em segundos. Você testa o projeto sem precisar instalar bancos ou linguagens diretamente no seu computador.


# Referências
https://ads-unipar.github.io/devops/aulas/04.Docker.html#8
https://share.google/yw3phsubUOZk3StXO
https://www.redhat.com/pt-br/topics/containers/what-is-docker