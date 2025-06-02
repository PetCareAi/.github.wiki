<?xml version="1.0" encoding="UTF-8"?>
<petcare_ai_knowledge_base>
    <project_info>
        <name>PetCare AI</name>
        <version>1.0.0</version>
        <developer>Estevam Souza</developer>
        <description>Ecossistema completo de cuidados inteligentes para pets com Inteligência Artificial</description>
        <tagline>A plataforma mais avançada de cuidados inteligentes para pets</tagline>
        <mission>Revolucionar o cuidado com pets através de tecnologia e inteligência artificial, tornando mais fácil, eficiente e personalizado o cuidado com nossos companheiros</mission>
    </project_info>

    <ecosystem>
        <platforms>
            <platform>
                <name>Mobile App</name>
                <technology>React Native</technology>
                <target>Android &amp; iOS</target>
                <status>Ativo</status>
                <description>Aplicativo móvel completo para gerenciar pets em qualquer lugar</description>
            </platform>
            <platform>
                <name>Desktop App</name>
                <technology>Electron</technology>
                <target>Windows, Mac, Linux</target>
                <status>Ativo</status>
                <description>Aplicação desktop para gestão avançada e relatórios detalhados</description>
            </platform>
            <platform>
                <name>Web App</name>
                <technology>AstroJS PWA</technology>
                <target>Navegadores modernos</target>
                <status>Ativo</status>
                <description>Progressive Web App otimizada para uso web</description>
            </platform>
            <platform>
                <name>Website</name>
                <technology>ReactJS</technology>
                <target>Website institucional</target>
                <status>Ativo</status>
                <description>Site institucional e landing pages</description>
            </platform>
            <platform>
                <name>API RESTful</name>
                <technology>NestJS + Prisma + SQLite</technology>
                <target>Backend principal</target>
                <status>Ativo</status>
                <description>API principal que alimenta todo o ecossistema</description>
            </platform>
        </platforms>
    </ecosystem>

    <core_features>
        <ai_features>
            <feature>
                <name>Cardápios Personalizados</name>
                <description>Geração automática de cardápios semanais personalizados usando Gemini AI</description>
                <technology>Google Gemini 2.0 Flash</technology>
                <benefits>
                    <benefit>Nutrição otimizada para cada pet</benefit>
                    <benefit>Considera idade, peso, raça e necessidades especiais</benefit>
                    <benefit>Inclui horários e quantidades específicas</benefit>
                    <benefit>Lista alimentos permitidos e proibidos</benefit>
                </benefits>
            </feature>
            <feature>
                <name>Dicas de Cuidados Inteligentes</name>
                <description>Guias completos de cuidados gerados por IA baseados no perfil do pet</description>
                <technology>Google Gemini 2.0 Flash</technology>
                <benefits>
                    <benefit>Higiene e limpeza personalizada</benefit>
                    <benefit>Rotinas de exercício adequadas</benefit>
                    <benefit>Calendário de vacinação</benefit>
                    <benefit>Estimativas de custos mensais</benefit>
                </benefits>
            </feature>
            <feature>
                <name>Análise Comportamental</name>
                <description>Análise de padrões de humor e comportamento dos pets</description>
                <benefits>
                    <benefit>Identificação de mudanças comportamentais</benefit>
                    <benefit>Alertas de saúde preventivos</benefit>
                    <benefit>Relatórios de bem-estar</benefit>
                </benefits>
            </feature>
        </ai_features>

        <management_features>
            <feature>
                <name>Perfis Detalhados de Pets</name>
                <description>Cadastro completo com fotos, informações médicas e características</description>
                <data_points>
                    <point>Nome, tipo, raça, idade, peso</point>
                    <point>Gênero, cor, descrição</point>
                    <point>Fotos e documentos</point>
                    <point>Preferências alimentares</point>
                </data_points>
            </feature>
            <feature>
                <name>Controle de Atividades</name>
                <description>Registro detalhado de exercícios, brincadeiras e atividades</description>
                <tracking>
                    <item>Duração das atividades</item>
                    <item>Tipos de exercício</item>
                    <item>Frequência e consistência</item>
                    <item>Estatísticas de desempenho</item>
                </tracking>
            </feature>
            <feature>
                <name>Histórico Médico Completo</name>
                <description>Gestão completa de saúde e cuidados veterinários</description>
                <includes>
                    <item>Consultas e exames</item>
                    <item>Vacinações e vermifugação</item>
                    <item>Medicamentos e tratamentos</item>
                    <item>Lembretes e agendamentos</item>
                    <item>Custos e relatórios</item>
                </includes>
            </feature>
            <feature>
                <name>Acompanhamento de Humor</name>
                <description>Sistema visual de monitoramento emocional dos pets</description>
                <moods>
                    <mood emoji="😄" label="Muito Feliz" value="muito_feliz"/>
                    <mood emoji="😊" label="Feliz" value="feliz"/>
                    <mood emoji="😌" label="Calmo" value="calmo"/>
                    <mood emoji="😐" label="Neutro" value="neutro"/>
                    <mood emoji="😢" label="Triste" value="triste"/>
                    <mood emoji="😠" label="Irritado" value="irritado"/>
                </moods>
            </feature>
            <feature>
                <name>Controle Financeiro</name>
                <description>Gestão completa de gastos relacionados aos pets</description>
                <categories>
                    <category>Ração e alimentação</category>
                    <category>Veterinário e saúde</category>
                    <category>Brinquedos e acessórios</category>
                    <category>Higiene e beleza</category>
                    <category>Medicamentos</category>
                    <category>Outros gastos</category>
                </categories>
                <features>
                    <item>Relatórios mensais e anuais</item>
                    <item>Gráficos de gastos por categoria</item>
                    <item>Planejamento orçamentário</item>
                    <item>Alertas de gastos</item>
                </features>
            </feature>
        </management_features>

        <location_features>
            <feature>
                <name>Localização de Serviços</name>
                <description>Encontrar pet shops, clínicas e serviços próximos</description>
                <services>
                    <service type="pet_store">Pet Shops e lojas</service>
                    <service type="veterinary_care">Clínicas veterinárias</service>
                    <service type="pet_grooming">Banho e tosa</service>
                </services>
                <data>
                    <item>Endereços e localização GPS</item>
                    <item>Telefones e horários</item>
                    <item>Avaliações e comentários</item>
                    <item>Serviços oferecidos</item>
                    <item>Distância e navegação</item>
                </data>
            </feature>
        </location_features>
    </core_features>

    <technical_stack>
        <backend>
            <framework>NestJS</framework>
            <language>TypeScript</language>
            <database>SQLite</database>
            <orm>Prisma</orm>
            <authentication>JWT (JSON Web Tokens)</authentication>
            <documentation>Swagger/OpenAPI</documentation>
            <ai_integration>Google Gemini 2.0 Flash API</ai_integration>
            <deployment>Docker + Docker Compose</deployment>
        </backend>
        <frontend>
            <mobile>React Native (iOS &amp; Android)</mobile>
            <desktop>Electron (Windows, Mac, Linux)</desktop>
            <web>AstroJS (PWA)</web>
            <website>ReactJS</website>
        </frontend>
        <features>
            <feature>Rate Limiting (100 req/min)</feature>
            <feature>CORS habilitado</feature>
            <feature>Validação automática de dados</feature>
            <feature>Tratamento de erros robusto</feature>
            <feature>Logs estruturados</feature>
            <feature>Testes automatizados</feature>
        </features>
    </technical_stack>

    <api_structure>
        <base_url>http://localhost:3333/api/v1</base_url>
        <documentation_url>http://localhost:3333/docs</documentation_url>
        
        <endpoints>
            <auth>
                <endpoint method="POST" path="/auth/register">Registrar novo usuário</endpoint>
                <endpoint method="POST" path="/auth/login">Fazer login</endpoint>
                <endpoint method="GET" path="/auth/profile">Obter perfil autenticado</endpoint>
            </auth>
            
            <users>
                <endpoint method="GET" path="/users/profile">Perfil do usuário</endpoint>
                <endpoint method="PATCH" path="/users/profile">Atualizar perfil</endpoint>
            </users>
            
            <pets>
                <endpoint method="GET" path="/pets">Listar pets do usuário</endpoint>
                <endpoint method="POST" path="/pets">Criar novo pet</endpoint>
                <endpoint method="GET" path="/pets/:id">Obter pet específico</endpoint>
                <endpoint method="PATCH" path="/pets/:id">Atualizar pet</endpoint>
                <endpoint method="DELETE" path="/pets/:id">Deletar pet</endpoint>
                <endpoint method="GET" path="/pets/:id/stats">Estatísticas do pet</endpoint>
            </pets>
            
            <activities>
                <endpoint method="GET" path="/activities">Listar atividades</endpoint>
                <endpoint method="POST" path="/activities">Registrar nova atividade</endpoint>
                <endpoint method="GET" path="/activities/stats">Estatísticas de atividades</endpoint>
            </activities>
            
            <health>
                <endpoint method="GET" path="/health-records">Histórico médico</endpoint>
                <endpoint method="POST" path="/health-records">Novo registro de saúde</endpoint>
                <endpoint method="GET" path="/health-records/calendar">Calendário médico</endpoint>
            </health>
            
            <mood>
                <endpoint method="GET" path="/mood-records">Registros de humor</endpoint>
                <endpoint method="POST" path="/mood-records">Registrar humor</endpoint>
                <endpoint method="GET" path="/mood-records/stats">Análise de humor</endpoint>
            </mood>
            
            <expenses>
                <endpoint method="GET" path="/expenses">Listar gastos</endpoint>
                <endpoint method="POST" path="/expenses">Registrar gasto</endpoint>
                <endpoint method="GET" path="/expenses/summary">Resumo financeiro</endpoint>
            </expenses>
            
            <ai>
                <endpoint method="POST" path="/ai/meal-plan">Gerar cardápio com IA</endpoint>
                <endpoint method="POST" path="/ai/care-tips">Gerar dicas com IA</endpoint>
            </ai>
            
            <petshops>
                <endpoint method="GET" path="/pet-shops/nearby">Pet shops próximos</endpoint>
                <endpoint method="GET" path="/pet-shops/:id">Detalhes do pet shop</endpoint>
            </petshops>
        </endpoints>
    </api_structure>

    <database_schema>
        <entities>
            <entity name="users">
                <description>Usuários da plataforma</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do usuário</field>
                    <field name="email" type="String" unique="true">Email de login</field>
                    <field name="name" type="String">Nome completo</field>
                    <field name="password" type="String">Senha criptografada</field>
                    <field name="avatar" type="String" optional="true">URL da foto de perfil</field>
                    <field name="phone" type="String" optional="true">Telefone de contato</field>
                    <field name="address" type="String" optional="true">Endereço</field>
                    <field name="preferences" type="String" optional="true">Preferências em JSON</field>
                </fields>
                <relationships>
                    <relationship type="one_to_many" target="pets">Um usuário pode ter vários pets</relationship>
                    <relationship type="one_to_many" target="activities">Um usuário pode registrar várias atividades</relationship>
                    <relationship type="one_to_many" target="expenses">Um usuário pode ter vários gastos</relationship>
                </relationships>
            </entity>
            
            <entity name="pets">
                <description>Perfis dos pets</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do pet</field>
                    <field name="name" type="String">Nome do pet</field>
                    <field name="type" type="String">Tipo (dog, cat, rabbit, etc.)</field>
                    <field name="breed" type="String" optional="true">Raça</field>
                    <field name="age" type="Int">Idade em anos</field>
                    <field name="weight" type="Float">Peso em kg</field>
                    <field name="gender" type="String" optional="true">Gênero</field>
                    <field name="color" type="String" optional="true">Cor</field>
                    <field name="imageUrl" type="String" optional="true">URL da foto</field>
                    <field name="description" type="String" optional="true">Descrição</field>
                    <field name="ownerId" type="String">ID do proprietário</field>
                </fields>
            </entity>
            
            <entity name="activities">
                <description>Atividades e exercícios dos pets</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único da atividade</field>
                    <field name="type" type="String">Tipo (walk, play, training, etc.)</field>
                    <field name="duration" type="Int">Duração em minutos</field>
                    <field name="description" type="String" optional="true">Descrição da atividade</field>
                    <field name="date" type="DateTime">Data e hora da atividade</field>
                    <field name="petId" type="String">ID do pet</field>
                    <field name="userId" type="String">ID do usuário</field>
                </fields>
            </entity>
            
            <entity name="health_records">
                <description>Registros de saúde e cuidados veterinários</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do registro</field>
                    <field name="type" type="String">Tipo (consulta, vacinacao, etc.)</field>
                    <field name="description" type="String">Descrição do procedimento</field>
                    <field name="veterinarian" type="String" optional="true">Nome do veterinário</field>
                    <field name="clinic" type="String" optional="true">Nome da clínica</field>
                    <field name="cost" type="Float" optional="true">Custo do procedimento</field>
                    <field name="notes" type="String" optional="true">Observações</field>
                    <field name="date" type="DateTime">Data do procedimento</field>
                    <field name="nextDate" type="DateTime" optional="true">Data do próximo procedimento</field>
                    <field name="petId" type="String">ID do pet</field>
                    <field name="userId" type="String">ID do usuário</field>
                </fields>
            </entity>
            
            <entity name="mood_records">
                <description>Registros de humor e bem-estar dos pets</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do registro</field>
                    <field name="mood" type="String">Estado de humor (muito_feliz, feliz, calmo, neutro, triste, irritado)</field>
                    <field name="emoji" type="String">Emoji representativo</field>
                    <field name="label" type="String">Rótulo em português</field>
                    <field name="notes" type="String" optional="true">Observações sobre o humor</field>
                    <field name="date" type="DateTime">Data e hora do registro</field>
                    <field name="petId" type="String">ID do pet</field>
                    <field name="userId" type="String">ID do usuário</field>
                </fields>
            </entity>
            
            <entity name="expenses">
                <description>Controle de gastos com pets</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do gasto</field>
                    <field name="amount" type="Float">Valor gasto</field>
                    <field name="category" type="String">Categoria (racao, veterinario, brinquedos, etc.)</field>
                    <field name="description" type="String">Descrição do gasto</field>
                    <field name="date" type="DateTime">Data da compra</field>
                    <field name="petId" type="String">ID do pet</field>
                    <field name="userId" type="String">ID do usuário</field>
                </fields>
            </entity>
            
            <entity name="meal_plans">
                <description>Cardápios gerados por IA</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do cardápio</field>
                    <field name="title" type="String">Título do cardápio</field>
                    <field name="content" type="String">Conteúdo markdown gerado pela IA</field>
                    <field name="preferences" type="String" optional="true">Preferências utilizadas (JSON)</field>
                    <field name="petId" type="String">ID do pet</field>
                    <field name="generatedAt" type="DateTime">Data de geração</field>
                </fields>
            </entity>
            
            <entity name="care_tips">
                <description>Dicas de cuidados geradas por IA</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único da dica</field>
                    <field name="title" type="String">Título da dica</field>
                    <field name="content" type="String">Conteúdo markdown gerado pela IA</field>
                    <field name="context" type="String" optional="true">Contexto utilizado (JSON)</field>
                    <field name="category" type="String">Categoria (higiene, exercicios, saude, etc.)</field>
                    <field name="petId" type="String">ID do pet</field>
                    <field name="generatedAt" type="DateTime">Data de geração</field>
                </fields>
            </entity>
            
            <entity name="pet_shops">
                <description>Pet shops e serviços cadastrados</description>
                <fields>
                    <field name="id" type="String" primary="true">ID único do estabelecimento</field>
                    <field name="name" type="String">Nome do estabelecimento</field>
                    <field name="address" type="String">Endereço completo</field>
                    <field name="latitude" type="Float">Coordenada de latitude</field>
                    <field name="longitude" type="Float">Coordenada de longitude</field>
                    <field name="phone" type="String" optional="true">Telefone</field>
                    <field name="rating" type="Float" optional="true">Avaliação (0-5)</field>
                    <field name="types" type="String">Tipos de serviço (JSON array)</field>
                    <field name="services" type="String">Serviços oferecidos (JSON array)</field>
                    <field name="openNow" type="Boolean">Se está aberto agora</field>
                </fields>
            </entity>
        </entities>
    </database_schema>

    <ai_integration>
        <gemini_ai>
            <model>Google Gemini 2.0 Flash</model>
            <api_endpoint>https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent</api_endpoint>
            <capabilities>
                <capability>Geração de cardápios personalizados</capability>
                <capability>Criação de guias de cuidados</capability>
                <capability>Análise de dados comportamentais</capability>
                <capability>Respostas em markdown formatado</capability>
                <capability>Contextualização baseada em dados do pet</capability>
            </capabilities>
            <meal_plan_generation>
                <inputs>
                    <input>Dados do pet (tipo, nome, idade, peso, raça)</input>
                    <input>Preferências do usuário (orçamento, necessidades especiais)</input>
                    <input>Tipo de alimentação preferida</input>
                </inputs>
                <outputs>
                    <output>Cardápio semanal detalhado</output>
                    <output>Horários e quantidades específicas</output>
                    <output>Dicas de hidratação</output>
                    <output>Lista de petiscos permitidos</output>
                    <output>Alimentos proibidos para a espécie</output>
                </outputs>
            </meal_plan_generation>
            <care_tips_generation>
                <inputs>
                    <input>Perfil completo do pet</input>
                    <input>Contexto ambiental (clima, experiência do dono)</input>
                    <input>Tipo de moradia (casa, apartamento)</input>
                </inputs>
                <outputs>
                    <output>Guia completo de higiene</output>
                    <output>Rotina de exercícios personalizada</output>
                    <output>Calendário de vacinação</output>
                    <output>Estimativas de custos mensais</output>
                    <output>Dicas preventivas de saúde</output>
                </outputs>
            </care_tips_generation>
        </gemini_ai>
    </ai_integration>

    <business_model>
        <target_audience>
            <segment>Proprietários de pets residenciais</segment>
            <segment>Pessoas que querem melhor organização</segment>
            <segment>Donos preocupados com saúde e bem-estar</segment>
            <segment>Famílias com múltiplos pets</segment>
            <segment>Profissionais ocupados</segment>
        </target_audience>
        
        <value_propositions>
            <proposition>Centralização de todas as informações do pet</proposition>
            <proposition>IA personalizada para cada animal</proposition>
            <proposition>Economia de tempo e dinheiro</proposition>
            <proposition>Prevenção de problemas de saúde</proposition>
            <proposition>Interface intuitiva e moderna</proposition>
            <proposition>Multiplataforma (mobile, desktop, web)</proposition>
        </value_propositions>
        
        <monetization>
            <model>Freemium</model>
            <free_features>
                <feature>Cadastro de até 2 pets</feature>
                <feature>Funcionalidades básicas de registro</feature>
                <feature>1 cardápio por mês com IA</feature>
                <feature>Acesso ao catálogo de pet shops</feature>
            </free_features>
            <premium_features>
                <feature>Pets ilimitados</feature>
                <feature>IA ilimitada para cardápios e dicas</feature>
                <feature>Relatórios avançados e análises</feature>
                <feature>Backup em nuvem</feature>
                <feature>Lembretes inteligentes</feature>
                <feature>Integração com clínicas veterinárias</feature>
                <feature>Suporte prioritário</feature>
            </premium_features>
        </monetization>
    </business_model>

    <competitive_advantages>
        <advantage>
            <title>IA Personalizada</title>
            <description>Única plataforma com IA dedicada para cada pet individual</description>
        </advantage>
        <advantage>
            <title>Ecossistema Completo</title>
            <description>5 plataformas integradas (mobile, desktop, web, website, API)</description>
        </advantage>
        <advantage>
            <title>Tecnologia Moderna</title>
            <description>Stack tecnológico atual com melhor performance</description>
        </advantage>
        <advantage>
            <title>Localização Inteligente</title>
            <description>Encontrar serviços próximos com dados em tempo real</description>
        </advantage>
        <advantage>
            <title>Análise Comportamental</title>
            <description>Monitoramento de humor e bem-estar únicos no mercado</description>
        </advantage>
        <advantage>
            <title>Controle Financeiro</title>
            <description>Gestão completa de gastos com relatórios detalhados</description>
        </advantage>
    </competitive_advantages>

    <setup_instructions>
        <requirements>
            <requirement>Node.js >= 18</requirement>
            <requirement>npm >= 9</requirement>
            <requirement>Sistema operacional: Windows, Mac ou Linux</requirement>
        </requirements>
        
        <installation_steps>
            <step>1. Executar o script setup-apirestfull-petcareai.js</step>
            <step>2. Aguardar instalação automática das dependências</step>
            <step>3. Configurar variáveis de ambiente (já pré-configuradas)</step>
            <step>4. Executar npm run start:dev para iniciar servidor</step>
            <step>5. Acessar http://localhost:3333/docs para documentação</step>
        </installation_steps>
        
        <default_credentials>
            <email>admin@petcareai.com</email>
            <password>123456</password>
        </default_credentials>
    </setup_instructions>

    <support_and_contact>
        <developer>
            <name>Estevam Souza</name>
            <email>estevam@petcareai.com.br</email>
            <github>@estevaosouza</github>
        </developer>
        <documentation>
            <api_docs>http://localhost:3333/docs</api_docs>
            <prisma_studio>http://localhost:5555</prisma_studio>
        </documentation>
    </support_and_contact>

    <frequently_asked_questions>
        <faq>
            <question>O que é o PetCare AI?</question>
            <answer>O PetCare AI é um ecossistema completo de cuidados inteligentes para pets, que utiliza Inteligência Artificial para gerar cardápios personalizados, dicas de cuidados e analisar o bem-estar dos animais. Inclui apps mobile, desktop, web e uma API completa.</answer>
        </faq>
        
        <faq>
            <question>Quais tipos de pets são suportados?</question>
            <answer>O sistema suporta diversos tipos de pets: cães, gatos, coelhos, hamsters, pássaros, peixes e outros. A IA se adapta automaticamente às necessidades específicas de cada espécie.</answer>
        </faq>
        
        <faq>
            <question>Como funciona a IA para cardápios?</question>
            <answer>A IA utiliza o Google Gemini 2.0 Flash para analisar o perfil completo do pet (idade, peso, raça, necessidades especiais) e gerar cardápios semanais detalhados com horários, quantidades e dicas nutricionais específicas.</answer>
        </faq>
        
        <faq>
            <question>Posso usar offline?</question>
            <answer>As funcionalidades básicas funcionam offline, mas recursos de IA (cardápios e dicas) requerem conexão com internet para gerar conteúdo personalizado.</answer>
        </faq>
        
        <faq>
            <question>Os dados são seguros?</question>
            <answer>Sim, utilizamos criptografia JWT para autenticação, validação rigorosa de dados e armazenamento local SQLite. Todos os dados pessoais são protegidos conforme melhores práticas de segurança.</answer>
        </faq>
        
        <faq>
            <question>Posso ter múltiplos pets?</question>
            <answer>Sim, o sistema permite cadastro ilimitado de pets, cada um com seu perfil individual e recomendações personalizadas da IA.</answer>
        </faq>
        
        <faq>
            <question>Como encontrar pet shops próximos?</question>
            <answer>O sistema inclui um catálogo completo de pet shops, clínicas veterinárias e serviços de banho e tosa com localização GPS, avaliações e informações de contato.</answer>
        </faq>
        
        <faq>
            <question>Existe versão mobile?</question>
            <answer>Sim, temos apps nativos para Android e iOS desenvolvidos em React Native, além de versão web PWA que funciona como app.</answer>
        </faq>
        
        <faq>
            <question>Como funciona o controle de gastos?</question>
            <answer>O sistema permite registrar todos os gastos categorizados (ração, veterinário, brinquedos, etc.) com relatórios mensais, gráficos e análises de custos por pet.</answer>
        </faq>
        
        <faq>
            <question>A IA substitui o veterinário?</question>
            <answer>NÃO. A IA fornece dicas gerais e sugestões baseadas em dados, mas nunca substitui a consulta com um veterinário profissional. Sempre consulte um veterinário para questões de saúde.</answer>
        </faq>
    </frequently_asked_questions>

    <updates_and_roadmap>
        <current_version>1.0.0</current_version>
        <next_features>
            <feature>Integração com dispositivos IoT (coleiras inteligentes)</feature>
            <feature>Reconhecimento de imagem para análise de saúde</feature>
            <feature>Comunidade de donos de pets</feature>
            <feature>Marketplace de produtos e serviços</feature>
            <feature>Telemedicina veterinária</feature>
            <feature>IA para diagnóstico preventivo</feature>
        </next_features>
    </updates_and_roadmap>
</petcare_ai_knowledge_base>