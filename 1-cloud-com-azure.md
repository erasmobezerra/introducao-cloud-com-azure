## ☁️ Explorando a Computação em Nuvem com Microsoft Azure

A computação em nuvem representa uma mudança fundamental na forma como recursos de TI são consumidos. Em vez de depender de infraestrutura física local, empresas e usuários podem acessar serviços sob demanda pela internet. O Microsoft Azure é uma das plataformas líderes nesse setor, oferecendo uma gama de soluções para diferentes necessidades.

---

### 🏗️ Modelos de Implantação em Nuvem

A escolha do modelo de nuvem depende dos requisitos de segurança, controle e escalabilidade:

- **Nuvem Pública**: Os recursos são hospedados por provedores como a Microsoft e compartilhados entre múltiplos clientes. É ideal para startups e empresas que buscam agilidade e redução de custos. Exemplo: hospedagem de um site institucional no Azure App Service.

- **Nuvem Privada**: A infraestrutura é dedicada a uma única organização, podendo ser hospedada internamente ou por terceiros. É comum em setores regulados, como bancos e hospitais, que exigem maior controle sobre dados.

- **Nuvem Híbrida**: Combina os dois modelos, permitindo que dados sensíveis fiquem na nuvem privada enquanto aplicações menos críticas operam na nuvem pública. Exemplo: uma empresa que mantém seu banco de dados de clientes em uma VM privada e usa o Azure para análise de dados em larga escala.

---

### 💸 CapEx vs. OpEx: Mudança no Modelo de Investimento

- **CapEx (Capital Expenditure)**: Refere-se ao investimento em ativos físicos, como servidores e data centers. Exige planejamento de longo prazo e manutenção constante.

- **OpEx (Operational Expenditure)**: Permite pagar apenas pelo que se usa, como serviços de armazenamento ou processamento em nuvem. Essa abordagem é mais flexível e favorece a inovação, pois reduz barreiras de entrada.

---

### Documentação oficial para consulta:

https://learn.microsoft.com/training/modules/describe-cloud-compute/2-introduction-cloud-compute 
https://learn.microsoft.com/training/modules/describe-cloud-compute/3-what-cloud-compute 
https://learn.microsoft.com/training/modules/describe-cloud-compute/5-define-cloud-models 
https://learn.microsoft.com/training/modules/describe-cloud-compute/5-define-cloud-models 

<br> <br>

# 🚀 Benefícios Estratégicos da Nuvem

Os benefícios estratégicos da nuvem vão muito além da economia de custos. Eles impactam diretamente a agilidade, segurança, escalabilidade e inovação das organizações, tornando a nuvem uma aliada essencial na transformação digital. Aqui estão os principais:


**Disponibilidade**

- A alta disponibilidade se concentra em garantir a disponibilidade máxima, independentemente de interrupções ou eventos que possam ocorrer
- O Azure é um ambiente de nuvem altamente disponível com garantias de tempo de atividade, dependendo do serviço. 
- Essas garantias fazem parte dos SLAs (Contratos de Nível de Serviço).
Escalabilidade

**Escalabilidade**

- A escalabilidade refere-se à capacidade de ajustar recursos para atender à demanda. 
- A capacidade de escalar significa que você poderá adicionar mais recursos para lidar melhor com o aumento da demanda.
- Com a escala vertical, se você estivesse desenvolvendo um aplicativo e precisasse de mais capacidade de processamento, poderia escalar verticalmente para adicionar mais CPUs ou RAM à máquina virtual. 

**Elasticidade**

- Com a elasticidade, se você experimentasse um salto repentino acentuado na demanda, seus recursos implantados poderiam ser expandidos (automaticamente ou manualmente).
- Por exemplo, você pode adicionar máquinas virtuais ou contêineres por meio da expansão. 
- Da mesma forma, se houver uma queda significativa na demanda, os recursos implantados poderão ser reduzidos horizontalmente (de maneira automática ou manual).

**Confiabilidade**

- Devido ao design descentralizado, a nuvem naturalmente dá suporte a uma infraestrutura confiável e resiliente. 
- Com um design descentralizado, a nuvem permite que você tenha recursos implantados em várias regiões do mundo.
- Com essa escala global, mesmo que ocorra um evento catastrófico em uma região, as outras regiões ainda estarão em funcionamento. 
Previsibilidade
- A previsibilidade na nuvem permite que você avance com confiança, seja no desempenho ou no custo. Ambas são influenciadas pelo Microsoft Azure Well-Architected Framework. 

**Segurança**

- A nuvem oferece ferramentas de segurança que atendem às necessidades dos clientes mas, é importante lembrar que a implementação de muitas delas devem ser realizadas pelo cliente. 
- Se você quiser o controle máximo da segurança, a infraestrutura como serviço fornecerá recursos físicos, mas permitirá que você gerencie os sistemas operacionais e o software instalado, incluindo aplicação de patches e manutenção. 
- Se você quiser que a aplicação de patches e a manutenção sejam tratadas automaticamente, as implantações de plataforma como serviço ou software como serviço podem ser as melhores estratégias de nuvem para você.

**Governança**

