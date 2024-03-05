# Product Backlog
| ID  | Priority | As the user ...                      | I want ...                                      | So that...                                          | Estimate (hours) | Status |
|-----|----------|--------------------------------------|-------------------------------------------------|-----------------------------------------------------|------------------|--------|
| 1   | High     | All users                            | to login                                        | I have access to the system                         | 3                | Todo   |
| 2   | High     | Manager                              | to create new projects                          | I have a new space to work                         | 2                | Todo   |
| 3   | High     | Manager/Team leader                  | To invite users to projects                     | the users can work on the project                  | 1                | Todo   |
| 4   | High     | Manager                              | to invite clients to the system                 | they can see the work being done                   | 1                | Todo   |
| 5   | High     | All users                            | to make sure data is protected                  | Important information is secure                    | 7                | Todo   |
| 6   | High     | Client                               | to see all the projects I have access to       | I can see the work being done                      | 3                | Todo   |
| 7   | High     | Manager                              | to generate reports on project performance and resource utilization | I can analyze project data and identify areas for improvement | 3                | Todo   |
| 8   | High     | Team Leader                          | to collaborate with other team members on tasks and projects | I can facilitate teamwork and communication within my team | 2                | Todo   |
| 9   | High     | Employee                             | to view assigned tasks and their deadlines     | I am aware of my responsibilities and can plan my work accordingly | 2                | Todo   |
| 10  | High     | Employee                             | to update task progress and submit completed tasks | I can track my own progress and contributions to the project | 3                | Todo   |
| 11  | High     | Client                               | to communicate with the consulting team through the system | I can easily share feedback, ask questions, and raise any concerns | 3                | Todo   |
| 12  | High     | Manager                              | to create new proposals for the client         | I fund the project                                 | 2                | Todo   |
| 13  | High     | Client                               | to accept proposals                             | I can begin the work                               | 1                | Todo   |
| 14  | Medium   | All users                            | to be able to access the system from any device with an internet connection | I can work on projects and stay informed regardless of location | 1                | Todo   |
| 15  | Medium   | Client                               | to be able to approve deliverables and sign off on project milestones | I can make sure they are following my demands      | 4                | Todo   |
| 16  | Medium   | All Users                            | to be able to search for projects, tasks, and documents | I can easily find the information I need to complete my work | 5                | Todo   |
| 17  | Medium   | Manager                              | to have an overview of all ongoing projects and their progress | I can make informed decisions about resource allocation and project priorities | 1                | Todo   |
| 18  | Medium   | Manager                              | to be able to assign tasks and track their completion status | I can ensure that all project tasks are assigned and completed on time | 2                | Todo   |
| 19  | Medium   | Manager                              | to be able to communicate with team members and clients through the system | I can collaborate effectively and keep everyone on the same page | 4                | Todo   |
| 20  | Medium   | Client                               | to monitor project progress and receive regular updates | I am aware of the status of my project and confident in its successful completion | 4                | Todo   |
| 21  | Medium   | Client                               | to access relevant project documents and reports | I have transparency into the progress and outcomes of the project | 4                | Todo   |
| 22  | Low      | All Users                            | to receive notifications about important project updates and deadlines | I am aware of any changes or deadlines that may impact me | 1.5              | Todo   |
| 23  | Low      | Team Leader                          | to be able to share documents and resources with team members | I can ensure that everyone has access to the information they need | 3                | Todo   |
| 24  | Low      | Employee                             | to communicate with team members and managers through the system | I can ask questions, report issues, and stay informed about project updates | 4                | Todo   |


# Requisitos Não Funcionais
| RNF ID | Requisito não funcional | Especificação | Características |
|--------|--------------------------|---------------|-----------------|
| 1      | Usabilidade              | Garantir uma interface intuitiva para facilitar a utilização do sistema. | O sistema deve permitir que os utilizadores completem as suas tarefas com facilidade e eficiência |
| 2      | Performance              | Assegurar que o sistema seja rápido e responsivo, mesmo com grandes volumes de dados e utilizadores simultâneos. | O sistema deve ser capaz de lidar com até 1000 utilizadores simultâneos sem degradação significativa do desempenho, também o tempo de resposta para ações comuns deve ser inferior a 2 segundos |
| 3      | Escalabilidade           | Projetar o sistema de forma que possa escalar facilmente para lidar com o crescimento da empresa e o aumento na demanda de clientes. | O sistema deve ser capaz de escalar horizontalmente para lidar com um aumento significativo dos clientes, a arquitetura do sistema deve também ser de suportar a adição de novos servidores |
| 4      | Compatibilidade          | Certificar-se que o sistema seja compatível com diferentes dispositivos e navegadores, para garantir uma experiência consistente em todas as plataformas. | O sistema deve ser compatível com as últimas versões dos navegadores mais populares, como Google Chrome, Firefox, etc. O sistema deve ser responsivo e compatível com dispositivos desktop, tablets e smartphones. |
| 5      | Segurança                | Implementar medidas de segurança para proteger o sistema contra ameaças externas. | Todos os dados transmitidos entre cliente e servidor devem ser criptografados, deve existir um sistema de controlo de acesso para garantir que apenas utilizadores autorizados tenham acesso às informações sensíveis, o sistema deve também registar todas as atividades dos utilizadores, incluindo tentativas de acesso não autorizadas |
| 6      | Manutenção               | Facilitar a manutenção e atualização do sistema, garantindo que novas funcionalidades possam ser adicionadas e problemas possam ser corrigidos de forma eficiente. | Deve ser possível aplicar atualizações de software sem interromper a operação do sistema, deve existir ferramentas para monitorizar em tempo real para detetar problemas de desempenho e disponibilidade |

