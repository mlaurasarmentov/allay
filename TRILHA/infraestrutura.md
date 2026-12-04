# Por que um código pode funcionar em um e não em outro?

- Em tese, um mesmo código deveria rodar de forma igual em todos os computadores!
	- Mas, no mundo real, nós temos arquivos em disco, variáveis de ambiente, diferentes versões de linguagens instaladas...
- Para isso, podemos usar cointêineres:
	- Portátil, reproduzível e leve;
	- Junta, por exemplo, o front, o back e o banco de dados;
	- O docker não precisa saber o que está dentro do contêiner;
- Máquinas virtuais x Contêineres:
	- O tempo de espera de uma máquina virtual é maior - precisa rodar um sistema operacional inteiro dentro de outro;
	- A máquina virtual virtualiza o hardware: todo o sistema operacional do hospedeiro;
	- O contêiner compartilha o kernel da máquina: roda debaixo do mesmo sistema operacional;
	- O contêiner virtualiza o software;
- Um contêiner é a aplicação rodando, enquanto a imagem guarda as informações desse programa:
	- Como um objeto de uma classe!
- O contâiner pode ser mudado (permite leitura e escrita), mas a imagem não muda com as mudanças do usuário;
	- Para resolver isso, usamos volumes de contâineres - ajudam no compartilhamento de dados entre contâineres;
	- Para ser usado, precisa-se especificar o volume e o docker;
	- Ao criar um novo contâiner, pode-se escolher um volume para ser aberto com o docker;
- O contâiner é isolado:
	- Isola um sistema de arquivos, um conjunto de processos e redes (como wifi - internet);
- Dockerfile guarda informações preciosas sobre o docker, para que ele seja rodado;
	- É o guia de como rodar o contêiner / o serviço.
- O *docker compose* é uma junção de todos os serviços e os arquivos necessários para rodar uma aplicação, de modo que só ele precisa ser rodado;
	- Usa imagens, guarda versões, passa variáveis de ambiente...
- Com tudo isso, cada pessoa pode rodar o mesmo código com um mesmo ambiente, independentemente da máquina!

## Referências:
- Curso de docker, de CI e de CD, bootdev;