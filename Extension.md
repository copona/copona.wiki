# Extension

## Instalação
Para instalar extensões copona você pode utilizar das 3 formas:

* Via composer utilizando packagist ou com o seu próprio gerenciador de pacote privado.
* Via composer colocando o repositório manualmente:
```json
"repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/copona/google-sitemap-multilanguage.git"
    }
]
```
* Manualmente, mova sua extensão para a pasta `extensions/` seguindo o padrão de estrutura `extensions/Vendor/Name`

## Estructure

```
extensions/
    |-- Copona/ -- Nome do dono ou fornecedor (apenas CamelCase)
         |-- NewSliderShow/ -- Nome da extensão (apenas CamelCase)
         |-- AdvencedFilters -- Outras extensões do mesmo fornecedor
         |-- Paypal/
               |-- catalog/ -- Segue a mesma estrutura do catalog da raiz (controller, model, etc)
               |-- admin/ -- Segue a mesma estrutura do admin da raiz (controller, model, view, etc)
               |-- theme/ -- Mesma estrutura dentro do tema, pulando a pasta com o nome do tema (opcional)
               |-- assets/ -- assets que podem ser carregados via extensão sem a necessidade de colocar no projeto ou no tema (em breve)
               |-- migrations/ -- migration do database (opcional)
               |-- config/ configurações da extensão, segue a mesma estrutura e carregamento das configurações da plataforma (em breve)
               |-- route.php (em breve)
               |-- Extension.php (obrigatório)
               |-- ...
```

## Extension Class

Toda extensão Copona é obrigatório conter a classe `Extension` dentro dela, e a classe precisa extender `ExtensionBase`.

A classe Extension é utilizada para gerenciar toda a integração entre sua extensão e o Copona, tal como registro de menu no painel, disparo de eventos, registro de cron, e outras mudanças no core.

#### Exemplo de uma classe Extension

```php
...
```

#### API

##### Attributes

`$this->registry` instance of `\Registry`
`$this->extensionItem` instance of `Copona\System\Library\Extension\ExtensionItem`

##### Methods

**update()** (Implementação Futura)

O método `update()` é executado sempre, ele é chamado automaticamente após a execução do comando `php copona extension:update-all`, este comando é chamado pelo composer após `install` ou `update` e executado após o login do usuário ao admin. Por padrão ele executa o migrate da extensão.

**uninstall()** (Implementação Futura)

Este método é chamado antes da remoção manual via comando `php copona extension:uninstall \\Vendor\\Name` ou via Admin. Por padrão ele executa o rollback do migrate da extensão.

**onInit()**

É executado depois do carregamento do framework antes do load de controllers views e model.

**isEnable()**

Verifica se a extensão esta habilitada na configuração ou não.

**details()**

Precisa retornar em array as informações da extensão:
```php
return [
    'name'        => 'Google Sitemap Multilanguage',
    'description' => ''
    ...
];
```

**getDetail(key)**

Pega detalhes da extensão definida no método `details()` passando a chave do detalhe.

**getName()**

Pega o nome da extensão que foi definido no `details()` caso não foi definido ou vazio, pega o nome da extensão pelo path.

## Extensions configuration

Goes into `Extension.php` file, method called for `catalog`:

```php
public function initCatalog()
    {
        pr('here goes all the configuration for the extensions!');
    }
```
