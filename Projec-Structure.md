```
  app |
      | auth | --module to authentication
             | interceptor  --all request and errors interceptos                  
             | guard    --all router guards
             | service -- all services to auth
             | core.module.ts   -- imported ONLY in root module! This module are a Singleton  DO NOT import in another module
                           
      | core |             
             | interceptor  --all request and errors interceptos
             | data-service  --all services who make requests to server (where
                      | AbstractService  --all services must to extends this abstract class
             | service --all services where do not make requests to server         
             | core.module.ts   -- imported ONLY in root module! This module are a Singleton  DO NOT import in another module
            
      | layout
             | app-loader -- spinner when page load 
             | footer            
             | navbar  
      | model  --all models
      | shared
             | component  --all shared components          
             | pipe  --all shared pipes          
             | directive  --all shared directives          
             | shared.module.ts --import in your module, this contain all modules where you are need
      | static-page | --module to static pages
      | app.module.ts --root module
      | app-routing.module --root routes module
      | module.import.guard --throw exception where singleton modules are imported inside multiples modules

```