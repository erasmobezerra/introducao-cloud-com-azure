### 1️⃣ O que é Deploy?

**Deploy** (ou implantação) é o processo de disponibilizar uma aplicação para uso em um ambiente de produção, teste ou desenvolvimento. Em outras palavras, é quando você pega o código que desenvolveu e o coloca para rodar em um servidor ou serviço acessível aos usuários.

No contexto do Azure, o deploy pode ser feito de várias formas:
- Manualmente, via portal do Azure.
- Automatizado, usando **pipelines de CI/CD** com ferramentas como Azure DevOps ou GitHub Actions.
- Utilizando serviços como **Azure App Service**, **Azure Kubernetes Service (AKS)** ou **Azure Functions**, dependendo do tipo de aplicação.

Deploys modernos geralmente envolvem práticas como:
- **Entrega contínua (CD)**: automatizar o processo de envio de novas versões.
- **Infraestrutura como código (IaC)**: provisionar recursos com scripts (ex: ARM templates ou Terraform).

---


### 2️⃣ O que é Serverless?

**Serverless** é um modelo de computação em nuvem onde você não precisa se preocupar com servidores físicos ou virtuais. A infraestrutura é gerenciada automaticamente pelo provedor (como o Azure), e você paga apenas pelo tempo de execução do seu código.

Características do serverless:
- **Escalabilidade automática**: o serviço ajusta os recursos conforme a demanda.
- **Custo eficiente**: você só paga pelo tempo em que seu código está sendo executado.
- **Foco no código**: sem necessidade de configurar servidores, sistemas operacionais ou redes.

Esse modelo é ideal para:
- Aplicações com cargas variáveis.
- Tarefas automatizadas e eventos ocasionais.
- APIs leves e microserviços.

---

### 3️⃣ O que é Azure Functions?

**Azure Functions** É a solução serverless da Microsoft. Um serviço baseado em eventos, ideal para executar pequenos trechos de código (funções) em resposta a eventos disparados por outros serviços ou ações. Suporta linguagens como C#, JavaScript, Python, e Java, e você só paga pelo tempo de execução do código. Você escreve apenas a lógica da função e o Azure cuida do resto: infraestrutura, escalabilidade, monitoramento e segurança.

Principais características:
- **Serverless**: Sem necessidade de gerenciar infraestrutura.
- **Escalabilidade automática**: Escala automaticamente com base na demanda.
- **Baixo custo**: Paga apenas pelo uso.
- **Integração**: Funciona bem com outros serviços do Azure

Principais recursos:
- **Triggers**: funções podem ser ativadas por eventos como HTTP requests, mensagens em filas, alterações em bancos de dados, etc.
- **Linguagens suportadas**: C#, JavaScript, Python, Java, PowerShell, entre outras.
- **Integração com outros serviços do Azure**: como Cosmos DB, Event Grid, Blob Storage, etc.

Exemplo de uso:
```csharp
public static async Task<IActionResult> Run(HttpRequest req, ILogger log)
{
    string name = req.Query["name"];
    return new OkObjectResult($"Olá, {name}!");
}
```

Essa função responde a uma requisição HTTP e retorna uma saudação personalizada. Simples, rápido e escalável!


Aqui vai um panorama das principais formas de fazer *deploy* no Azure — Visual Studio, Portal Azure, PowerShell e Azure CLI — suas vantagens, desvantagens e casos de uso típicos. Se quiser, posso te mostrar exemplos práticos em C# ou para algum tipo específico (App Service, Function, VM, etc.).

---

<br> <br>

# Maneiras de realizar o deploy na Azure

## 1. Deploy via Visual Studio

### Como funciona / fluxo típico

* Você cria um **projeto de “Resource Group”** (ou usa um template com infraestrutura embutida) dentro do Visual Studio, que gera arquivos como `*.json` (modelo ARM) + `Deploy-AzureResourceGroup.ps1` para implantação via PowerShell. ([Microsoft Learn][1])
* Você associa seu projeto de aplicação (por exemplo ASP.NET) como parte desta solução, referenciando-o no projeto de infraestrutura. ([Microsoft Learn][1])
* Quando for publicar, usa o menu “Deploy > New” no projeto de deployment. Ele exibe uma caixa de diálogo para você selecionar grupo de recursos, parâmetros etc. ([Microsoft Learn][1])
* Internamente, o Visual Studio invoca o script PowerShell gerado para efetuar o deploy dos recursos no Azure. ([Microsoft Learn][1])
* Se você estiver usando o módulo `Az` (novo módulo para PowerShell Azure), pode ser necessário ajustar o script para usar os cmdlets `Az.*` em vez dos antigos `AzureRM.*`. ([docs.azure.cn][2])