- A auditoria baseada em nuvem ajuda a sinalizar qualquer recurso que esteja fora de conformidade com seus padrões corporativos e fornece estratégias de mitigação
- Dependendo do seu modelo operacional, patches de software e atualizações também podem ser aplicados automaticamente, o que ajuda na governança e na segurança.
- Ao estabelecer uma presença de governança o mais cedo possível, você poderá manter sua presença de nuvem atualizada, protegida e bem gerenciada.


**Gerenciabilidade**

Um dos principais benefícios da computação em nuvem são as opções de capacidade de gerenciamento. Há dois tipos de capacidade de gerenciamento para computação em nuvem que você aprenderá nesta série e ambos trazem excelentes benefícios.

O gerenciamento da nuvem diz respeito a gerenciar seus recursos de nuvem. Por exemplo:
- Escalar automaticamente a implantação de recursos com base na necessidade.
- Implantar recursos com base em um modelo pré-configurado, removendo a necessidade de configuração manual.

O gerenciamento na nuvem diz respeito à maneira de gerenciar seu ambiente de nuvem e seus recursos. Por exemplo:
- Por meio de um portal da Web.
- Usando uma interface de linha de comando.
- Usando APIs.
- Usando o PowerShell.

<br> <br>

# Acordo de Nível de Serviço (SLA)

O Acordo de Nível de Serviço (SLA) é um compromisso formal entre o provedor de serviços de nuvem (como o Microsoft Azure) e o cliente, que define os níveis mínimos de qualidade, disponibilidade e desempenho que o serviço deve oferecer.

![alt text](image.png)

## 📜 O que o SLA garante?

- **Disponibilidade**: Percentual de tempo em que o serviço estará acessível e funcional. Por exemplo, um SLA de 99,9% significa que o serviço pode ficar indisponível por no máximo 43 minutos por mês.
- **Desempenho**: Tempo de resposta, capacidade de processamento e escalabilidade.
- **Suporte**: Tempo de resposta para chamados técnicos e canais de atendimento.
- **Compensações**: Se o SLA não for cumprido, o cliente pode receber créditos ou descontos conforme as políticas do provedor.

## 📌 Por que o SLA é importante?

- Ajuda a **avaliar riscos** e escolher o serviço mais adequado para aplicações críticas.
- Garante **transparência** entre cliente e provedor.
- Serve como base para **auditorias e conformidade** com normas como ISO, LGPD e PCI-DSS.


## 🖥️ Máquinas Virtuais e SLA: Garantia de Disponibilidade

A relação entre o Acordo de Nível de Serviço (SLA) da Azure e a criação de máquinas virtuais (VMs) é fundamental para garantir a disponibilidade e a confiabilidade das suas aplicações. Em essência, o SLA define o nível de compromisso que a Microsoft oferece sobre o tempo de atividade das VMs, e você, como usuário, precisa configurar suas VMs de forma que elas se alinhem a esse compromisso para que possa se beneficiar da garantia.

- **VM única com disco premium**: Oferece SLA de 99,9%, adequada para aplicações não críticas. Se você usa discos padrão, a Microsoft não garante o tempo de atividade da VM. Esse percentual de 99,9% significa que sua VM não deve ficar indisponível por mais de 8 horas e 45 minutos em um ano inteiro. É uma boa opção para ambientes de desenvolvimento ou teste, que não exigem alta disponibilidade.

- **Conjunto de disponibilidade (Availability Set)**: Agrupa VMs em diferentes racks físicos, protegendo contra falhas de hardware e atualizações simultâneas. SLA de 99,95%. Para cargas de trabalho de produção ou aplicações críticas, um SLA de 99,95% é mais adequado. Para alcançar esse nível, você precisa colocar suas VMs em um conjunto de disponibilidade (Availability Set). Ao fazer isso, a Azure garante que as VMs desse conjunto estarão em domínios de falha e de atualização separados. Isso protege suas aplicações contra falhas em um único servidor ou em um rack inteiro, bem como contra interrupções causadas por manutenções agendadas

- **Zonas de disponibilidade (Availability Zones)**: Distribui VMs entre diferentes data centers dentro da mesma região, garantindo redundância geográfica. SLA de 99,99%, ideal para aplicações críticas como sistemas bancários ou plataformas de e-commerce. Para se qualificar para isso, você deve implantar suas VMs em zonas de disponibilidade (Availability Zones). Essas zonas são locais físicos e independentes dentro de uma mesma região do Azure, com energia, resfriamento e redes próprios. Se você distribuir suas VMs entre pelo menos duas zonas de disponibilidade, uma falha em uma zona não afetará as VMs nas outras.

<br> <br>

# ☁️ Principais modelos de serviços de nuvem

Os Serviços de nuvem são recursos de tecnologia — como servidores, armazenamento, bancos de dados, redes, software e inteligência artificial — que são entregues pela internet, sob demanda, geralmente em modelo de pagamento conforme o uso.

Em vez de manter servidores físicos e infraestrutura local, empresas e usuários podem acessar esses serviços de forma remota, escalável e segura, por meio de provedores como Microsoft Azure, Amazon Web Services (AWS) e Google Cloud Platform (GCP).

