# CLASSES

**Escola Professional de Informática (Gui 26-11)** -> Nome da Escola, Número da Escola, Composto por vários cursos(ArrayList de Cursos), Localização, Diretor da Escola, Contactos da Escola

**Curso (Gui 26-11)** -> Código de Curso; Composto por várias disciplinas(ArrayList de Disciplinas),Provas de Ingresso, Nome, Duração em horas, Média do Último Colocado, data de início, data de fim, alunos(ArrayList de Alunos).

***

**Disciplina (João 26-11)** -> Número da disciplina, Nome, Alunos Inscritos (ArrayList de Aluno), Professores que lecionam(ArrayList de Professores), Frequencias(ArrayList de Frequencias)

**ProvasDeIngresso (João 26-11)** -> Provas de Ingresso(ArrayList de Strings), e/ou(String)
***
**Pessoa (Gui 26-11)** ->  Nome, Contactos, Local de Origem, email, data de nascimento(para a partir daí calcular a idade)

**Aluno EXTENDS Pessoa (Gui 26-11)** -> Número de aluno, MédiaDasDisciplinas(ArrayList de MediaDisciplina), Média de Entrada

**Professor EXTENDS Pessoa (João 26-11)** -> Número de Professor, Rating, Disciplinas que Leciona(ArrayList de Disciplinas)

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
1. Mostrar dados sobre o diretor (incluindo as disciplinas que leciona, caso lecione?); (A implementar na classe Escola, percorrendo os curos e em cada curso as disciplinas e vendo se leciona algumas...Se sim, devolver a ArrayList com os nomes das disciplinas)
2. Alterar diretor (Removendo o antigo automaticamente); ((A implementar na classe Escola)
3. Modificar dados sobre o diretor (A implementar na classe Escola);

**Cursos: (Gui 10-12)**
1. Qual foi o curso mais frequentado? (A implementar na classe Escola)
2. Pesquisar curso por palavra contida no nome ; (A implementar na classe Escola)
3. Qual o curso com uma maior carga horária? (A implementar na classe Escola)
4. Dado o nome do curso, mostrar as suas provas de ingresso e média do último colocado e a sua duração; (A implementar na classe Escola)
5. Dado o nome do curso, mostrar todos os professores que lecionam disciplinas desse curso; (A implementar na classe Escola)

**Disciplinas: (Cláudio 10-12)**
1. Qual a disciplina com a frequência mais longa? (A implementar na classe Disciplina)
2. Descobrir quais são os professores de determinadas disciplinas, dando o nome das mesmas; (A implementar na classe Disciplina)
4. Mostrar os alunos inscritos em cada disciplina; (A implementar na classe Disciplina)
5. Mostrar disciplinas dada parte do nome; (A implementar na classe Disciplina)

**Frequências: (Tiago 10-12)**
1. Listar Frequências criadas, dado o nome da disciplina; (A implementar na classe Frequência)
2. Dado um ID de uma frequência, mostrar toda a frequência; (A implementar na classe Frequência)
3. Dado o ID de uma frequência, mostrar a pergunta com maior cotação; (A implementar na classe Frequência)
4. Mostrar frequências por nível de dificuldade; (A implementar na classe Frequência)

**Professores: (João 10-12)**
1. Quantas disciplinas lecionou determinado professor? (A implementar na classe Professor)
2. Qual o professor que lecionou mais disciplinas? (A implementar na classe Professor)
3. Quais são os professores deslocados? (A implementar na classe Professor)
4. Pesquisar professor por palavra contida no nome; (A implementar na classe Professor)
5. Qual é o professor com melhor ranking? (A implementar na classe Professor)
6. Qual o professor mais velho e o mais novo? (A implementar na classe Professor)

**Alunos: (Gui 10-12)**
1. Quais os alunos que moram na cidade onde a escola está localizada? (A implementar na classe Aluno)
2. Pesquisar alunos por palavra contida no nome; (A implementar na classe Aluno)
3. Qual o aluno mais velho e o mais novo? (A implementar na classe Aluno)
4. Qual o aluno com melhor média? (A implementar na classe Aluno)
5. Aluno com melhor nota numa dada frequência? (A implementar na classe Aluno)
6. Aluno mais velho e mais novo? (A implementar da Classe Aluno, depois de elaborar função q calcule a idade)