# 🚀 Automação de Infraestrutura como Código (IaC) com AWS CloudFormation

Análise prática e documentação de arquitetura desenvolvida para o desafio de projeto da plataforma **Formação AWS da DIO (Digital Innovation One)**. O objetivo deste laboratório é consolidar o entendimento sobre o **AWS CloudFormation** como ferramenta central de provisionamento automatizado, seguro e repetível de recursos na nuvem.

---

## 🎯 Cenário de Negócio Proposto
Para aplicar os conceitos de Infraestrutura como Código (IaC), foi desenvolvido um template estruturado em **YAML** para provisionar um ambiente resiliente de Servidor Web corporativo. 

A stack automatiza a criação de uma instância computacional executando um servidor HTTP, devidamente protegida por regras rígidas de firewall de rede, garantindo que a infraestrutura seja criada exatamente igual a cada execução, eliminando falhas de configuração manual.

---

## 🏗️ Arquitetura da Stack & Recursos Provisionados

O CloudFormation gerencia o ciclo de vida dos seguintes componentes integrados:

1. **AWS::EC2::Instance (Servidor Web):** Instância EC2 configurada via script de inicialização (`UserData`) para instalar e iniciar o servidor Apache automaticamente no boot.
2. **AWS::EC2::SecurityGroup (Firewall de Rede):** Grupo de segurança configurado com regras restritivas para proteger a instância, liberando tráfego apenas nas portas essenciais.
3. **Mapeamento de Regiões (Mappings):** Arquitetura preparada para multi-regiões, associando automaticamente as AMIs corretas (Amazon Linux 2) com base na região de deploy selecionada.

### 🗺️ Visualização Lógica do Fluxo de Provisionamento

```mermaid
graph TD
    Template[📝 Template YAML/JSON] -->|Upload Console / CLI| CF[🔥 AWS CloudFormation Engine]
    
    subgraph AWS Cloud [Infraestrutura AWS]
        CF -->|1. Analisa e Cria| SG{🛡️ Security Group}
        CF -->|2. Provisiona com Dependência| EC2[💻 Instância EC2]
        
        SG -->|Libera Portas 80 e 22| EC2
        EC2 -->|UserData Script| Apache[⚙️ Apache HTTP Server]
    end
    
    Apache --> StackOut([🏁 Stack Criada com Sucesso])
