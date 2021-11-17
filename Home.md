# CLASSES

**Escola Professional de Informática (Gui 26-11)** -> Número da Escola, Composto por vários cursos(ArrayList de Cursos), Localização, Diretor da Escola, Professores que fazem parte da Escola(ArrayList de Professores), Contactos da Escola

**Curso (Gui 26-11)** -> Código de Curso; Composto por várias disciplinas(ArrayList de Disciplinas),Disciplinas de Ingesso(ArrayList de Disciplinas), Nome, Duração em horas, Média do Último Colocado, data de início, data de fim, alunos(ArrayList de Alunos).

***

**Disciplina (João 26-11)** -> Número da disciplina, Nome, Alunos Inscritos (ArrayList de Aluno), Professores que lecionam(ArrayList de Professores), Frequencias(ArrayList de Frequencias)

**ProvasDeIngresso (João 26-11)** -> Nome, Código, Disciplinas (ArrayList de Strings), e/ou(String)
***
**Pessoa (Gui 26-11)** ->  Nome, telefone, Local de Origem, email, data de nascimento(para a partir daí calcular a idade)

**Aluno EXTENDS Pessoa (Gui 26-11)** -> Número de aluno, ano de escolaridade, Media no momento(Média das "média" de MediaAtual)

**Professor EXTENDS Pessoa (Gui 26-11)** -> Número de Professor, Rating

**Diretor EXTENDS Pessoa (Gui 26-11)** -> Anos de serviço, Formação Académica
***
**MédiaDisciplina (Tiago 26-11)** -> Média, disciplina, notas(ArrayList de Resultados) 

**Resultado (Cláudio 26-11)** -> Frequência, nota 

**Contactos (Tiago 26-11)** -> ArrayList de Telefone, email

**Telefone (Tiago 26-11)** -> Número, tipo

**Frequência (Cláudio 26-11)** -> ID, Disciplina, Data da Frequência, Professor que a fez, Nº de Perguntas, Perguntas(ArrayList de Perguntas), Nível de dificuldade

**Perguntas (Cláudio 26-11)** -> Número, Cotação, Texto

***
# OBJETICOS NA MAIN

**Fundamental:**

**Para Aluno(Tiago 10-12)/Curso(Cláudio 10-12)/Professor(Gui 10-12)**

1 – Criar aluno/curso/professor; 

2 – Consultar todos os aluno/curso/professor; (Mostrando os respetivos dados)

3 – Modificar um aluno/curso/professor;

4 – Apagar um aluno/curso/professor;

**Extra:**

**Escola Profissional de Informática: (João 10-12)** 
1. Mostrar todos os cursos dessea Escola;
2. Pesquisar curso por palavra contida no nome;
3. Mostrar dados sobre o diretor (incluindo as disciplinas que leciona, caso lecione?);

**Cursos: (Gui 10-12)**
1. Qual foi o curso mais frequentado?
2. Pesquisar curso por palavra contida no nome ;
3. Qual o curso com uma maior carga horária?
4. Dado o nome do curso, mostrar as suas provas de ingresso e média do último colocado e a sua duração;
5. Dado o nome do curso, mostrar todos os professores que lecionam disciplinas desse curso;

**Disciplinas: (Cláudio 10-12)**
1. Qual a disciplina com a frequência mais longa?
2. Descobrir quais são os professores de determinadas disciplinas;
4. Mostrar os alunos inscritos em cada disciplina;
5. Mostrar disciplinas dada parte do nome;

**Frequências: (Tiago 10-12)**
1. Listar Frequências criadas, dado o nome da disciplina;
2. Dado um ID de uma frequência, mostrar toda a frequência;
3. Dado o ID de uma frequência, mostrar a pergunta com maior cotação;
4. Mostrar frequências por nível de dificuldade;

**Professores: (João 10-12)**
1. Qual o professor que lecionou mais cursos?
2. Quais são os professores deslocados?
3. Pesquisar professor por palavra contida no nome;
4. Qual é o professor com melhor ranking?
5. Qual o professor mais velho e o mais novo?

**Alunos: (Gui 10-12)**
1. Quais os alunos que moram na cidade onde a escola está localizada?
2. Pesquisar alunos por palavra contida no nome;
3. Qual o aluno mais velho e o mais novo?
4. Qual o aluno com melhor média?
5. Aluno com melhor nota numa dada frequência?