Dito isso, existem três principais modelos de serviços de nuvem no mercado: IaaS – Infraestrutura como Serviço, PaaS – Plataforma como Serviço e SaaS – Software como Serviço.

![alt text](image-1.png)

### 🏗️ IaaS – Infraestrutura como Serviço

Crie uma infraestrutura de TI com pagamento conforme o uso, alugando servidores, máquinas virtuais, armazenamento, redes e sistemas operacionais de um provedor de nuvem.

- O serviço de nuvem mais **flexível**
- Você **configura e gerencia** o hardware para seu aplicativo

### 🧪 PaaS – Plataforma como Serviço

Fornece um ambiente para a **criação, teste e implantação** de aplicativos de software, sem a necessidade de gerenciar a infraestrutura subjacente.

- Focado no **desenvolvimento de aplicativos**
- O **gerenciamento da plataforma** é realizado pelo provedor de nuvem

### 🧑‍💻 SaaS – Software como Serviço

Os usuários se conectam e usam aplicativos baseados em nuvem pela Internet — como Microsoft Office 365, email e calendários.

- Modelo de preço de **pagamento conforme o uso**
- Os usuários pagam pelo software que utilizam em um **modelo de assinatura**

<br> <br>

# 🔐 Responsabilidade Compartilhada na Nuvem

A responsabilidade compartilhada é um modelo que define **quem cuida de quê** entre o **cliente** e o **provedor de nuvem** (como o Microsoft Azure). Essa divisão varia conforme o tipo de serviço contratado: **IaaS**, **PaaS** ou **SaaS**.

Essa divisão de responsabilidades evita falhas por má configuração, ajuda a entender os limites de atuação de cada parte e facilita auditorias e conformidade com normas como LGPD, ISO 27001 e HIPAA.

![alt text](image-2.png)

### 🏗️ IaaS – Infraestrutura como Serviço

Neste modelo, o provedor oferece a infraestrutura básica (servidores, rede, armazenamento), e o cliente é responsável por configurar e gerenciar o restante.

**Responsabilidades do cliente:**
- Sistema operacional
- Aplicações
- Configuração de rede
- Controle de acesso
- Proteção de dados e backups

**Responsabilidades do provedor:**
- Infraestrutura física
- Virtualização
- Armazenamento e rede
- Segurança física dos data centers

---

### 🧪 PaaS – Plataforma como Serviço

O provedor gerencia a plataforma completa, e o cliente foca no desenvolvimento e operação dos aplicativos.

**Responsabilidades do cliente:**
- Código da aplicação
- Dados e lógica de negócio
- Configuração de autenticação

**Responsabilidades do provedor:**
- Sistema operacional
- Middleware e banco de dados
- Infraestrutura e escalabilidade

---

### 🧑‍💻 SaaS – Software como Serviço

O provedor entrega o software pronto para uso, e o cliente apenas gerencia o acesso e os dados inseridos.

**Responsabilidades do cliente:**
- Gerenciamento de usuários
- Dados armazenados
- Controle de acesso

**Responsabilidades do provedor:**
- Aplicação e sistema operacional
- Infraestrutura completa
- Segurança, conformidade e disponibilidade

<br> <br>

# 🖥️ Criando Máquinas Virtuais no Azure

Máquinas Virtuais (VMs) no Azure são ambientes computacionais que simulam um computador físico, permitindo executar sistemas operacionais e aplicações de forma isolada e escalável. Elas são ideais para hospedar servidores, testar softwares ou migrar cargas de trabalho locais para a nuvem.

No portal do Azure, é possível criar uma VM em poucos passos:
- Escolher o sistema operacional (Windows ou Linux).
- Definir tamanho, região e tipo de disco.
- Configurar rede, segurança e autenticação.
- Após a criação, a VM pode ser acessada remotamente via RDP ou SSH.

Esse processo oferece flexibilidade, alta disponibilidade e controle sobre o ambiente virtual, sem a necessidade de manter infraestrutura física.

🔗 Saiba mais: [Guia oficial da Microsoft](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)


<br> <br>

# 🗄️ Criando um Banco de Dados SQL do Azure

O Banco de Dados SQL do Azure é uma solução de banco de dados relacional baseada na tecnologia do SQL Server, oferecida como serviço (PaaS). Ele permite armazenar, consultar e gerenciar dados com alta disponibilidade, escalabilidade automática e segurança integrada.

Ao criar um banco de dados SQL no portal do Azure, você:
- Define o nome do servidor lógico e do banco.
- Escolhe a camada de desempenho (DTU ou vCore).
- Configura regras de firewall e autenticação.
- Após a criação, pode conectar-se ao banco via ferramentas como SQL Server Management Studio (SSMS) ou Visual Studio.

Essa abordagem elimina a necessidade de gerenciar hardware ou instalar software, permitindo foco total na aplicação e nos dados.

🔗 Saiba mais: [Guia oficial da Microsoft](https://learn.microsoft.com/pt-br/azure/azure-sql/database/single-database-create-quickstart?view=azuresql&tabs=azure-portal)

