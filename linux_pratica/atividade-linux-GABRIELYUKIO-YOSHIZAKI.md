# Atividade Guiada — Treinando Comandos Linux

**Disciplina:** Introdução ao Linux **Tema:** Comandos básicos e manipulação de arquivos/diretórios

---

## Objetivos da atividade

Ao final desta atividade, você deverá ser capaz de:

- navegar entre diretórios;  
- identificar o usuário logado;  
- listar arquivos e pastas;  
- criar diretórios e arquivos;  
- copiar, mover e renomear arquivos;  
- visualizar partes de arquivos de texto;  
- inspecionar conteúdo com diferentes comandos;  
- registrar e entregar o histórico de comandos executados.

---

## Entrega

Você deverá enviar **4 arquivos**:

1. **Este arquivo markdown preenchido** com suas respostas.  
2. **Um arquivo com o histórico dos comandos executados**  
3. Arquivos hash para ambos os arquivos acima, gerados com `md5sum`.

### Como gerar o histórico de comandos

No final da atividade, execute:

history \> historico-comandos.txt

Se quiser conferir o conteúdo antes de enviar:

less historico-comandos.txt

**Importante:** em alguns ambientes, o arquivo `~/.bash_history` só é atualizado ao encerrar a sessão. Por isso, para garantir a entrega, **gere o arquivo com `history > historico-comandos.txt`**.

---

## Regras

- Faça a atividade **executando os comandos de verdade**.  
- Evite apenas copiar respostas de colegas.  
- Sempre que a atividade pedir uma resposta, escreva com suas palavras.  
- Se algum comando falhar, registre o erro e explique o que aconteceu.

---

## Preparação do ambiente

Antes de começar, abra o terminal e execute os comandos abaixo:

whoami

pwd

ls

### Registro inicial

**1\. Qual usuário está logado?** Resposta: Imkir

**2\. Em qual diretório você iniciou a atividade?** Resposta: /c/Users/Imkir/OneDrive/Documentos/atividade-mario

**3\. O que apareceu na listagem inicial com `ls`?** Resposta: 'GABRIEL YUKIO YOSHIZAKI - atividade_guiada_comandos_linux.md'

