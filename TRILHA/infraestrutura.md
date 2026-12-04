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
- 
