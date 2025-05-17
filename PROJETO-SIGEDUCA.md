Welcome to the An-lise-de-protejo-de-software wiki!

                                       Atualização do sistema Sigeduca 

Um dos principais problemas do sistema Sigeduca é a dificuldade que os usuários enfrentam para acessar informações dos alunos, como CPF, ano em que estão cursando, nomes dos pais, entre outros dados. Embora essas informações estejam disponíveis no sistema, elas estão dispersas em diferentes menus, o que obriga o usuário a navegar por várias telas para obter todos os dados necessários.

A solução proposta é tornar o acesso mais intuitivo e centralizado, integrando as informações em um único menu. Esse novo menu reuniria todos os dados do aluno — como CPF, nomes dos pais, nível de escolaridade, endereço, código do aluno, número do INEP, entre outros —, facilitando a visualização e tornando o uso do sistema mais eficiente.
Requisitos Funcionais (em formato de histórias de usuário)

1 Visualização unificada de dados do aluno
Como usuário do sistema (secretário, gestor ou professor), quero visualizar todas as informações do aluno (CPF, nome, nome dos pais, escolaridade, endereço, código do aluno, INEP) em um único menu, para agilizar meu trabalho e evitar buscas em múltiplas telas.

2 Consulta por múltiplos filtros
Como usuário do sistema, quero poder buscar alunos usando diferentes filtros (nome, CPF, ano letivo, escola, nome dos responsáveis), para localizar registros com mais eficiência.

3.Edição e atualização de dados cadastrais
Como administrador escolar, quero poder editar e atualizar os dados cadastrais dos alunos diretamente pela interface, para manter o sistema sempre com informações atualizadas.

4.Registro de matrícula e rematrícula
Como funcionário da secretaria, quero registrar matrículas e rematrículas dos alunos de forma rápida, garantindo o histórico acadêmico e evitando duplicidades.

5.Geração de relatórios personalizados
Como gestor educacional, quero gerar relatórios personalizados com informações dos alunos, turmas e escolas, para apoiar a tomada de decisões e prestação de contas.

6.Controle de acesso por perfil de usuário
Como administrador do sistema, quero definir diferentes permissões de acesso para professores, gestores, secretários e técnicos, garantindo a segurança e privacidade das informações.

7.Integração com outros sistemas (ex: INEP, Secretaria de Educação)
Como gestor, quero que o Sigeduca integre dados com outros sistemas oficiais, como o INEP, para evitar retrabalho e manter os dados sincronizados com bases governamentais.

8.Histórico escolar detalhado
Como professor ou gestor, quero consultar o histórico escolar completo de um aluno, incluindo notas, frequência e movimentações entre escolas, para acompanhar seu desempenho.

 Requisitos Não Funcionais (alto nível)


1.Usabilidade
A interface deve ser intuitiva, com menus claros, agrupamento lógico de informações e responsividade para diferentes tamanhos de tela (inclusive tablets).

2.Desempenho
O sistema deve permitir consultas e carregamentos de dados em menos de 2 segundos para usuários com conexão comum de internet.

3.Segurança
Dados dos alunos devem ser protegidos por criptografia e autenticação segura.
Implementação de controle de acesso baseado em perfis.

4.Disponibilidade
O sistema deve estar disponível 99% do tempo útil, com manutenção preferencialmente fora do horário comercial.

5.Escalabilidade
A arquitetura do sistema deve permitir expansão para novas escolas, regiões ou redes educacionais sem reestruturação significativa.

6,Compatibilidade
O Sigeduca deve funcionar nos principais navegadores (Chrome, Firefox, Edge) e estar acessível via desktop e dispositivos móveis.


Organograma de Negócio do Sistema Sigeduca

1.	Gestão Geral
	Administrador do Sistema ( 1) 
	Definir perfis de usuário e permissões
	Gerenciar integrações com outros sistemas
	Monitorar disponibilidade e desempenho
	Supervisionar atualizações e manutenção

2.	Desenvolvimento e Manutenção
	Equipe de TI/Desenvolvimento
	Implementar melhorias na interface
	Garantir segurança e criptografia
	Realizar atualizações
	Gerenciar escalabilidade

3.	Operações e Suporte
	Equipe de Suporte Técnico
	Auxiliar usuários
	Treinar secretários, professores e gestores
	Gerenciar registros de matrícula
	Apoiar na geração de relatórios

4.	Usuários Finais
	Secretários e Funcionários Administrativos
	Registrar matrículas/rematrículas
	Acessar informações centralizadas
	Professores
	Consultar histórico escolar detalhado
	Gestores Educacionais
	Gerar relatórios
	Analisar dados
	Gestores de Sistema
	Controlar acessos
	Garantir integração com outros sistemas

5.	Segurança e Compliance
	Especialistas em Segurança da Informação
	Implementar criptografia
	Garantir privacidade e proteção de dados