Copie e cole aqui o resultado do comando \`ls\` que apareceu no seu terminal.

---

# Parte 1 — Criando a estrutura da atividade

Nesta etapa, você vai criar uma pequena área de trabalho para praticar.

## Passo 1 — Criar a pasta principal

Execute:

mkdir linux\_pratica

cd linux\_pratica

pwd

**4\. Qual o caminho completo da pasta `linux_pratica`?** Resposta: /c/Users/Imkir/OneDrive/Documentos/atividade-mario/linux_pratica

## Passo 2 — Criar subpastas

Execute:

mkdir textos

mkdir copias

mkdir backup

ls

**5\. Quais diretórios foram criados?**

Resposta: backup/  copias/  textos/

Copie e cole aqui o resultado do comando \`ls\` que apareceu no seu terminal.

## Passo 3 — Criar arquivos vazios

Execute:

touch textos/anotacoes.txt

touch textos/comandos.txt

touch textos/resumo.txt

ls textos

**6\. Quais arquivos existem agora dentro de `textos`?** Resposta: anotacoes.txt  comandos.txt  resumo.txt

Copie e cole aqui o resultado do comando \`ls\` que apareceu no seu terminal.

---

# Parte 2 — Escrevendo conteúdo nos arquivos

Agora você irá adicionar conteúdo aos arquivos para poder testar os comandos de leitura.

## Passo 4 — Inserir linhas manualmente

Use um dos formatos abaixo:

### Opção A — usando `echo`

echo "Linux é um sistema operacional." \> textos/anotacoes.txt

echo "O terminal permite executar comandos." \>\> textos/anotacoes.txt

echo "cp copia arquivos." \>\> textos/anotacoes.txt

echo "mkdir cria diretórios." \>\> textos/anotacoes.txt

echo "touch cria arquivos vazios." \>\> textos/anotacoes.txt

### Opção B — usando editor de texto no terminal

Se você souber usar um editor como `nano` ou `vim`, também pode editar por ele. Pode utilizar o vscode também, se preferir.

Agora preencha `textos/comandos.txt` com pelo menos **10 linhas**, cada uma contendo o nome de um comando estudado e uma descrição curta. Exemplo:

ls \- lista arquivos e diretórios

cp \- copia arquivos

Depois, crie também algumas linhas em `textos/resumo.txt` com um pequeno resumo da aula.

**7\. Quantas linhas você colocou em `textos/comandos.txt`?** Resposta: Coloquei 10 linhas 

**8\. Cite 3 linhas que você escreveu em `textos/comandos.txt`:**

- mv renomeia ou move arquivos

- echo printa o texto

- cat exibe conteudos

---

# Parte 3 — Explorando listagem e navegação

## Passo 5 — Navegar entre diretórios

Execute:

pwd

ls

cd textos

pwd

ls

cd ..

pwd

**9\. O que o comando `pwd` faz?** Resposta: O comando pwd mostra o meu diretório atual 

**10\. Qual a diferença entre `ls` e `pwd`?** Resposta: ls ele mostra os arquivos que possuo na minha pasta e o pwd mostra o caminho que estou no momento 

## Passo 6 — Testar listagem mais detalhada

Execute:

ls \-l

ls \-la

ls \-l textos

**11\. O que muda quando você usa `ls -l`?** Resposta: Ele mostra os arquivos mais detalhados

**12\. Para que serve o `-a` em `ls -la`?** Resposta: Ele serve para mostrar os arquivos ocultos/escondidos

---

# Parte 4 — Lendo arquivos

Agora você irá praticar leitura de arquivos com diferentes comandos.

## Passo 7 — Visualização completa e parcial

Execute:

head textos/anotacoes.txt

tail textos/anotacoes.txt

cat textos/anotacoes.txt

**13\. O que o `head` mostra?** Resposta: O meu está dando erro e não está printando em nenhum, não sei o que fiz de errado

Copie e cole aqui o resultado do comando \`head\` que apareceu no seu terminal.

**14\. O que o `tail` mostra?** Resposta:  O meu está dando erro e não está printando em nenhum, não sei o que fiz de errado

Copie e cole aqui o resultado do comando \`tail\` que apareceu no seu terminal.

**15\. Quando o `cat` pode ser mais útil?** Resposta: O meu está dando erro e não está printando em nenhum, não sei o que fiz de errado

## Passo 8 — Abrindo com `less`

Execute:

less textos/comandos.txt

Dentro do `less`, tente:

- descer algumas linhas;  
- subir algumas linhas;  
- procurar por uma palavra com `/`;  
- sair com `q`.

**16\. Para que o comando `less` é útil?** Resposta: Acredito que seja para verificar alguma linha especifica e localiza-la

**17\. Qual tecla/comando você usou para sair do `less`?** Resposta: Usei a tecla 'q'_

---

# Parte 5 — Copiando, movendo e renomeando

## Passo 9 — Copiar arquivos

Execute:

cp textos/anotacoes.txt copias/

cp textos/comandos.txt copias/

ls copias

**18\. Quais arquivos foram copiados para `copias`?** Resposta: anotacoes e comandos

**19\. O que o comando `cp` faz?** Resposta: ele copia um arquivo 

## Passo 10 — Renomear e mover

Execute:

mv textos/resumo.txt textos/resumo-aula.txt

mv copias/anotacoes.txt backup/

ls textos

ls backup

**20\. Qual arquivo foi renomeado?** Resposta: o arquivo renomeado ffoi o resumo.txt

**21\. Qual arquivo foi movido?** Resposta: o arquivo movido foi o anotacoes.txt para backup

**22\. O comando `mv` serve apenas para mover? Explique.** Resposta: O comando mv serve para mover, mas para renomear também

---

# Parte 6 — Criando cópias e versões

## Passo 11 — Criar uma cópia com novo nome

Execute:

cp textos/comandos.txt backup/comandos-bkp.txt

ls backup

**23\. Qual a diferença entre este uso de `cp` e o anterior?** Resposta: Ele copia o arquivo mas com um nome diferente

## Passo 12 — Criar arquivo adicional para testes

Execute:

touch backup/teste.txt

ls \-l backup

**24\. O que o `touch` fez nesse caso?** Resposta: touch criou um arquivo teste em backup

---

# Parte 7 — Comandos adicionais vistos em aula

Nesta parte, você vai praticar outros comandos úteis.

## Passo 13 — Contagem de linhas, palavras e bytes

Execute:

wc textos/comandos.txt

wc \-l textos/comandos.txt

**25\. O que o comando `wc` informa?** Resposta: Ele informa a quantidade de linhas, palavras e byytes

**26\. O que faz a opção `-l`?** Resposta: Ele mostra apenass o numero de linhas

## Passo 14 — Buscar conteúdo em arquivo

Execute:

grep cp textos/comandos.txt

grep mkdir textos/comandos.txt

**27\. O que o `grep` faz?** Resposta: Ele procura palavras especificas, porém como fiz algo de errado ele não localizou nada

**28\. O que apareceu quando você procurou por `mkdir`?** Resposta: Não apareceu nada

## Passo 15 — Descobrir mais sobre o sistema

Execute:

whoami

uname

uname \-a

**29\. O que o comando `whoami` mostra?** Resposta: Mostra meu usuario

**30\. O que o `uname` mostra de forma geral?** Resposta: ele mostra informações do sistema

## Passo 16 — Ajuda e manual

Execute:

man ls

Depois saia do manual.

Agora execute:

ls \--help

**31\. Qual a diferença entre `man ls` e `ls --help`?** Resposta: Pra mim o "man ls" deu erro, porém o "ls \--help" apareceu informações para ajudar 

---

# Parte 10 — Checklist final

Marque com **X** o que você conseguiu fazer:

- [x ] Usei `whoami`  
- [x ] Usei `pwd`  
- [x ] Usei `ls`  
- [x ] Usei `mkdir`  
- [x ] Usei `touch`  
- [x ] Usei `cp`  
- [x ] Usei `mv`  
- [ ] Usei `head`  
- [ ] Usei `tail`  
- [x ] Usei `less`  
- [ ] Usei `cat`  
- [x ] Usei `wc`  
- [x ] Usei `grep`  
- [x ] Gerei o histórico de comandos  
- [x ] Revisei minhas respostas

---

# Encerramento

Para finalizar, execute:

HISTTIMEFORMAT="%d/%m/%Y %T " history \> historico-comandos.txt

echo "Usuário: $(whoami)" \>\> historico-comandos.txt

echo "Hostname: $(hostname)" \>\> historico-comandos.txt

echo "Data/Hora: $(date)" \>\> historico-comandos.txt

echo "Diretório home: $HOME" \>\> historico-comandos.txt

md5sum historico-comandos.txt \> historico-comandos.md5

echo "Usuário: $(whoami)" \>\> atividade.md

echo "Hostname: $(hostname)" \>\> atividade.md

echo "Data/Hora: $(date)" \>\> atividade.md

echo "Diretório home: $HOME" \>\> atividade.md

md5sum atividade.md \> atividade.md5

---

# Arquivos que devem ser enviados

Antes de entregar, confirme que você possui:

- [ ] `atividade_guiada_comandos_linux.md` preenchido  
- [ ] `historico-comandos.txt`  
- [ ] `atividade.md5` (hash do arquivo markdown)  
- [ ] `historico-comandos.md5` (hash do arquivo de histórico)

Nome dos arquivos da entrega final devem seguir esse padrão:

- `atividade-linux-NOME-SOBRENOME.md`  
- `historico-linux-NOME-SOBRENOME.txt`  
- `atividade.md5`  
- `historico-comandos.md5`

Se estiver tudo certo, envie os arquivos solicitados.

Bom treino.  