### Vantagens

* Integração estreita com o ambiente de desenvolvimento — você não sai do IDE para fazer deploy.
* Permite versionamento junto com o código (infra como código embutido ao projeto).
* Menos “setup manual”, pois o Visual Studio já prepara scripts auxiliares para você.
* Ideal para desenvolvedores que preferem não mexer com CLI ou scripts manualmente.

### Desvantagens / limitações

* Menos flexível para cenários avançados que exigem mais automação ou customização fora do padrão.
* Depende da versão do Visual Studio e módulos compatíveis; se você migrar para `Az` pode precisar adaptar scripts. ([docs.azure.cn][2])
* Em times com prática forte de DevOps / pipelines, costuma ser substituído por CI/CD mais robusto.
* Para alguns recursos novos ou avanços da plataforma, pode levar mais tempo até que a interface do VS suporte todos os cenários — CLI ou PowerShell costumam ter suporte mais rápido a novidades.

---

## 2. Deploy via Portal Azure (interface web)

### Como funciona

* No portal do Azure você pode usar a funcionalidade “Deploy a custom template” ou “Deploy template” (modelo ARM) diretamente. Você carrega um arquivo JSON ou escolhe um template existente.
* Também é comum usar o recurso “Export template” de um grupo de recursos existente para gerar um modelo JSON, editá-lo e depois reimplantar. ([microsoft.github.io][3])
* Para aplicações Web/App Service, o portal também oferece “Deployment Center” para configurar deploy direto a partir de repositórios Git, GitHub, Azure DevOps, entre outros.
* Você também pode fazer uploads manuais, configurar FTP, arrastar e soltar pacotes de deploy (zip) dependendo do serviço.

### Vantagens

* Muito fácil para cenários pontuais, experimentação ou protótipos — interface gráfica, sem necessidade de instalar ferramentas CLI ou scripts.
* Útil para aprender e inspecionar modelos ARM.
* Você visualiza imediatamente os recursos sendo criados, com logs visuais no portal.

### Desvantagens / limitações

* Pouco indicada para deployments repetitivos ou automáticos (difícil manter consistência manualmente).
* Para grandes infraestruturas com muitos recursos, pode se tornar pouco prático manipular manualmente no portal.
* Mudanças manuais no portal podem gerar “drift” em relação ao modelo de infraestrutura versionado.
* Alguns recursos ou parâmetros podem não estar expostos via interface gráfica (novas features podem não aparecer imediatamente no portal).

---

## 3. Deploy via PowerShell (Azure PowerShell / módulo Az)

### Como funciona

* Você instala o módulo **Az** no PowerShell (Windows, macOS, Linux via PowerShell Core).
* Você autentica com `Connect-AzAccount` (ou outro método de login).
* Usa cmdlets como `New-AzResourceGroupDeployment` para fazer deploy de um template ARM + parâmetros.
* Você pode em scripts, pipelines ou manualmente rodar esses comandos em sequência para criar grupos de recursos, redes, VMs etc.
* Também pode combinar scripts que façam build da aplicação, gerar pacotes ZIP etc, tudo “in a script”.
* Em contextos de Visual Studio, o projeto de deployment já vem com um script `.ps1` que é invocado para fazer deploy. ([Microsoft Learn][1])

Exemplo simplificado:

```powershell
Connect-AzAccount
New-AzResourceGroup -Name MeuRG -Location "East US"
New-AzResourceGroupDeployment -ResourceGroupName MeuRG -TemplateFile template.json -TemplateParameterFile params.json
```

### Vantagens

* Permite automação robusta e personalização avançada via scripts.
* Muito usado em cenários CI/CD ou para mantenabilidade de infraestrutura.
* Suporta praticamente todos os recursos do Azure.
* Cmdlets bem expressivos e integração com pipeline de PowerShell existentes.

### Desvantagens / desafios

* Aprender a sintaxe e módulos Az pode ter curva de aprendizado, especialmente para quem não está acostumado com PowerShell.
* Scripts podem ficar complexos e difíceis de manter se não forem bem modularizados.
* É preciso ter cuidado com permissões, escopos de recursos e contexto de login.
* Em ambientes heterogêneos (Linux/Bash), pode ser menos natural que a CLI, embora PowerShell Core funcione multiplataforma.

---

## 4. Deploy via Azure CLI

### Como funciona

* Você instala o **Azure CLI** (comando `az`) no seu sistema (Windows, macOS, Linux) ou pode usar o Azure Cloud Shell (que já tem CLI instalada).
* Autentica com `az login`.
* Para deploy de infraestrutura (templates ARM, Bicep ou JSON), usa comandos como `az deployment group create` etc. ([Microsoft Learn][4])
* Para aplicações Web/App Service, há comandos específicos como `az webapp deployment` ou `az webapp up` etc.
* Você pode incorporar esses comandos em scripts shell (bash, PowerShell) ou pipelines de CI/CD.

