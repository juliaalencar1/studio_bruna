### Documento de Definição de Tecnologias e Arquitetura  

#### **Título do Projeto**  
Sistema de Agendamento Online para o Studio Bruna Furtado  

---

### **Arquitetura Geral**  
- **Arquitetura:** MVC (Model-View-Controller)  
  - Organiza o sistema em camadas claras (Model, View e Controller), facilitando a manutenção e o desenvolvimento.  
  - Adequado para projetos com complexidade moderada e equipes pequenas ou médias.  

---

### **Linguagem Principal (Back-end)**  
- **Linguagem:** PHP  
  - Escolhida por sua simplicidade, ampla documentação e integração com frameworks MVC.  

---

### **Framework Back-end**  
- **Framework:** CodeIgniter  
  - Leve e simples, ideal para projetos com requisitos moderados.  
  - Suporte nativo para a arquitetura MVC.  

---

### **Banco de Dados**  
- **Banco de Dados:** MySQL  
  - Relacional, amplamente suportado e bem integrado com PHP e CodeIgniter.  
  - Ideal para sistemas de pequeno a médio porte.  

---

### **Hospedagem e Infraestrutura**  
- **Hospedagem:** Hospedagem Compartilhada (ex.: HostGator)  
  - Simples de configurar e suficiente para o escopo atual do projeto.  
  - Suporte nativo para PHP e MySQL.  

---

### **Autenticação e Autorização**  
- **Estratégia:** Sessions + Cookies  
  - Simples de implementar e bem integrado com PHP.  
  - Ideal para sistemas pequenos e médios, sem necessidade de escalabilidade distribuída.  

---

### **Observabilidade e Monitoramento**  
- **Ferramentas:** Nenhuma ferramenta de monitoramento será configurada inicialmente.  
  - Decisão tomada para reduzir a complexidade inicial do projeto.  

---

### **Deploy**  
- **Estratégia de Deploy:** Deploy Manual  
  - Simples e direto, ideal para o ambiente de hospedagem compartilhada.  
  - Requer atenção para evitar erros humanos durante o processo de publicação.  

---

### **Próximos Passos**  
1. **Configuração do Ambiente:**  
   - Configurar o ambiente de desenvolvimento local com PHP, MySQL e CodeIgniter.  
   - Preparar o ambiente de hospedagem compartilhada para receber o sistema.  

2. **Desenvolvimento Inicial:**  
   - Criar o boilerplate do projeto com CodeIgniter, incluindo as camadas MVC.  
   - Implementar as funcionalidades principais (agendamento, notificações, gestão de agendas).  

3. **Testes:**  
   - Realizar testes locais para validar as funcionalidades e corrigir possíveis erros.  

4. **Deploy:**  
   - Publicar o sistema no ambiente de hospedagem compartilhada.  

---

