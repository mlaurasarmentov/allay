1. **Faça um estudo de RISC V:**
	*a. Tamanho do dado a ser processado;*
	
	*b. Espaço de endereçamento de memória;*
	
	*c. Número de registradores;*
	Possui 32 registradores de propósito geral e um registrador pc.
	
	*d. Formato e tamanho das instruções;*
	São 6 formatos de instrução e 47 instruções.

2. **Tanto na arquitetura projetada em sala de aula como na descrita no livro, todas as instruções aritméticas envolvem três operandos (registradores) e possuem o mesmo formato. Na sua opinião de projetista, quais as vantagens e as desvantagens dessa decisão de projeto?**
	Vantagens: fácil lembrança, código limpo e maior controle do programador sobre as ações da máquina.
	Desvantagens: maior uso de registradores e independência do programador, ou seja, mais trabalho manual e mais chance de erro.

3. **Porque o processador RISC V se caracteriza como uma arquitetura LOAD/STORE? Quais as vantagens e desvantagens desta característica?**

4. **Que é modo de endereçamento e quais os modos de endereçamento das instruções do RISC V?**
	É o formato das instruções, o modo como o processador envia o endereço virtual, para ser decodificado. 

5. **Qual o suporte do RISC V para funções? Existe suporte para recursividade? Como?**
	Ele é feito por pulos no código, de acordo com o nome da função, guardando o endereço do início do pulo na main. Sim, esse suporte existe para recursividade, usando pilhas para guardar, além dos valores de origem das funções, variáveis que devem ser modificadas entre funções.