Exemplo:

```bash
az login
az group create --name MeuRG --location "East US"
az deployment group create --resource-group MeuRG --template-file template.json --parameters @params.json
```

Para Bicep:

```bash
az deployment group create --resource-group MeuRG --template-file main.bicep
```

([GitHub][5])

### Vantagens

* Escrito para ambientes de linha de comando, sintaxe clara e orientada a cenários de DevOps.
* Funciona bem em scripts shell e pipelines, inclusive em ambientes Linux/macOS.
* Frequentemente recebe suporte mais rápido para novos recursos e comandos recentes.
* CLI e comandos `az` são bem padronizados entre diferentes plataformas.
* Alternativa leve ao PowerShell para quem prefere shell “tradicional”.

### Desvantagens / considerações

* Em alguns casos, certos recursos ou parâmetros podem ter cobertura menor na CLI, comparado ao PowerShell (dependendo da evolução da ferramenta).
* Combinações complexas de recursos demandam estruturação de scripts para manter organização.
* Se você não usar uma abordagem declarativa (infra como código), pode perder rastreabilidade de mudanças.

---

## Comparação entre PowerShell e CLI

Uma escolha frequente é entre usar PowerShell (módulo Az) ou a CLI do Azure. Alguns pontos de comparação:

| Aspecto                                      | Azure CLI                                   | Azure PowerShell (módulo Az)                 |
| -------------------------------------------- | ------------------------------------------- | -------------------------------------------- |
| Ambiente natural                             | Shell / bash / scripts de shell             | PowerShell (cmdlets, objetos)                |
| Sintaxe                                      | comandos de estilo Unix (`az …`)            | cmdlets PowerShell (`Get‑Az…`)               |
| Multiplataforma                              | sim (Windows, macOS, Linux)                 | sim via PowerShell Core                      |
| Atualização de novos recursos                | costuma ser rápido                          | geralmente também rápido                     |
| Integração com scripts PowerShell existentes | você pode chamar `az` de scripts PowerShell | nativo no ambiente PowerShell                |
| Preferência pessoal / estilo de equipe       | mais familiar para quem já usa CLI          | bom para quem já é acostumado com PowerShell |

A Microsoft documenta como escolher entre eles: CLI vs PowerShell. ([Microsoft Learn][6])

---

## Quando usar cada abordagem?

* **Visual Studio**: ideal para desenvolvedores trabalhando localmente que querem um fluxo “integrado IDE → deploy” sem sair do ambiente de desenvolvimento.
* **Portal Azure**: bom para testes, protótipos, deploys pontuais e para aprender modelagem de infraestrutura.
* **PowerShell**: excelente para automação robusta, cenários corporativos, scripts complexos e integração com pipelines existentes que usam PowerShell.
* **Azure CLI**: ótima escolha para automações com shell script, equipes que preferem shell (bash), pipelines multi-plataforma e adoção ágil.

---

Se você quiser, posso montar um exemplo concreto de deploy via cada abordagem (ex: deploy de um App Service com banco de dados), para ver lado a lado qual é mais adequada ao seu cenário — quer isso?

[1]: https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/create-visual-studio-deployment-project?utm_source=chatgpt.com "Create & deploy Visual Studio resource group projects - Azure Resource Manager | Microsoft Learn"
[2]: https://docs.azure.cn/en-us/azure-resource-manager/templates/update-visual-studio-deployment-script?utm_source=chatgpt.com "Update Visual Studio's template deployment script to use Az PowerShell - Azure Resource Manager | Azure Docs"
[3]: https://microsoft.github.io/PartsUnlimited/iac/200.2x-IaCLabsM03ARM.html?utm_source=chatgpt.com "PartsUnlimited : Deploy and Configure Azure Resources with ARM Templates"
[4]: https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-cli?utm_source=chatgpt.com "Azure deployment templates with Azure CLI – Azure Resource Manager - Azure Resource Manager | Microsoft Learn"
[5]: https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/azure-resource-manager/bicep/deploy-cli.md?utm_source=chatgpt.com "azure-docs/articles/azure-resource-manager/bicep/deploy-cli.md at main · MicrosoftDocs/azure-docs · GitHub"
[6]: https://learn.microsoft.com/pt-BR/cli/azure/choose-the-right-azure-command-line-tool?utm_source=chatgpt.com "Escolha a ferramenta de linha de comando certa do Azure – CLI do Azure | Microsoft Learn"

