* Criar um gerenciador de menu para o admin, e através da class Extension, poder registrar novos menu no painel.
* Criar metodo onInit no Extension, esse método é executado depois do startup e framework class.
* Criar um autoload que sobrescreve o autoload do composer, para poder mesclar todas as pastas vendor que contem na raiz e nas extensões, para suportar instalação de extensão por zip ou qualquer outra forma que não seja via composer installer `copona-extension`.
* Disponibilizar métodos install e uninstall dentro de Extension class, para ser executados quando instalado ou desistalados, via painel, ou composer ou quando efetuar o login no admin.
* Permitir migrations dentro das extensões, sendo executadas junto com install e uninstall.
* Permitir registrar campos settings no admin.
* Registrar permissões.
* Rotas `route.php`
* configurações `config/`
* carregar assets `assets/`