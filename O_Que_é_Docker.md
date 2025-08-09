# O que é Docker?

Imagine que você tem um projeto (por exemplo, um site em Java ou Python) e ele precisa de várias coisas para rodar:

- Versão certa do Java/Python ou qualquer outra linguagem.
- Banco de dados configurado  
- Bibliotecas específicas  
- Sistema operacional compatível  

Normalmente, instalar tudo isso na máquina é trabalhoso e pode dar "funciona na minha máquina mas não na sua".

O **Docker** resolve isso criando **containers** — que são como caixas que já vêm com tudo configurado para seu projeto rodar, independente do sistema operacional (Windows, Linux, Mac).

📦 Pense assim:

> Um container = seu projeto + dependências + sistema mínimo.

Você empacota, envia para outra pessoa, e ela roda igualzinho na máquina dela sem configurar nada.

---

## Como o Docker funciona (resumão)

1. Você cria uma **imagem (image)** → um modelo com tudo que sua aplicação precisa.

2. O Docker roda essa imagem como um **container**.

3. Você pode ter vários containers rodando imagens diferentes ao mesmo tempo.
