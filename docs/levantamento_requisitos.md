 

#### **Título do Projeto**  
Sistema de Agendamento Online para o Studio Bruna Furtado  

---

### **Problema Identificado**  
- Os clientes enfrentam dificuldades para agendar serviços, pois o processo atual (ligação ou mensagens) é demorado.  
- Os profissionais têm problemas para organizar suas agendas, resultando em conflitos ou horários ociosos.  
- O salão busca oferecer uma experiência mais moderna e prática para se diferenciar no mercado.  

---

### **Justificativa**  
- **Ganho de eficiência:** Melhorar a organização das agendas e o processo de agendamento permitirá maior produtividade dos profissionais e uma experiência mais prática para os clientes.  

---

### **Objetivos do Projeto**  
- Aumentar a taxa de ocupação dos horários disponíveis para **90%**.  
- Reduzir o tempo médio de agendamento, eliminando a necessidade de ligações ou mensagens.  
- Modernizar a experiência do cliente, oferecendo um sistema prático e intuitivo.  

---

### **Escopo**  
- **Incluído:**  
  - Sistema de agendamento online para clientes.  
  - Gestão de agendas para profissionais.  
- **Excluído:**  
  - Integração com redes sociais.  
  - Sistemas de pagamento online.  

---

### **Requisitos Funcionais**  

#### **Funcionalidades principais:**  
1. Agendamento, cancelamento e reagendamento de serviços.  
2. Escolha de profissionais e horários disponíveis.  
3. Notificações automáticas para lembretes de agendamento (via SMS ou e-mail).  

#### **Funcionalidades secundárias:**  
1. Histórico de serviços realizados pelos clientes.  
2. Botão de "Ajuda" para redirecionar ao WhatsApp do salão.  

---

### **Requisitos Não Funcionais**  
1. **Desempenho:** O sistema deve carregar páginas em menos de 2 segundos.  
2. **Disponibilidade:** O sistema deve estar disponível 99,9% do tempo.  
3. **Acessibilidade:** O sistema deve ser fácil de usar para pessoas com pouca familiaridade com tecnologia.  

---

### **Critérios de Aceitação**  
1. **Notificações:** O sistema deve enviar um lembrete automático por SMS ou e-mail um dia antes do agendamento.  
2. **Agendamento:** O sistema deve permitir que o cliente selecione um serviço, um profissional e um horário, e confirme o agendamento.  
3. **Histórico:** O cliente deve poder visualizar uma lista de serviços realizados, com data e profissional responsável.  

---

### **Riscos e Premissas**  
- **Riscos:** Dependência de serviços externos para envio de notificações (ex.: SMS).  
- **Premissas:**  
  - Os clientes terão acesso à internet para usar o sistema.  
  - Os profissionais e clientes estarão dispostos a adotar o sistema.  

---

### **Modelagem dos Dados**  

#### **Entidades principais:**  
1. **User (Cliente):**  
   - Atributos: Nome, e-mail, telefone, histórico de serviços.  

2. **Service (Serviço):**  
   - Atributos: Nome, descrição, duração, preço.  

3. **Professional (Profissional):**  
   - Atributos: Nome, especialidade, agenda.  

4. **Appointment (Agendamento):**  
   - Atributos: Cliente, serviço, profissional, data/hora, observação.  

#### **Relacionamentos:**  
- Um cliente pode ter vários agendamentos.  
- Um profissional pode atender vários agendamentos.  
- Um serviço pode ser associado a vários agendamentos.  

---

### **Diagramas de Fluxo de Estado**  

#### **Fluxo de Estados do Agendamento**  
```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed: Cliente confirma após notificação
    Confirmed --> Completed: Serviço realizado
    Pending --> Canceled: Cancelado até 24h antes da data marcada
    Confirmed --> Canceled: Cancelado até 24h antes da data marcada
    Completed --> [*]
    Canceled --> [*]
```

---

### **Próximos Passos**  
1. **Validação:**  
   - Revisar o levantamento de requisitos com as partes interessadas (clientes e profissionais).  
   - Criar protótipos simples (wireframes) para validar a usabilidade do sistema.  

2. **Planejamento Técnico:**  
   - Definir as tecnologias e ferramentas a serem utilizadas (ex.: framework para notificações).  
   - Planejar o desenvolvimento do MVP (Produto Mínimo Viável).  

3. **Desenvolvimento e Testes:**  
   - Implementar as funcionalidades principais e realizar testes com um grupo piloto.  
   - Coletar feedback e iterar com base nas necessidades reais dos usuários.  

4. **Lançamento:**  
   - Lançar o sistema oficialmente e monitorar o uso para melhorias contínuas.  

---

Se precisar de ajustes ou quiser aprofundar algum ponto, é só avisar! 😊