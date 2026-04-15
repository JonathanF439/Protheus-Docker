ocumentação Técnica
Integração Angular + PO UI + Protheus (protheus-lib-core)
🎯 Objetivo

Construir uma aplicação Angular utilizando PO UI, integrada ao Protheus via API REST, com autenticação por ERP Token, capaz de ser executada dentro do Protheus via FWCallApp.

🧩 Arquitetura
Componentes:
Frontend
Angular
PO UI (UI components)
Integração
protheus-lib-core
Backend
API REST (AdvPL / Protheus)
Execução
Protheus (via FWCallApp)
🔧 Pré-requisitos
Ambiente:
Node.js instalado
Angular CLI v19:
npm i -g @angular/cli@19
Permitir execução de scripts (Windows):
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted
🚀 Setup do Projeto
1. Criar projeto Angular
ng new Prj_ConsultaTransportadoras --skip-install
cd Prj_ConsultaTransportadoras
npm install
2. Instalar PO UI
ng add @po-ui/ng-components
npm i @totvs/po-theme
3. Configurar tema TOTVS

Editar angular.json:

"styles": [
  "node_modules/@totvs/po-theme/css/po-theme-default.min.css",
  "src/styles.css"
]
4. Instalar dependências adicionais
npm i subsink
npm i @totvs/protheus-lib-core@latest --force
⚙️ Configuração de Integração
5. Criar arquivo appConfig.json

Criar em:

src/assets/appConfig.json

Exemplo:

{
  "apiUrl": "http://SEU_PROTHEUS/rest",
  "environment": "production"
}
6. Configurar angular.json (assets)

Adicionar:

"assets": [
  "src/favicon.ico",
  "src/assets"
]
7. Configurar Provider (protheus-lib-core)

No app.module.ts:

import { ProtheusLibCoreModule } from '@totvs/protheus-lib-core';

@NgModule({
  imports: [
    ProtheusLibCoreModule
  ]
})
export class AppModule {}
🔐 Autenticação
8. Configurar ERPTOKEN

No app.component.ts (ou service global):

constructor() {
  const token = this.getErpToken();
}

getErpToken() {
  // Recupera token do Protheus
}

✔ O token será usado em todas requisições REST

🧭 Estrutura da Aplicação
9. Criar componentes
ng generate component components/about
ng generate component components/view
10. Configurar rotas

app-routing.module.ts:

const routes: Routes = [
  { path: 'about', component: AboutComponent },
  { path: 'view', component: ViewComponent }
];
11. Configurar menu lateral (PO UI)

Exemplo:

menuItems = [
  { label: 'Home', link: '/view' },
  { label: 'Sobre', link: '/about' }
];
🎨 Interface (PO UI)
12. Criar formulário

Exemplo:

<po-input p-label="Nome" [(ngModel)]="model.nome"></po-input>
<po-button p-label="Buscar" (p-click)="buscar()"></po-button>
13. Criar tabela
<po-table [p-columns]="columns" [p-items]="items"></po-table>
🔗 Integração com API REST
14. Criar API no Protheus (AdvPL)

✔ Deve:

Receber parâmetros
Consultar dados
Retornar JSON
15. Criar service Angular
@Injectable({ providedIn: 'root' })
export class ApiService {

  constructor(private http: HttpClient) {}

  buscarTransportadoras() {
    return this.http.get('/rest/transportadoras');
  }
}
16. Consumir API no componente
buscar() {
  this.api.buscarTransportadoras().subscribe(res => {
    this.items = res;
  });
}
⚠️ Feedback ao Usuário
17. Mensagens
this.poNotification.success('Sucesso!');
this.poNotification.error('Erro!');
🧪 Execução e Testes
18. Rodar projeto
ng serve
19. Testes
ng test
20. Build
ng build
🧩 Integração com Protheus
21. Executar via FWCallApp

No Protheus (AdvPL):

FWCallApp("URL_DO_APP")
22. Adicionar no menu

✔ Configurar menu do Protheus apontando para:

Função que chama FWCallApp
📦 Resultado Final
Aplicação Angular rodando
Interface padrão TOTVS
Dados vindos do Protheus via REST
Executando dentro do ERP
🚨 Pontos Críticos (para o Agent entender)
Token ERP é obrigatório
API REST precisa existir antes
protheus-lib-core faz a ponte com Protheus
FWCallApp é necessário para embed no ERP
appConfig.json controla ambiente
📌 Fluxo Completo
Usuário (Protheus)
   ↓
FWCallApp
   ↓
App Angular
   ↓
Service Angular
   ↓
API REST (Protheus)
   ↓
Banco de dados
✅ Checklist para execução automática (Agent)
 Instalar Angular CLI
 Criar projeto Angular
 Instalar PO UI
 Aplicar tema TOTVS
 Instalar protheus-lib-core
 Criar appConfig.json
 Configurar angular.json
 Criar componentes
 Configurar rotas
 Criar menu
 Criar API no Protheus
 Criar service Angular
 Implementar consumo da API
 Adicionar feedback visual
 Buildar projeto
 Integrar via FWCallApp
 Publicar no menu do Protheus